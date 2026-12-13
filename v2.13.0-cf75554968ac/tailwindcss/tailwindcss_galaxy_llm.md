# ARCHITECTURAL_BRIEF: tailwindcss
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tailwindlabs/tailwindcss.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 481 analyzed artifact(s), 113624 LOC.
- **Load-bearing artifact:** `packages/tailwindcss/src/design-system.ts` -- 54 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/oxide/src/scanner/mod.rs` -- pulls in 35 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/node/npm/wasm32-wasi/.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 538 |
| Analyzed Artifacts (Scanned) | 481 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 57 |
| Total LOC | 113624 |
| Volatility Index | 0.017 |
| % Scanned of codebase = | 89.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6128 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1364 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1291 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 54 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 309 | 101990 | 64.2% |
| RUST | 47 | 8784 | 9.8% |
| PLAINTEXT | 36 | 1 | 7.5% |
| MARKDOWN | 26 | 0 | 5.4% |
| CSS | 18 | 698 | 3.7% |
| JAVASCRIPT | 16 | 351 | 3.3% |
| JSON | 14 | 177 | 2.9% |
| YAML | 8 | 1055 | 1.7% |
| XML | 4 | 3 | 0.8% |
| HTML | 3 | 565 | 0.6% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 480 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, Declarative / Non-Code 23%, Compute Cores Files 11%, Large Core Modules (3) 8%, Callbacks & Closures Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 416 | 86.5% |
| Unknown | 1 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 61 | 12.7% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 57*

**Composition by Extension & Reason:**
- `no_extension`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rs`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 5x Unsupported Format (.toml), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Unsupported Extension: '.toml')
- `.haml`: 4x Unsupported Format (.haml)
- `.ts`: 2x Excluded (ignored directory: build), 2x Unsupported Format (.undeterminable)
- `.snap`: 4x Unsupported Format (.snap)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 4288 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.gitignore`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 2x Excluded (Unsupported Extension: '.patch')
- `.json`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 9485 LOC), 1x Zero-Density Threshold (LOC: 58, Signals: 0)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 21.2 | 5.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 30.2 | 47.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.3 | 3.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.0 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 27.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 34.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 91.5 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.2 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.9 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 100 | 44 | 0 | `packages/tailwindcss/src/candidate.ts` |
| cleanup | 9 | 6 | 0 | `packages/@tailwindcss-cli/src/utils/disposables.ts` |
| guards | 824 | 145 | 5 | `packages/tailwindcss/src/canonicalize-candidates.ts` |
| danger | 461 | 120 | 3 | `crates/oxide/tests/scanner.rs` |
| concurrency | 4714 | 146 | 16 | `packages/tailwindcss/src/utilities.test.ts` |
| connectivity | 1400 | 237 | 6 | `packages/tailwindcss/theme.css` |
| io | 657 | 74 | 2 | `crates/oxide/src/fixtures/example.html` |
| crypto | 4 | 4 | 0 | `scripts/version-packages.mjs` |
| ipc | 2 | 2 | 0 | `crates/oxide/src/glob.rs` |
| time | 13 | 7 | 0 | `crates/oxide/tests/scanner.rs` |
| serialization | 53 | 23 | 0 | `integrations/upgrade/index.test.ts` |
| regex | 433 | 96 | 2 | `integrations/cli/index.test.ts` |
| events | 29 | 4 | 0 | `crates/oxide/src/scanner/mod.rs` |
| tests | 4950 | 156 | 14 | `packages/tailwindcss/src/utilities.test.ts` |
| docs | 754 | 94 | 3 | `packages/tailwindcss/src/utilities.ts` |
| debt | 318 | 65 | 1 | `packages/tailwindcss/src/utilities.ts` |
| mutation | 8800 | 334 | 44 | `packages/tailwindcss/src/canonicalize-candidates.ts` |
| dead_code | 78 | 33 | 0 | `crates/oxide/src/extractor/mod.rs` |
| credential | 16 | 7 | 0 | `integrations/cli/index.test.ts` |
| threat | 12 | 5 | 0 | `crates/oxide/tests/scanner.rs` |
| ml_ai | 43 | 13 | 0 | `packages/tailwindcss/src/index.test.ts` |
| ui | 164 | 28 | 0 | `crates/oxide/src/fixtures/example.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `crates/oxide/src/fixtures/example.html` (Hits: 140)
- `integrations/cli/index.test.ts` (Hits: 79)
- `integrations/upgrade/index.test.ts` (Hits: 54)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **design-system.ts** (`packages/tailwindcss/src/design-system.ts`) — 54 inbound connections
2. **utils.ts** (`integrations/utils.ts`) — 39 inbound connections
3. **ast.ts** (`packages/tailwindcss/src/ast.ts`) — 35 inbound connections
4. **plugin-api.ts** (`packages/tailwindcss/src/compat/plugin-api.ts`) — 30 inbound connections
5. **default-map.ts** (`packages/tailwindcss/src/utils/default-map.ts`) — 28 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`crates/oxide/src/scanner/mod.rs`) — 35 outbound dependencies
2. **mod.rs** (`crates/oxide/src/extractor/mod.rs`) — 27 outbound dependencies
3. **mod.rs** (`crates/oxide/src/extractor/pre_processors/mod.rs`) — 26 outbound dependencies
4. **migrate.ts** (`packages/@tailwindcss-upgrade/src/codemods/template/migrate.ts`) — 21 outbound dependencies
5. **migrate-js-config.ts** (`packages/@tailwindcss-upgrade/src/codemods/config/migrate-js-config.ts`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createUtilities` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/utilities.ts`) -> Impact: **1095.2** | LOC: 5641
- `optimizeAst` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/ast.ts`) -> Impact: **299.1** | LOC: 461
  * *Intent:* // Optimize the AST for printing where all the special nodes that require custom // handling are handled such that the printing is a 1-to-1 transforma...
- `parse` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/css-parser.ts`) -> Impact: **274.2** | LOC: 531
- `parseCss` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/index.ts`) -> Impact: **239.7** | LOC: 567
- `modernizeArbitraryValuesVariant` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/canonicalize-candidates.ts`) -> Impact: **233.4** | LOC: 372
- `buildPluginApi` **(Defensive Guards)** (@ `packages/tailwindcss/src/compat/plugin-api.ts`) -> Impact: **232.4** | LOC: 462
- `createVariants` **(Compute Cores)** (@ `packages/tailwindcss/src/variants.ts`) -> Impact: **228.9** | LOC: 816
- `test` **(Many-Argument Workhorses)** (@ `integrations/utils.ts`) -> Impact: **182.1** | LOC: 377
- `transform` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/ast.ts`) -> Impact: **180.3** | LOC: 208
- `constantFoldDeclarationAst` **(Many-Argument Workhorses)** (@ `packages/tailwindcss/src/constant-fold-declaration.ts`) -> Impact: **175.0** | LOC: 244

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/tailwindcss/src` | 58 | 17941.1 | 26.89% | 2.27% |
| `integrations/vite` | 19 | 5631.14 | 17.84% | 0.0% |
| `crates/node/npm/wasm32-wasi` | 3 | 5002.0 | 0.0% | 0.0% |
| `packages/tailwindcss/src/compat` | 24 | 3678.48 | 25.16% | 0.0% |
| `packages/@tailwindcss-upgrade/src/codemods/template` | 31 | 2230.74 | 26.39% | 0.6% |
| `packages/@tailwindcss-upgrade/src/codemods/css` | 26 | 2225.88 | 43.79% | 1.75% |
| `integrations/postcss` | 8 | 1523.1 | 4.6% | 0.0% |
| `packages/tailwindcss/src/utils` | 29 | 1162.16 | 26.64% | 2.82% |
| `crates/oxide/src/extractor` | 15 | 990.34 | 6.59% | 28.29% |
| `crates/oxide/src/extractor/pre_processors` | 14 | 871.16 | 19.19% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/oxide/src/extractor/named_variant_machine.rs` -> **98.2626%** Exposure
- `crates/oxide/src/extractor/arbitrary_variable_machine.rs` -> **90.7281%** Exposure
- `crates/oxide/src/extractor/mod.rs` -> **86.4888%** Exposure
- `crates/node/src/lib.rs` -> **84.1131%** Exposure
- `crates/oxide/src/main.rs` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/@tailwindcss-cli/src/utils/args.ts` -> **100.0%** Exposure
- `packages/@tailwindcss-cli/src/utils/disposables.ts` -> **100.0%** Exposure
- `packages/@tailwindcss-cli/src/utils/format-ns.ts` -> **100.0%** Exposure
- `packages/@tailwindcss-cli/src/utils/renderer.ts` -> **100.0%** Exposure
- `packages/@tailwindcss-node/src/instrumentation.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/tailwindcss/src/utilities.ts` -> **0** Orphaned Functions | **45** Duplicates
- `packages/tailwindcss/src/walk.test.ts` -> **0** Orphaned Functions | **42** Duplicates
- `packages/tailwindcss/src/compat/plugin-api.test.ts` -> **1** Orphaned Functions | **32** Duplicates
- `packages/tailwindcss/src/index.test.ts` -> **0** Orphaned Functions | **27** Duplicates
- `crates/oxide/src/extractor/mod.rs` -> **25** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `808` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/node/npm/wasm32-wasi/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/utilities.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.461)
- **Top Global Matches:** file_cluster_2: 4.461, file_cluster_10: 5.744, file_cluster_17: 6.046
- **Magnitude:** 3765.25 | **LOC:** 29983 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 54.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.8%), Concurrency Surface (formerly Concurrency) (76.8%), Guard Balance (formerly Safety Score) (48.1%), Mutation Surface (formerly State Flux) (8.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 1041
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1049`, Calls & Signatures With Arguments `args: 356`, Function Declarations `func_start: 342`
* *Risk/State:* State Mutation `state_mutation: 32`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 1031`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 1039`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` , run, utilities, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integrations/vite/index.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.953)
- **Top Global Matches:** file_cluster_2: 3.953, file_cluster_10: 4.453, file_cluster_13: 5.029
- **Magnitude:** 3159.4 | **LOC:** 1278 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.8%), Guard Balance (formerly Safety Score) (48.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.5%), Mutation Surface (formerly State Flux) (10.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 96
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 28`
* *Defense:* Documentation Blocks `doc: 13`, Test Assertions `test: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/utilities.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.806)
- **Top Global Matches:** file_cluster_4: 7.806, file_cluster_6: 9.964, file_cluster_15: 14.173
- **Magnitude:** 3111.54 | **LOC:** 6690 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 46.2%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **13**; blast radius 5.711; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.5%), Debt Markers (formerly Tech Debt) (66.1%), Mutation Surface (formerly State Flux) (59.0%), Guard Balance (formerly Safety Score) (52.6%)
- **Documentation Coverage:** 68.3824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createUtilities` **(Many-Argument Workhorses)** (Impact: 1095.2)
  * `suggest` **(Many-Argument Workhorses)** (Impact: 168.7)
  * `createCssUtility` **(Compute Cores)** (Impact: 137.0)
  * `functionalUtility` **(Many-Argument Workhorses)** (Impact: 113.5)
  * `resolveValueFunction` **(Many-Argument Workhorses)** (Impact: 107.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 375
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 697`, Structural Keywords (return/def/void/export) `structural_boundaries: 1015`, Calls & Signatures With Arguments `args: 463`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 131`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 45`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 82`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.711
  * `Betweenness (structural):` 0.002173 | `Closeness (structural):` 0.097681
  * `Imports (Out-Degree: 13):` ast, candidate, design-system, feature-flags, theme, compare-breakpoints, default-map, escape...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/canonicalize-candidates.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.749)
- **Top Global Matches:** file_cluster_8: 7.749, file_cluster_6: 10.166, file_cluster_4: 18.491
- **Magnitude:** 2147.32 | **LOC:** 2909 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **20**; blast radius 2.243; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.5%), Guard Balance (formerly Safety Score) (59.1%), Complexity Load (formerly Cognitive Load) (54.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `modernizeArbitraryValuesVariant` **(Many-Argument Workhorses)** (Impact: 233.4)
  * `collapseCandidates` **(Many-Argument Workhorses)** (Impact: 122.5)
  * `arbitraryUtilities` **(Many-Argument Workhorses)** (Impact: 98.0)
  * `collapseGroup` **(Compute Cores)** (Impact: 86.0)
  * `tryReplacements` **(Many-Argument Workhorses)** (Impact: 82.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 152 instances
* *State Mutation (weighted view):* 464
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 452`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 160`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.243
  * `Betweenness (structural):` 0.006239 | `Closeness (structural):` 0.070841
  * `Imports (Out-Degree: 20):` apply, ast, attribute-selector-parser, candidate, canonicalize-calc-expressions, apply-config-to-theme, constant-fold-declaration, design-system...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/ast.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.304)
- **Top Global Matches:** file_cluster_6: 7.304, file_cluster_8: 11.436, file_cluster_4: 14.279
- **Magnitude:** 1002.82 | **LOC:** 934 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **9**; blast radius 21.1; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Connectivity (formerly Api Exposure) (75.7%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `optimizeAst` **(Many-Argument Workhorses)** (Impact: 299.1)
    * *Intent:* // Optimize the AST for printing where all the special nodes that require custom // handling are han...
  * `transform` **(Many-Argument Workhorses)** (Impact: 180.3)
  * `toCss` **(Many-Argument Workhorses)** (Impact: 62.3)
  * `stringify` **(Many-Argument Workhorses)** (Impact: 57.8)
  * `isVariableUsed` **(Many-Argument Workhorses)** (Impact: 19.2)
    * *Intent:* // Find out if a variable is either used directly or if any of the variables that depend on it are /...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.1
  * `Betweenness (structural):` 0.006348 | `Closeness (structural):` 0.132156
  * `Imports (Out-Degree: 8):` , css-parser, design-system, source, theme, default-map, variables, value-parser...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/compat/plugin-api.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_10: 6.772, file_cluster_15: 7.158, file_cluster_11: 8.796
- **Magnitude:** 892.26 | **LOC:** 4640 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.6%), Guard Balance (formerly Safety Score) (47.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.7%), Complexity Load (formerly Cognitive Load) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadModule` **(Defensive Guards)** (Impact: 11.3)
  * `loadModule` **(Callbacks & Closures)** (Impact: 10.0)
  * `module` **(Defensive Guards)** (Impact: 9.1)
  * `module` **(Callbacks & Closures)** (Impact: 8.1)
  * `parseValue` **(Defensive Guards)** (Impact: 6.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 616`, Calls & Signatures With Arguments `args: 371`, Function Declarations `func_start: 290`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Duplicated Logic `duplicate_logic: 32`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 287`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 197`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., plugin, run, default-theme, plugin-api, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integrations/postcss/next.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.395)
- **Top Global Matches:** file_cluster_10: 4.395, file_cluster_2: 5.746, file_cluster_13: 6.818
- **Magnitude:** 887.89 | **LOC:** 487 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (36.8%), Mutation Surface (formerly State Flux) (26.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 136
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 8`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/compat/plugin-api.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.7)
- **Top Global Matches:** file_cluster_6: 10.7, file_cluster_8: 10.856, file_cluster_4: 17.856
- **Magnitude:** 858.98 | **LOC:** 637 | **CtrlFlow:** 36.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **19**; blast radius 14.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Connectivity (formerly Api Exposure) (62.6%), Guard Balance (formerly Safety Score) (59.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildPluginApi` **(Defensive Guards)** (Impact: 232.4)
  * `matchUtilities` **(Many-Argument Workhorses)** (Impact: 120.6)
  * `matchVariant` **(Defensive Guards)** (Impact: 97.2)
  * `compileFn` **(Defensive Guards)** (Impact: 74.8)
  * `addVariant` **(Compute Cores)** (Impact: 31.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.415
  * `Betweenness (structural):` 0.004826 | `Closeness (structural):` 0.061794
  * `Imports (Out-Degree: 18):` .., apply, ast, candidate, css-functions, css-parser, design-system, selector-parser...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `integrations/utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.35)
