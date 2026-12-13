# ARCHITECTURAL_BRIEF: arktype
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/arktypeio/arktype.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 528 analyzed artifact(s), 62842 LOC.
- **Load-bearing artifact:** `ark/type/index.ts` -- 92 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ark/schema/index.ts` -- pulls in 47 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ark/attest/bench/await1k.ts` at magnitude 1075.54 (structural weight, not risk).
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
| Total Artifacts | 569 |
| Analyzed Artifacts (Scanned) | 528 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 41 |
| Total LOC | 62842 |
| Volatility Index | 0.006 |
| % Scanned of codebase = | 92.8% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7333 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1693 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 27.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3608 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 43 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 418 | 60554 | 79.2% |
| MARKDOWN | 46 | 0 | 8.7% |
| JSON | 31 | 1535 | 5.9% |
| PLAINTEXT | 14 | 0 | 2.7% |
| JAVASCRIPT | 11 | 347 | 2.1% |
| YAML | 5 | 139 | 0.9% |
| XML | 2 | 0 | 0.4% |
| CSS | 1 | 267 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 528 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 32%, Data / Markup / Trivial 22%, Callbacks & Closures Files 19%, Large Core Modules (3) 8%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 468 | 88.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 60 | 11.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 41*

**Composition by Extension & Reason:**
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `.ts`: 5x Excluded (Saturation: Line 3 exceeds 500 chars), 1x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 1080 LOC)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.json`: 5x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 3502 LOC)
- `.tsx`: 1x Excluded (Saturation: Line 10 exceeds 500 chars), 1x Excluded (Saturation: Line 39 exceeds 500 chars), 1x Excluded (Saturation: Line 7 exceeds 500 chars)
- `.md`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (Machine-Generated Source Code Signature: 42 LOC)
- `.2025-10-05`: 1x Excluded (ignored directory: .turbo)
- `.wasm`: 1x Excluded (Unsupported Extension: '.wasm')
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 11059 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 69.2 | 8.0 | 3.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 20.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 28.6 | 18.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.2 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.0 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.5 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 171 | 73 | 1 | `ark/schema/roots/union.ts` |
| cleanup | 4 | 2 | 0 | `ark/docs/components/AutoplayDemo.tsx` |
| guards | 1555 | 192 | 9 | `ark/type/__tests__/nary.test.ts` |
| danger | 338 | 119 | 2 | `ark/schema/shared/toJsonSchema.ts` |
| concurrency | 1089 | 22 | 0 | `ark/attest/bench/await1k.ts` |
| connectivity | 2790 | 298 | 17 | `ark/type/keywords/string.ts` |
| io | 35 | 14 | 0 | `ark/fs/fs.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 64 | 23 | 0 | `ark/type/__tests__/range.test.ts` |
| serialization | 42 | 26 | 0 | `ark/type/__tests__/pipe.test.ts` |
| regex | 147 | 56 | 1 | `ark/type/keywords/string.ts` |
| events | 16 | 9 | 0 | `ark/docs/components/AutoplayDemo.tsx` |
| tests | 1866 | 133 | 9 | `ark/regex/__tests__/regex.test.ts` |
| docs | 338 | 84 | 1 | `ark/type/variants/base.ts` |
| debt | 107 | 42 | 0 | `ark/type/__tests__/match.test.ts` |
| mutation | 8272 | 397 | 37 | `ark/type/nary.ts` |
| dead_code | 45 | 24 | 0 | `ark/type/__tests__/generateBenchData.ts` |
| credential | 1 | 1 | 0 | `ark/docs/components/Button.tsx` |
| threat | 4 | 1 | 0 | `ark/regex/__tests__/regex.test.ts` |
| ml_ai | 22 | 8 | 0 | `ark/attest/cli/trace.ts` |
| ui | 317 | 40 | 0 | `ark/docs/app/(home)/page.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ark/fs/fs.ts` (Hits: 9)
- `ark/attest/cache/ts.ts` (Hits: 3)
- `ark/attest/cli/trace.ts` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`ark/type/index.ts`) — 92 inbound connections
2. **scope.ts** (`ark/type/scope.ts`) — 61 inbound connections
3. **implement.ts** (`ark/schema/shared/implement.ts`) — 39 inbound connections
4. **attributes.ts** (`ark/type/attributes.ts`) — 37 inbound connections
5. **root.ts** (`ark/schema/roots/root.ts`) — 36 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`ark/schema/index.ts`) — 47 outbound dependencies
2. **root.ts** (`ark/schema/roots/root.ts`) — 26 outbound dependencies
3. **kinds.ts** (`ark/schema/kinds.ts`) — 24 outbound dependencies
4. **index.ts** (`ark/util/index.ts`) — 24 outbound dependencies
5. **structure.ts** (`ark/schema/structure/structure.ts`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_intersectSequences` **(Compute Cores)** (@ `ark/schema/structure/sequence.ts`) -> Impact: **86.8** | LOC: 123
- `constructor` **(Many-Argument Workhorses)** (@ `ark/schema/node.ts`) -> Impact: **72.0** | LOC: 124
- `_traverse` **(Many-Argument Workhorses)** (@ `ark/schema/structure/structure.ts`) -> Impact: **70.0** | LOC: 79
- `structure` **(Many-Argument Workhorses)** (@ `ark/schema/structure/structure.ts`) -> Impact: **59.5** | LOC: 109
- `get` **(Defensive Guards)** (@ `ark/schema/structure/structure.ts`) -> Impact: **55.2** | LOC: 65
- `_transform` **(Many-Argument Workhorses)** (@ `ark/schema/node.ts`) -> Impact: **53.2** | LOC: 95
- `await1K` **(Compute Cores)** (@ `ark/attest/bench/await1k.ts`) -> Impact: **51.5** | LOC: 1002
- `reduceObjectJsonSchema` **(Many-Argument Workhorses)** (@ `ark/schema/structure/structure.ts`) -> Impact: **50.3** | LOC: 106
- `parseObjectLiteral` **(Many-Argument Workhorses)** (@ `ark/type/parser/objectLiteral.ts`) -> Impact: **49.3** | LOC: 119
- `intersectProps` **(Many-Argument Workhorses)** (@ `ark/schema/structure/prop.ts`) -> Impact: **46.2** | LOC: 45

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ark/util` | 28 | 1963.86 | 17.55% | 1.68% |
| `ark/attest/bench` | 6 | 1411.54 | 16.37% | 0.0% |
| `ark/type/__tests__` | 54 | 1136.16 | 1.39% | 0.62% |
| `ark/type` | 14 | 760.68 | 7.33% | 4.45% |
| `ark/attest/cache` | 5 | 572.16 | 17.72% | 0.0% |
| `ark/type/parser` | 6 | 456.96 | 13.28% | 0.0% |
| `ark/type/keywords` | 9 | 448.54 | 4.55% | 1.46% |
| `ark/attest/cli` | 4 | 421.36 | 20.05% | 11.61% |
| `ark/docs/components/playground` | 14 | 393.3 | 17.05% | 0.0% |
| `ark/json-schema` | 13 | 387.04 | 16.3% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ark/type/__tests__/integration/testSimpleConfig.ts` -> **99.9925%** Exposure
- `ark/docs/next.config.ts` -> **97.0688%** Exposure
- `ark/type/__tests__/integration/testEoptConfig.ts` -> **81.7574%** Exposure
- `ark/docs/app/docs/[[...slug]]/page.tsx` -> **75.2959%** Exposure
- `ark/util/__tests__/traits.scratch.ts` -> **74.4868%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ark/docs/components/LocalFriendlyUrl.tsx` -> **100.0%** Exposure
- `ark/docs/components/playground/errorLens.ts` -> **100.0%** Exposure
- `ark/schema/shared/errors.ts` -> **100.0%** Exposure
- `ark/schema/shared/intersections.ts` -> **100.0%** Exposure
- `ark/schema/shared/registry.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ark/type/__tests__/match.test.ts` -> **5** Orphaned Functions | **17** Duplicates
- `ark/type/__tests__/integration/testSimpleConfig.ts` -> **6** Orphaned Functions | **0** Duplicates
- `ark/type/__tests__/select.test.ts` -> **0** Orphaned Functions | **5** Duplicates
- `ark/schema/__tests__/errors.test.ts` -> **0** Orphaned Functions | **4** Duplicates
- `ark/schema/__tests__/jsonSchema.test.ts` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `929` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ark/attest/bench/await1k.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.753)
- **Top Global Matches:** file_cluster_2: 7.753, file_cluster_15: 7.812, file_cluster_17: 8.534
- **Magnitude:** 1075.54 | **LOC:** 1003 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.812; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `await1K` **(Compute Cores)** (Impact: 51.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1005`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1003`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.812
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016112
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ark/util/flatMorph.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.365)
- **Top Global Matches:** file_cluster_5: 6.365, file_cluster_12: 9.389, file_cluster_0: 9.551
- **Magnitude:** 569.98 | **LOC:** 110 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 2.441; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.2%), Connectivity (formerly Api Exposure) (50.4%), Mutation Surface (formerly State Flux) (37.3%), Complexity Load (formerly Cognitive Load) (21.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.441
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036795
  * `Imports (Out-Degree: 5):` arrays.ts, generics.ts, keys.ts, records.ts, unionToTuple.ts
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ark/attest/cli/trace.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.05)
- **Top Global Matches:** file_cluster_10: 7.05, file_cluster_12: 7.494, file_cluster_15: 7.592
- **Magnitude:** 361.98 | **LOC:** 788 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (26.7%)
- **Documentation Coverage:** 91.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findNodeByPreference` **(Callbacks & Closures)** (Impact: 19.8)
  * `analyzeTypeInstantiations` **(Defensive Guards)** (Impact: 19.5)
  * `findCallExpressionInRange` **(Callbacks & Closures)** (Impact: 15.2)
  * `processDurationEntry` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `collectFunctionStats` **(Compute Cores)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ts.ts, config.ts, shared.ts, fs, node:child_process, node:fs, node:path, typescript
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ark/type/keywords/string.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.871)
- **Top Global Matches:** file_cluster_15: 5.871, file_cluster_10: 7.461, file_cluster_16: 8.241
- **Magnitude:** 223.1 | **LOC:** 968 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.505; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (50.4%), Mutation Surface (formerly State Flux) (21.5%), Debt Markers (formerly Tech Debt) (13.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tryParseDatePattern` **(Compute Cores)** (Impact: 26.2)
  * `isLuhnValid` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* // https://github.com/validatorjs/validator.js/blob/master/src/lib/isLuhnNumber.js
  * `regexStringNode` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* // non-trivial expressions should have an explanation or attribution
  * `parseJson` **(Defensive Guards)** (Impact: 4.4)
  * `morphs` **(Compute Cores)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 340`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 8`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 99`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.505
  * `Betweenness (structural):` 0.000126 | `Closeness (structural):` 0.098148
  * `Imports (Out-Degree: 4):` attributes.ts, module.ts, scope.ts, number.ts, schema, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ark/type/nary.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.634)
- **Top Global Matches:** file_cluster_0: 5.634, file_cluster_2: 8.976, file_cluster_13: 9.487
- **Magnitude:** 204.82 | **LOC:** 2649 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 5.993; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Mutation Surface (formerly State Flux) (39.7%), Connectivity (formerly Api Exposure) (26.1%), Complexity Load (formerly Cognitive Load) (9.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 1564`
* *Risk/State:* State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.993
  * `Betweenness (structural):` 0.000413 | `Closeness (structural):` 0.112354
  * `Imports (Out-Degree: 5):` attributes.ts, keywords.ts, type.ts, instantiate.ts, object.ts, schema, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ark/attest/assert/chainableAssertions.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_12: 6.259, file_cluster_5: 7.477, file_cluster_15: 9.603