- **Top Global Matches:** file_cluster_4: 7.35, file_cluster_12: 11.365, file_cluster_15: 11.747
- **Magnitude:** 794.6 | **LOC:** 697 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **11**; blast radius 36.403; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (94.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Many-Argument Workhorses)** (Impact: 182.1)
  * `spawn` **(Compute Cores)** (Impact: 48.1)
  * `exec` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `parseSourceMap` **(Defensive Guards)** (Impact: 19.2)
  * `overwriteVersionsInPackageJson` **(Compute Cores)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 199
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 79`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 3`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.403
  * `Betweenness (structural):` 0.000338 | `Closeness (structural):` 0.081081
  * `Imports (Out-Degree: 2):` line-table, escape, dedent, fast-glob, node:child_process, promises, node:os, node:path...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/variants.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.787)
- **Top Global Matches:** file_cluster_4: 5.787, file_cluster_6: 9.321, file_cluster_15: 12.683
- **Magnitude:** 790.44 | **LOC:** 1236 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 4.525; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (72.1%), Guard Balance (formerly Safety Score) (60.5%), Connectivity (formerly Api Exposure) (35.3%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createVariants` **(Compute Cores)** (Impact: 228.9)
  * `staticVariant` **(Many-Argument Workhorses)** (Impact: 83.9)
  * `compare` **(Compute Cores)** (Impact: 60.6)
  * `fromAst` **(Compute Cores)** (Impact: 19.2)
  * `compoundsWith` **(Compute Cores)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.525
  * `Betweenness (structural):` 0.000849 | `Closeness (structural):` 0.096482
  * `Imports (Out-Degree: 10):` , ast, candidate, compile, design-system, theme, compare-breakpoints, default-map...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `scripts/version-packages.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.294)
- **Top Global Matches:** file_cluster_10: 5.294, file_cluster_2: 6.535, file_cluster_13: 7.434
- **Magnitude:** 673.92 | **LOC:** 179 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.08; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Mutation Surface (formerly State Flux) (98.0%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 9`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` node:child_process, node:crypto, promises, node:os, node:path, node:url, prettier
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/css-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.061)
- **Top Global Matches:** file_cluster_8: 11.061, file_cluster_3: 13.646, file_cluster_6: 23.456
- **Magnitude:** 631.22 | **LOC:** 718 | **CtrlFlow:** 39.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **3**; blast radius 8.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.9%), Guard Balance (formerly Safety Score) (78.1%), Connectivity (formerly Api Exposure) (41.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 274.2)
  * `parseString` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `parseAtRule` **(Compute Cores)** (Impact: 10.3)
  * `constructor` **(State Mutators)** (Impact: 6.0)
  * `parseDeclaration` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 94`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.256
  * `Betweenness (structural):` 0.000852 | `Closeness (structural):` 0.103806
  * `Imports (Out-Degree: 3):` ast, line-table, source
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/index.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.973)
- **Top Global Matches:** file_cluster_10: 6.973, file_cluster_15: 7.822, file_cluster_11: 8.286
- **Magnitude:** 629.68 | **LOC:** 6301 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (81.1%), Guard Balance (formerly Safety Score) (46.3%), Mutation Surface (formerly State Flux) (8.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadStylesheet` **(Compute Cores)** (Impact: 11.1)
  * `loadStylesheet` **(Compute Cores)** (Impact: 4.8)
  * `loadStylesheet` **(Callbacks & Closures)** (Impact: 4.5)
  * `loadStylesheet` **(Parameter Forwarders)** (Impact: 3.3)
  * `module` **(I/O & Config Routines)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 413
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 544`, Calls & Signatures With Arguments `args: 294`, Function Declarations `func_start: 229`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 27`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 393`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 422`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` , plugin-api, plugin, run, node:fs, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.758)
- **Top Global Matches:** file_cluster_6: 6.758, file_cluster_4: 12.221, file_cluster_8: 13.655
- **Magnitude:** 617.04 | **LOC:** 867 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 1.997; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Concurrency Surface (formerly Concurrency) (81.2%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseCss` **(Many-Argument Workhorses)** (Impact: 239.7)
  * `build` **(Compute Cores)** (Impact: 36.1)
  * `build` **(Compute Cores)** (Impact: 30.1)
  * `parseThemeOptions` **(Compute Cores)** (Impact: 18.0)
  * `onCircularDependency` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 71 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 76`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.997
  * `Betweenness (structural):` 0.000256 | `Closeness (structural):` 0.002079
  * `Imports (Out-Degree: 20):` package.json, apply, ast, at-import, apply-compat-hooks, types, plugin-api, compile...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/@tailwindcss-upgrade/src/codemods/template/migrate.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.623)
- **Top Global Matches:** file_cluster_10: 4.623, file_cluster_2: 5.882, file_cluster_13: 6.671
- **Magnitude:** 572.46 | **LOC:** 130 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 19`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` default-map, version, migrate, node, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/@tailwindcss-vite/src/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.244)
- **Top Global Matches:** file_cluster_4: 7.244, file_cluster_6: 8.759, file_cluster_12: 13.524
- **Magnitude:** 551.58 | **LOC:** 632 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 3.101; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.2%), Complexity Load (formerly Cognitive Load) (93.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.9%)
- **Documentation Coverage:** 91.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tailwindcss` **(Compute Cores)** (Impact: 95.1)
  * `generate` **(Many-Argument Workhorses)** (Impact: 77.8)
    * *Intent:* // Generate the CSS for the root file. This can return false if the file is // not considered a Tail...
  * `createRoot` **(Defensive Guards)** (Impact: 30.2)
  * `hotUpdate` **(Compute Cores)** (Impact: 29.4)
  * `handler` **(Defensive Guards)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.02047
  * `Imports (Out-Degree: 0):` node, require-cache, oxide, node:fs, promises, node:path, vite
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/candidate.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.616)
- **Top Global Matches:** file_cluster_8: 6.616, file_cluster_6: 11.133, file_cluster_4: 19.681
- **Magnitude:** 548.46 | **LOC:** 1179 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **7**; blast radius 10.219; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (63.4%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (44.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseCandidate` **(Compute Cores)** (Impact: 94.0)
  * `parseVariant` **(Many-Argument Workhorses)** (Impact: 92.6)
  * `printCandidate` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `recursivelyEscapeUnderscores` **(Compute Cores)** (Impact: 24.8)
  * `printVariant` **(Compute Cores)** (Impact: 23.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.219
  * `Betweenness (structural):` 0.001792 | `Closeness (structural):` 0.106261
  * `Imports (Out-Degree: 7):` design-system, decode-arbitrary-value, default-map, is-valid-arbitrary, segment, value-parser, walk
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `integrations/vite/resolvers.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.932)
- **Top Global Matches:** file_cluster_10: 3.932, file_cluster_2: 4.256, file_cluster_17: 5.733
- **Magnitude:** 463.9 | **LOC:** 312 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (25.6%), Complexity Load (formerly Cognitive Load) (21.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/@tailwindcss-upgrade/src/codemods/config/migrate-js-config.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.216)
- **Top Global Matches:** file_cluster_6: 6.216, file_cluster_8: 11.849, file_cluster_4: 13.259
- **Magnitude:** 439.7 | **LOC:** 554 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 1.488; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (82.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `migrateTheme` **(Many-Argument Workhorses)** (Impact: 107.7)
  * `canMigrateConfig` **(Compute Cores)** (Impact: 40.1)
    * *Intent:* // Applies heuristics to determine if we can attempt to migrate the config
  * `migrateContent` **(Defensive Guards)** (Impact: 38.5)
  * `removeUnnecessarySpacingKeys` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `migrateJsConfig` **(Many-Argument Workhorses)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 40`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.488
  * `Betweenness (structural):` 0.000359 | `Closeness (structural):` 0.004678
  * `Imports (Out-Degree: 15):` compile, default-theme, ast, apply-config-to-theme, apply-keyframes-to-theme, resolve-config, types, container...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `integrations/vite/react-router.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.439)
- **Top Global Matches:** file_cluster_10: 4.439, file_cluster_2: 5.797, file_cluster_13: 6.806
- **Magnitude:** 425.91 | **LOC:** 267 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.1%), Complexity Load (formerly Cognitive Load) (35.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tailwindcss/src/constant-fold-declaration.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 23.381)
- **Top Global Matches:** file_cluster_3: 23.381, file_cluster_1: 25.478, file_cluster_8: 44.993
- **Magnitude:** 399.7 | **LOC:** 294 | **CtrlFlow:** 56.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Complexity Load (formerly Cognitive Load) (57.9%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (29.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constantFoldDeclarationAst` **(Many-Argument Workhorses)** (Impact: 175.0)
  * `exit` **(Compute Cores)** (Impact: 144.6)
  * `canonicalizeDimension` **(Compute Cores)** (Impact: 36.4)
  * `constantFoldDeclaration` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* // Assumption: We already assume that we receive somewhat valid `calc()` // expressions. So we will ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.093
  * `Betweenness (structural):` 3.5e-05 | `Closeness (structural):` 0.05709
  * `Imports (Out-Degree: 4):` dimensions, infer-data-type, value-parser, walk
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/@tailwindcss-postcss/src/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.968)
- **Top Global Matches:** file_cluster_8: 10.968, file_cluster_3: 13.393, file_cluster_6: 23.477
- **Magnitude:** 383.26 | **LOC:** 366 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.997; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Concurrency Surface (formerly Concurrency) (89.7%), Complexity Load (formerly Cognitive Load) (60.9%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Once` **(Many-Argument Workhorses)** (Impact: 152.3)
  * `tailwindcss` **(Compute Cores)** (Impact: 132.0)
  * `createCompiler` **(I/O & Config Routines)** (Impact: 11.4)
  * `getContextFromCache` **(Defensive Guards)** (Impact: 6.8)
  * `onDependency` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.997
  * `Betweenness (structural):` 0.000208 | `Closeness (structural):` 0.002079
  * `Imports (Out-Degree: 3):` ast, ast, postcss-fix-relative-paths, quick-lru, node, require-cache, oxide, node:fs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/oxide/src/scanner/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.493)
- **Top Global Matches:** file_cluster_6: 8.493, file_cluster_4: 10.405, file_cluster_0: 16.739
- **Magnitude:** 367.5 | **LOC:** 896 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **35**; blast radius 3.393; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.6%)
- **Documentation Coverage:** 82.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_walker` **(Compute Cores)** (Impact: 63.0)
    * *Intent:* /// Sets up a WalkBuilder with all source roots, gitignore rules, and source pattern matching. /// /...
  * `scan_content` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `discover_sources` **(Compute Cores)** (Impact: 32.9)
  * `walk_parallel` **(Generic / Templated Code)** (Impact: 12.5)
    * *Intent:* /// Walk the file system in parallel. Used in watch mode where the parallel walker overhead is /// a...
  * `extract` **(Generic / Templated Code)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 35 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 23`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.393
  * `Betweenness (structural):` 0.000981 | `Closeness (structural):` 0.0198
  * `Imports (Out-Degree: 8):` auto_source_detection, detect_sources, init_tracing, sources, auto_source_detection::BINARY_EXTENSIONS_GLOB, bstr::ByteSlice, crate::GlobEntry, crate::extractor::Extracted...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/tailwindcss/src/walk.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.841)