- **Magnitude:** 185.56 | **LOC:** 393 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.1%), Connectivity (formerly Api Exposure) (43.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `snap` **(Defensive Guards)** (Impact: 17.7)
  * `toFile` **(Defensive Guards)** (Impact: 14.8)
  * `inline` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* // Use variadic args to distinguish undefined being passed explicitly from no args
  * `immediateAssertion` **(Compute Cores)** (Impact: 10.7)
  * `unwrap` **(Defensive Guards)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.923
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.014943
  * `Imports (Out-Degree: 6):` snapshots.ts, writeAssertionCache.ts, config.ts, utils.ts, assertions.ts, attest.ts, fs, util...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ark/attest/bench/bench.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.633)
- **Top Global Matches:** file_cluster_0: 7.633, file_cluster_12: 8.487, file_cluster_16: 8.877
- **Magnitude:** 179.56 | **LOC:** 362 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 2.879; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.2%), Mutation Surface (formerly State Flux) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `benchFn` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `createAssertion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `createStatMethod` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `markAssertion` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `loopCalls` **(Callbacks & Closures)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.879
  * `Betweenness (structural):` 0.000329 | `Closeness (structural):` 0.023909
  * `Imports (Out-Degree: 7):` config.ts, utils.ts, await1k.ts, baseline.ts, call1k.ts, measure.ts, type.ts, fs...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `ark/util/arrays.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.387)