- **Top Global Matches:** file_cluster_10: 6.841, file_cluster_15: 7.806, file_cluster_2: 8.477
- **Magnitude:** 365.98 | **LOC:** 1597 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.9%), Guard Balance (formerly Safety Score) (52.8%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enter` **(Compute Cores)** (Impact: 15.5)
  * `exit` **(Compute Cores)** (Impact: 6.4)
  * `enter` **(Callbacks & Closures)** (Impact: 5.5)
  * `exit` **(Callbacks & Closures)** (Impact: 5.5)
  * `enter` **(Callbacks & Closures)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 51`
* *Risk/State:* State Mutation `state_mutation: 86`, Duplicated Logic `duplicate_logic: 42`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 110`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ast, walk, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/oxide/src/main.rs` (RUST) | Magnitude: 17.18 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 8), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/@tailwindcss-upgrade/src/codemods/template/is-safe-migration.test.ts` (TYPESCRIPT) | Magnitude: 111.47 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 22), Calls & Signatures With Arguments (args: 18)
- `packages/@tailwindcss-upgrade/src/stylesheet.ts` (TYPESCRIPT) | Magnitude: 136.4 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Calls & Signatures With Arguments (args: 28), Branches & Conditionals (branch: 26)
- `integrations/cli/config.test.ts` (TYPESCRIPT) | Magnitude: 113.98 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 255), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Async & Concurrency (concurrency: 27), File & Network I/O (io: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/@tailwindcss-upgrade/src/codemods/template/migrate.ts` (TYPESCRIPT) | Magnitude: 70.04 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Imports & Includes (import: 21), Async & Concurrency (concurrency: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/oxide/src/extractor/variant_machine.rs` (RUST) | Magnitude: 25.3 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Decorators, Annotations & Attributes (decorators: 12), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/@tailwindcss-upgrade/src/codemods/template/migrate-handle-empty-arbitrary-values.ts` (TYPESCRIPT) | Magnitude: 8.54 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 2), Imports & Includes (import: 2)
- `crates/oxide/src/extractor/mod.rs` (RUST) | Magnitude: 225.06 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 838), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 82), snake_case Names (design_snake_case: 79)
- `packages/@tailwindcss-browser/src/index.ts` (TYPESCRIPT) | Magnitude: 146.48 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Branches & Conditionals (branch: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 18)
- `packages/@tailwindcss-upgrade/src/utils/splice-changes-into-string.ts` (TYPESCRIPT) | Magnitude: 30.96 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 5)
- `packages/@tailwindcss-upgrade/src/utils/package-version.ts` (TYPESCRIPT) | Magnitude: 13.46 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Defensive Checks (assert/try/guards) (safety: 4), File & Network I/O (io: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `crates/oxide/src/lib.rs` (RUST) | Magnitude: 26.22 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 11), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `integrations/cli/index.test.ts` (TYPESCRIPT) | Magnitude: 297.84 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2270), Structural Keywords (return/def/void/export) (structural_boundaries: 175), Async & Concurrency (concurrency: 154), Test Assertions (test: 112)
- `integrations/postcss/core-as-postcss-plugin.test.ts` (TYPESCRIPT) | Magnitude: 35.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `packages/@tailwindcss-node/src/index.cts` (TYPESCRIPT) | Magnitude: 21.24 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 8), Public / Exported Surface (api: 6), Branches & Conditionals (branch: 2)
- `packages/@tailwindcss-node/src/index.ts` (TYPESCRIPT) | Magnitude: 21.26 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 8), Public / Exported Surface (api: 6), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/oxide/src/scanner/init_tracing.rs` (RUST) | Magnitude: 25.24 | Delta: **0.172** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 10), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/tailwindcss/src/compat/plugin-api.ts` (TYPESCRIPT) | Magnitude: 858.98 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 461), Branches & Conditionals (branch: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Variable Declarations (core_var_decl: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/@tailwindcss-cli/src/utils/args.ts` (TYPESCRIPT) | Magnitude: 92.58 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Branches & Conditionals (branch: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/tailwindcss/src/utilities.ts` -> Churn: **97.45%** | Cog Load: 17.6903% | Debt: 66.084%
- `packages/tailwindcss/src/canonicalize-candidates.ts` -> Churn: **88.55%** | Cog Load: 54.332% | Debt: 8.1471%
- `packages/@tailwindcss-vite/src/index.ts` -> Churn: **71.86%** | Cog Load: 92.981% | Debt: 9.2815%
- `integrations/utils.ts` -> Churn: **51.19%** | Cog Load: 94.6235% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/tailwindcss/src/ast.ts` -> **Rasso Hilber** (100.0% isolated ownership) | Magnitude: 1002.82
- `packages/tailwindcss/src/compat/plugin-api.test.ts` -> **Adam Wathan** (100.0% isolated ownership) | Magnitude: 892.26
- `integrations/postcss/next.test.ts` -> **xibeiyoumian** (100.0% isolated ownership) | Magnitude: 887.89
- `packages/tailwindcss/src/compat/plugin-api.ts` -> **Adam Wathan** (100.0% isolated ownership) | Magnitude: 858.98
- `packages/tailwindcss/src/variants.ts` -> **Robin Malfait** (100.0% isolated ownership) | Magnitude: 790.44

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/tailwindcss/src/design-system.ts` -> **Severity: 1.269** (Bridge: 0.0132 * Flux: 95.9359%)
- `packages/tailwindcss/src/intellisense.ts` -> **Severity: 0.638** (Bridge: 0.0064 * Flux: 100.0%)
- `packages/tailwindcss/src/ast.ts` -> **Severity: 0.635** (Bridge: 0.0063 * Flux: 100.0%)
- `packages/tailwindcss/src/canonicalize-candidates.ts` -> **Severity: 0.623** (Bridge: 0.0062 * Flux: 99.9236%)
- `packages/tailwindcss/src/compat/plugin-api.ts` -> **Severity: 0.483** (Bridge: 0.0048 * Flux: 99.9913%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/tailwindcss/src/ast.ts` -> **Severity: 9.156** (Embedded: 0.1322 * Error Risk: 69.2836%)
- `packages/tailwindcss/src/utils/segment.ts` -> **Severity: 8.462** (Embedded: 0.1174 * Error Risk: 72.0636%)
- `packages/tailwindcss/src/utils/default-map.ts` -> **Severity: 8.338** (Embedded: 0.1482 * Error Risk: 56.2528%)
- `packages/tailwindcss/src/walk.ts` -> **Severity: 8.285** (Embedded: 0.1312 * Error Risk: 63.1656%)
- `packages/tailwindcss/src/value-parser.ts` -> **Severity: 8.266** (Embedded: 0.1135 * Error Risk: 72.8254%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `integrations/utils.ts` -> **Severity: 3555.641** (Blast Radius: 36.403 * Doc Risk: 97.6744%)
- `packages/tailwindcss/src/utils/escape.ts` -> **Severity: 2435.5** (Blast Radius: 24.355 * Doc Risk: 100.0%)
- `packages/tailwindcss/src/design-system.ts` -> **Severity: 2353.8** (Blast Radius: 23.538 * Doc Risk: 100.0%)
- `packages/tailwindcss/src/ast.ts` -> **Severity: 2110.0** (Blast Radius: 21.1 * Doc Risk: 100.0%)
- `packages/tailwindcss/src/walk.ts` -> **Severity: 1641.9** (Blast Radius: 16.419 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 154 literal sites + 2 sites through wrappers = 156

- `never` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/tailwindcss/src/candidate.ts`
- `never` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/tailwindcss/src/utils/decode-arbitrary-value.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7821 call pairs -- scoped 28.1%, unique 0.0%, ambiguous 8.2%, external 63.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 5886 | 28.3% | 0.0% | 9.4% | 62.2% |
| rust | 1809 | 29.3% | 0.0% | 3.8% | 66.9% |
| javascript | 126 | 2.4% | 0.0% | 11.9% | 85.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 242 source files by call graph, 0 headers by include count, 239 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/tailwindcss/src/utils/segment.ts` | 28 | 48 | 26 |
| `integrations/utils.ts` | 27 (+13 possible) | 3 | 3 |
| `crates/oxide/src/cursor.rs` | 26 (+3 possible) | 49 | 23 |
| `packages/tailwindcss/src/ast.ts` | 25 (+6 possible) | 87 | 80 |
| `packages/tailwindcss/src/theme.ts` | 22 (+49 possible) | 20 | 31 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vitest | 107 | 107 | 0 |
| @tailwindcss/node | 28 | 31 | 0 |
| dedent | 24 | 24 | 0 |
| pretty_assertions | 18 | 18 | 0 |
| @tailwindcss/oxide | 8 | 8 | 0 |
| bstr | 8 | 8 | 0 |
| tsup | 8 | 8 | 0 |
| @playwright/test | 4 | 4 | 0 |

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