- **Top Global Matches:** file_cluster_0: 8.387, file_cluster_5: 10.061, file_cluster_12: 10.102
- **Magnitude:** 178.5 | **LOC:** 510 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **4**; blast radius 9.922; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.3%), Guard Balance (formerly Safety Score) (54.0%), Mutation Surface (formerly State Flux) (46.9%), Complexity Load (formerly Cognitive Load) (19.8%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDuplicatesOf` **(Defensive Guards)** (Impact: 17.8)
    * *Intent:* /** * Extracts duplicated elements and their indices from an array, returning them. * * Note that gi...
  * `appendUnique` **(Defensive Guards)** (Impact: 16.7)
    * *Intent:* /** * Appends a value or concatenates an array to an array if it is not already included, returning ...
  * `conflatenate` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* /** * Concatenates an element or list with a readonly list */
  * `arrayEquals` **(Defensive Guards)** (Impact: 10.6)
  * `getPath` **(Callbacks & Closures)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 316`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 42`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.922
  * `Betweenness (structural):` 0.000409 | `Closeness (structural):` 0.044496
  * `Imports (Out-Degree: 4):` functions.ts, generics.ts, intersections.ts, numbers.ts
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `ark/util/serialize.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.531)
- **Top Global Matches:** file_cluster_3: 11.531, file_cluster_8: 16.182, file_cluster_6: 28.381
- **Magnitude:** 178.0 | **LOC:** 241 | **CtrlFlow:** 43.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 1.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.3%), Connectivity (formerly Api Exposure) (57.0%), Guard Balance (formerly Safety Score) (47.4%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_serialize` **(Defensive Guards)** (Impact: 44.2)
  * `stringifyUnquoted` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `printable` **(Defensive Guards)** (Impact: 30.3)
  * `describeCollapsibleDate` **(Compute Cores)** (Impact: 26.0)
    * *Intent:* /** * Converts a Date instance to a human-readable description relative to its precision */
  * `print` **(Callbacks & Closures)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.122
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.022807
  * `Imports (Out-Degree: 5):` arrays.ts, domain.ts, primitive.ts, records.ts, registry.ts
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `ark/attest/cache/writeAssertionCache.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.698)
- **Top Global Matches:** file_cluster_10: 7.698, file_cluster_9: 7.773, file_cluster_15: 8.429
- **Magnitude:** 164.88 | **LOC:** 352 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 2.596; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.4%), Mutation Surface (formerly State Flux) (61.8%), Guard Balance (formerly Safety Score) (51.9%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getJSDocFromSymbol` **(Compute Cores)** (Impact: 23.4)
    * *Intent:* /** * Extract JSDoc comments from a symbol's declarations */
  * `getCompletions` **(Defensive Guards)** (Impact: 21.8)
  * `compareTsTypes` **(Compute Cores)** (Impact: 16.7)
  * `addDiagnosticDataFrom` **(Defensive Guards)** (Impact: 14.9)
  * `extractJSDocFromArgument` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * Extract JSDoc comments associated with the first argument of a call expression */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.596
  * `Betweenness (structural):` 0.000121 | `Closeness (structural):` 0.027666
  * `Imports (Out-Degree: 4):` config.ts, utils.ts, ts.ts, utils.ts, fs, util, typescript
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `ark/fs/fs.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.583)
- **Top Global Matches:** file_cluster_12: 8.583, file_cluster_10: 8.97, file_cluster_5: 10.056
- **Magnitude:** 164.56 | **LOC:** 242 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 1.227; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.3%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `walkPaths` **(Defensive Guards)** (Impact: 28.6)
  * `findPackageRoot` **(Defensive Guards)** (Impact: 8.0)
  * `findPackageAncestors` **(Defensive Guards)** (Impact: 7.8)
  * `filePath` **(Callbacks & Closures)** (Impact: 6.3)
    * *Intent:* /** Fetch the file and directory paths from a path, uri, or `import.meta.url` */
  * `ensureDir` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 35`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.227
  * `Betweenness (structural):` 3.1e-05 | `Closeness (structural):` 0.007748
  * `Imports (Out-Degree: 2):` caller.ts, shell.ts, node:fs, node:os, node:path, node:process, node:url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ark/attest/cache/ts.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.402)
- **Top Global Matches:** file_cluster_12: 6.402, file_cluster_10: 7.71, file_cluster_15: 8.14
- **Magnitude:** 157.18 | **LOC:** 339 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 1.801; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.7%), Connectivity (formerly Api Exposure) (68.5%), Guard Balance (formerly Safety Score) (53.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nearestBoundingCallExpression` **(Defensive Guards)** (Impact: 10.9)
  * `constructor` **(Compute Cores)** (Impact: 10.3)
  * `getSourceFileOrThrow` **(Compute Cores)** (Impact: 8.6)
  * `instantiateTsconfigFromPath` **(Defensive Guards)** (Impact: 7.2)
  * `getStringifiableType` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 22`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.801
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.023468
  * `Imports (Out-Degree: 1):` config.ts, fs, util, vfs, node:fs, node:path, typescript
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ark/fast-check/arktypeFastCheck.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.614)
- **Top Global Matches:** file_cluster_8: 9.614, file_cluster_6: 10.848, file_cluster_4: 18.335
- **Magnitude:** 147.6 | **LOC:** 209 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 2.171; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (54.7%), Complexity Load (formerly Cognitive Load) (49.8%), Connectivity (formerly Api Exposure) (33.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildArbitrary` **(Compute Cores)** (Impact: 45.2)
  * `buildStructureArbitrary` **(Defensive Guards)** (Impact: 29.6)
  * `buildObjectArbitrary` **(Generic / Templated Code)** (Impact: 7.7)
  * `buildIndexSignatureArbitrary` **(Generic / Templated Code)** (Impact: 7.7)
  * `getSpreadVariadicElementsTuple` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.171
  * `Betweenness (structural):` 0.000108 | `Closeness (structural):` 0.009298
  * `Imports (Out-Degree: 5):` array.ts, domain.ts, object.ts, proto.ts, fastCheckContext.ts, schema, util, arktype...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `ark/util/numbers.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.438)
- **Top Global Matches:** file_cluster_0: 7.438, file_cluster_10: 8.745, file_cluster_15: 9.052
- **Magnitude:** 139.44 | **LOC:** 269 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 4.525; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (77.8%), Guard Balance (formerly Safety Score) (52.8%), Complexity Load (formerly Cognitive Load) (31.7%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseNumeric` **(Defensive Guards)** (Impact: 27.2)
  * `nearestFloat` **(Compute Cores)** (Impact: 19.9)
    * *Intent:* * @param {"+" | "-"} [direction="+"] - The direction to find the nearest float. "+" for the next flo...
  * `tryParseWellFormedBigint` **(Defensive Guards)** (Impact: 6.6)
  * `tryParseNumber` **(Generic / Templated Code)** (Impact: 5.4)
  * `tryParseInteger` **(Generic / Templated Code)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.525
  * `Betweenness (structural):` 0.000131 | `Closeness (structural):` 0.037517
  * `Imports (Out-Degree: 2):` errors.ts, strings.ts
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ark/json-schema/object.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.576)
- **Top Global Matches:** file_cluster_12: 7.576, file_cluster_10: 8.287, file_cluster_9: 8.621
- **Magnitude:** 133.12 | **LOC:** 275 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.769; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Guard Balance (formerly Safety Score) (57.2%), Complexity Load (formerly Cognitive Load) (27.6%), Connectivity (formerly Api Exposure) (16.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseMinMaxProperties` **(Defensive Guards)** (Impact: 23.2)
  * `parseRequiredAndOptionalKeys` **(Compute Cores)** (Impact: 21.2)
  * `parseAdditionalProperties` **(Callbacks & Closures)** (Impact: 15.1)
  * `jsonSchemaObjectAdditionalPropertiesValidator` **(Compute Cores)** (Impact: 8.1)
  * `jsonSchemaObjectMaxPropertiesValidator` **(Callbacks & Closures)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009987
  * `Imports (Out-Degree: 3):` errors.ts, json.ts, scope.ts, schema, util, arktype
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ark/type/parser/reduce/dynamic.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.479)
- **Top Global Matches:** file_cluster_12: 5.479, file_cluster_5: 7.257, file_cluster_15: 8.663
- **Magnitude:** 131.1 | **LOC:** 237 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **8**; blast radius 6.51; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.1%), Complexity Load (formerly Cognitive Load) (61.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pushRootToBranch` **(Defensive Guards)** (Impact: 13.9)
  * `previousOperator` **(Defensive Guards)** (Impact: 7.7)
  * `reduceLeftBound` **(Compute Cores)** (Impact: 6.2)
  * `finalizeBranches` **(I/O & Config Routines)** (Impact: 5.2)
  * `applyPrefixes` **(Generic / Templated Code)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.51
  * `Betweenness (structural):` 0.001765 | `Closeness (structural):` 0.103127
  * `Imports (Out-Degree: 6):` attributes.ts, operand.ts, operator.ts, tokens.ts, string.ts, shared.ts, schema, util
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `ark/type/parser/tupleLiteral.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.075)
- **Top Global Matches:** file_cluster_0: 8.075, file_cluster_15: 8.238, file_cluster_9: 8.512
- **Magnitude:** 126.48 | **LOC:** 397 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 3.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.4%), Connectivity (formerly Api Exposure) (60.0%), Guard Balance (formerly Safety Score) (54.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseTupleLiteral` **(Compute Cores)** (Impact: 22.0)
  * `appendSpreadBranch` **(Compute Cores)** (Impact: 16.6)
  * `appendRequiredElement` **(Compute Cores)** (Impact: 11.5)
  * `appendVariadicElement` **(Compute Cores)** (Impact: 9.6)
  * `appendDefaultableElement` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.246
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.0953
  * `Imports (Out-Degree: 2):` definition.ts, property.ts, schema, util
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `ark/docs/public/llms.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 123.58 | **LOC:** 6179 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ark/type/scope.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.493)
- **Top Global Matches:** file_cluster_0: 7.493, file_cluster_12: 8.95, file_cluster_5: 9.048
- **Magnitude:** 118.48 | **LOC:** 481 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **16**; blast radius 28.782; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (93.1%), Guard Balance (formerly Safety Score) (50.9%), Mutation Surface (formerly State Flux) (15.1%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `preparseOwnAliasEntry` **(Stateful Encapsulated Methods)** (Impact: 17.6)
  * `parseOwnDefinitionFormat` **(Compute Cores)** (Impact: 13.1)
  * `normalizeRootScopeValue` **(Encapsulated Accessors)** (Impact: 4.5)
  * `preparseOwnDefinitionFormat` **(Stateful Encapsulated Methods)** (Impact: 4.0)
  * `ambientAttachments` **(Callbacks & Closures)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.782
  * `Betweenness (structural):` 0.035782 | `Closeness (structural):` 0.16421
  * `Imports (Out-Degree: 15):` declare.ts, fn.ts, generic.ts, keywords.ts, match.ts, module.ts, nary.ts, infer.ts...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `ark/attest/cache/snapshots.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.486)
- **Top Global Matches:** file_cluster_10: 6.486, file_cluster_15: 7.497, file_cluster_12: 7.776
- **Magnitude:** 117.38 | **LOC:** 249 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 1.094; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.3%), Guard Balance (formerly Safety Score) (52.7%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `summarizeSnapUpdate` **(Defensive Guards)** (Impact: 11.4)
  * `writeUpdates` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // Waiting until process exit to write snapshots avoids invalidating existing source positions
  * `resolveSnapshotPath` **(Defensive Guards)** (Impact: 7.3)
  * `getSnapshotByName` **(Defensive Guards)** (Impact: 6.4)
  * `queueSnapshotUpdate` **(Callbacks & Closures)** (Impact: 6.3)
    * *Intent:* /** * Writes the update and position to cacheDir, which will eventually be read and copied to the so...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.094
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.018844
  * `Imports (Out-Degree: 4):` config.ts, utils.ts, ts.ts, utils.ts, fs, util, node:fs, node:path...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ark/type/match.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.801)
- **Top Global Matches:** file_cluster_0: 7.801, file_cluster_15: 9.173, file_cluster_10: 9.272
- **Magnitude:** 114.54 | **LOC:** 462 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 6.108; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.7%), Mutation Surface (formerly State Flux) (53.0%), Connectivity (formerly Api Exposure) (43.8%), Complexity Load (formerly Cognitive Load) (15.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default` **(Compute Cores)** (Impact: 14.2)
  * `caseEntries` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `at` **(Compute Cores)** (Impact: 9.0)
  * `constructor` **(Callbacks & Closures)** (Impact: 5.7)
  * `case` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.108
  * `Betweenness (structural):` 0.000345 | `Closeness (structural):` 0.112354
  * `Imports (Out-Degree: 5):` attributes.ts, keywords.ts, string.ts, scope.ts, base.ts, schema, util
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `ark/util/scanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.57)
- **Top Global Matches:** file_cluster_0: 6.57, file_cluster_15: 8.383, file_cluster_11: 8.984
- **Magnitude:** 113.68 | **LOC:** 190 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.0%), Complexity Load (formerly Cognitive Load) (58.3%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shiftUntilEscapable` **(Compute Cores)** (Impact: 14.8)
  * `shiftUntil` **(Compute Cores)** (Impact: 6.1)
  * `writeUnmatchedGroupCloseMessage` **(Parameter Forwarders)** (Impact: 3.9)
  * `sliceChars` **(Parameter Forwarders)** (Impact: 3.6)
  * `shiftUntilLookahead` **(Callbacks & Closures)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.020622
  * `Imports (Out-Degree: 2):` records.ts, strings.ts
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ark/type/parser/objectLiteral.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.428)
- **Top Global Matches:** file_cluster_6: 8.428, file_cluster_8: 13.142, file_cluster_4: 14.303
- **Magnitude:** 112.14 | **LOC:** 356 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 3.7; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.1%), Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (31.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseObjectLiteral` **(Many-Argument Workhorses)** (Impact: 49.3)
  * `preparseKey` **(Compute Cores)** (Impact: 19.5)
  * `appendNamedProp` **(Type Conversions)** (Impact: 2.8)
  * `writeInvalidUndeclaredBehaviorMessage` **(Callbacks & Closures)** (Impact: 1.9)
  * `writeInvalidSpreadTypeMessage` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.7
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.094457
  * `Imports (Out-Degree: 3):` validate.ts, definition.ts, property.ts, schema, util
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `ark/type/__tests__/match.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.862)
- **Top Global Matches:** file_cluster_10: 5.862, file_cluster_15: 8.014, file_cluster_11: 8.371
- **Magnitude:** 104.76 | **LOC:** 919 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.3%), Mutation Surface (formerly State Flux) (8.9%), Complexity Load (formerly Cognitive Load) (3.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default` **(Callbacks & Closures)** (Impact: 2.9)
  * `default` **(Callbacks & Closures)** (Impact: 2.9)
  * `three` **(Callbacks & Closures)** (Impact: 1.7)
  * `_matchOverlapping1` **(Parameter Forwarders)** (Impact: 1.6)
  * `_matchOverlapping2` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* // this will never be hit since it is a subtype of a previous case
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 200`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 62`
* *Risk/State:* State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 46`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` attest, schema, arktype, attributes.ts, match.ts
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ark/util/records.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.463)
- **Top Global Matches:** file_cluster_5: 7.463, file_cluster_0: 10.112, file_cluster_12: 10.74
- **Magnitude:** 103.22 | **LOC:** 367 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **8**; blast radius 16.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (54.0%), Mutation Surface (formerly State Flux) (22.7%), Complexity Load (formerly Cognitive Load) (12.1%)
- **Documentation Coverage:** 64.5161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitByKeys` **(Generic / Templated Code)** (Impact: 4.8)
  * `withAlphabetizedKeys` **(Callbacks & Closures)** (Impact: 3.2)
    * *Intent:* /** Copies enumerable keys of o to a new object in alphabetical order */
  * `enumValues` **(Callbacks & Closures)** (Impact: 3.2)
  * `defineProperties` **(Callbacks & Closures)** (Impact: 2.2)
    * *Intent:* /** Like Object.assign, but it will preserve getters instead of evaluating them. */
  * `hasDefinedKey` **(Callbacks & Closures)** (Impact: 2.0)
    * *Intent:* // must be defined this way to avoid https://github.com/microsoft/TypeScript/issues/55049
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.86
  * `Betweenness (structural):` 0.000513 | `Closeness (structural):` 0.04592
  * `Imports (Out-Degree: 8):` arrays.ts, domain.ts, errors.ts, flatMorph.ts, functions.ts, generics.ts, keys.ts, unionToTuple.ts
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `ark/type/__tests__/dateLiteral.test.ts` (TYPESCRIPT) | Magnitude: 15.7 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 9), Closures & Lambdas (closures: 9)
- `ark/docs/components/AutoplayDemo.tsx` (TYPESCRIPT) | Magnitude: 29.88 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 102), Variable Declarations (core_var_decl: 25), UI Components (ui_framework: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `ark/schema/refinements/exactLength.ts` (TYPESCRIPT) | Magnitude: 2.53 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Public / Exported Surface (api: 13), Variable Declarations (core_var_decl: 11)
- `ark/schema/shared/implement.ts` (TYPESCRIPT) | Magnitude: 6.33 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 225), Tab Indentation (indent_tabs: 216), Public / Exported Surface (api: 56), Branches & Conditionals (branch: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `ark/attest/__tests__/benchTemplate.ts` (TYPESCRIPT) | Magnitude: 15.76 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7), Closures & Lambdas (closures: 7)
- `ark/schema/module.ts` (TYPESCRIPT) | Magnitude: 0.73 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 34), Tab Indentation (indent_tabs: 27), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 5)
- `ark/regex/__tests__/regex.test.ts` (TYPESCRIPT) | Magnitude: 37.66 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1103), Structural Keywords (return/def/void/export) (structural_boundaries: 378), Calls & Signatures With Arguments (args: 252), Closures & Lambdas (closures: 252)
- `ark/attest/cache/writeAssertionCache.ts` (TYPESCRIPT) | Magnitude: 164.88 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Variable Declarations (core_var_decl: 79), Branches & Conditionals (branch: 50)
- `ark/util/__tests__/records.test.ts` (TYPESCRIPT) | Magnitude: 21.68 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 20), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `ark/docs/lib/shiki.ts` (TYPESCRIPT) | Magnitude: 72.38 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 20), Branches & Conditionals (branch: 17)
- `ark/schema/config.ts` (TYPESCRIPT) | Magnitude: 5.0 | Delta: **0.168** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 130), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Branches & Conditionals (branch: 60), Generics & Type Parameters (generics: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `ark/json-schema/json.ts` (TYPESCRIPT) | Magnitude: 5.28 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 14), camelCase Names (design_camel_case: 14)
- `ark/schema/structure/optional.ts` (TYPESCRIPT) | Magnitude: 4.47 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Branches & Conditionals (branch: 29), Variable Declarations (core_var_decl: 24)
- `ark/type/parser/shift/operand/date.ts` (TYPESCRIPT) | Magnitude: 37.98 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38), Tab Indentation (indent_tabs: 26), Variable Declarations (core_var_decl: 11), Branches & Conditionals (branch: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ark/attest/index.ts` (TYPESCRIPT) | Magnitude: 24.4 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 9), Imports & Includes (import: 9), Tab Indentation (indent_tabs: 8)
- `ark/schema/index.ts` (TYPESCRIPT) | Magnitude: 3.15 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 47), Public / Exported Surface (api: 47), Imports & Includes (import: 47)
- `ark/type/index.ts` (TYPESCRIPT) | Magnitude: 27.66 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Tab Indentation (indent_tabs: 18), Public / Exported Surface (api: 12), Imports & Includes (import: 12)
- `ark/util/index.ts` (TYPESCRIPT) | Magnitude: 39.48 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 24), Imports & Includes (import: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `ark/docs/components/playground/execute.ts` (TYPESCRIPT) | Magnitude: 6.94 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 4)
- `ark/docs/next.config.ts` (TYPESCRIPT) | Magnitude: 25.5 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Tab Indentation (indent_tabs: 8), Imports & Includes (import: 7), Global State (globals: 5)
- `ark/attest/bench/await1k.ts` (TYPESCRIPT) | Magnitude: 1075.54 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1005), Async & Concurrency (concurrency: 1003), Tab Indentation (indent_tabs: 1000), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `ark/util/__tests__/callable.test.ts` (TYPESCRIPT) | Magnitude: 16.24 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Calls & Signatures With Arguments (args: 25), Closures & Lambdas (closures: 14)
- `ark/util/path.ts` (TYPESCRIPT) | Magnitude: 79.46 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Branches & Conditionals (branch: 28), Variable Declarations (core_var_decl: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `ark/repo/shared.ts` (TYPESCRIPT) | Magnitude: 24.22 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `ark/repo/publish.ts` (TYPESCRIPT) | Magnitude: 16.3 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 5)
- `ark/schema/shared/intersections.ts` (TYPESCRIPT) | Magnitude: 5.18 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 142), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 27)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `ark/schema/structure/structure.ts` -> Churn: **63.09%** | Cog Load: 53.0658% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `ark/type/__tests__/pipe.test.ts` -> **chris-kreidl** (100.0% isolated ownership) | Magnitude: 82.4
- `ark/type/__tests__/realWorld.test.ts` -> **Shaun Grady** (100.0% isolated ownership) | Magnitude: 64.9

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `ark/schema/scope.ts` -> **Severity: 2.658** (Bridge: 0.0272 * Flux: 97.7478%)
- `ark/type/scope.ts` -> **Severity: 0.542** (Bridge: 0.0358 * Flux: 15.1496%)
- `ark/type/variants/base.ts` -> **Severity: 0.339** (Bridge: 0.004 * Flux: 85.6442%)
- `ark/type/parser/string.ts` -> **Severity: 0.195** (Bridge: 0.0035 * Flux: 55.9064%)
- `ark/schema/config.ts` -> **Severity: 0.191** (Bridge: 0.002 * Flux: 93.9153%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ark/schema/scope.ts` -> **Severity: 9.254** (Embedded: 0.1643 * Error Risk: 56.3165%)
- `ark/type/scope.ts` -> **Severity: 8.353** (Embedded: 0.1642 * Error Risk: 50.8662%)
- `ark/schema/shared/traversal.ts` -> **Severity: 8.223** (Embedded: 0.1292 * Error Risk: 63.6366%)
- `ark/type/attributes.ts` -> **Severity: 8.212** (Embedded: 0.1581 * Error Risk: 51.9316%)
- `ark/type/keywords/keywords.ts` -> **Severity: 7.706** (Embedded: 0.1477 * Error Risk: 52.1643%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ark/util/generics.ts` -> **Severity: 2456.2** (Blast Radius: 24.562 * Doc Risk: 100.0%)
- `ark/type/parser/definition.ts` -> **Severity: 1502.7** (Blast Radius: 15.027 * Doc Risk: 100.0%)
- `ark/type/scope.ts` -> **Severity: 1439.1** (Blast Radius: 28.782 * Doc Risk: 50.0%)
- `ark/type/parser/reduce/shared.ts` -> **Severity: 1339.0** (Blast Radius: 13.39 * Doc Risk: 100.0%)
- `ark/type/type.ts` -> **Severity: 1319.3** (Blast Radius: 26.386 * Doc Risk: 50.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 39 literal sites + 6 sites through wrappers = 45
- **`panics_and_aborts`:** 83 literal sites + 6 sites through wrappers = 89

- `throwAssertionError` (function, panics_and_aborts, primitive): 4 call sites in 3 files -- `ark/attest/assert/assertions.ts`
- `logTypePerfStats` (function, debug_prints, primitive): 2 call sites in 1 files -- `ark/attest/cli/stats.ts`
- `writeAssertionData` (function, debug_prints, primitive): 2 call sites in 2 files -- `ark/attest/fixtures.ts`
- `decodePlaygroundCode` (function, debug_prints, primitive): 1 call sites in 1 files -- `ark/docs/components/playground/utils.ts`
- `handleNegativeDelta` (function, debug_prints, primitive): 1 call sites in 1 files -- `ark/attest/bench/baseline.ts`
- `onFail` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `ark/type/__tests__/integration/onFailConfig.ts`
- `throwMissingAssertionDataError` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `ark/attest/cache/getCachedAssertions.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5949 call pairs -- scoped 29.5%, unique 0.0%, ambiguous 30.8%, external 39.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 5916 | 29.7% | 0.0% | 30.7% | 39.6% |
| javascript | 33 | 6.1% | 0.0% | 36.4% | 57.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 249 source files by call graph, 0 headers by include count, 279 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `ark/attest/assert/chainableAssertions.ts` | 121 (+4 possible) | 2 | 0 |
| `ark/schema/scope.ts` | 72 (+5 possible) | 98 | 148 |
| `ark/schema/roots/root.ts` | 66 (+31 possible) | 31 | 62 |
| `ark/util/errors.ts` | 63 (+2 possible) | 96 | 97 |
| `ark/type/variants/base.ts` | 41 | 23 | 16 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @ark/util | 174 | 174 | 0 |
| @ark/attest | 142 | 148 | 0 |
| arktype | 131 | 187 | 0 |
| @ark/schema | 119 | 120 | 0 |
| @ark/fs | 28 | 28 | 0 |
| react | 21 | 21 | 0 |
| fumadocs-ui | 13 | 16 | 0 |
| class-variance-authority | 12 | 12 | 0 |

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
