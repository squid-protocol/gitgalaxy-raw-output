# ARCHITECTURAL_BRIEF: solady
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Vectorized/solady` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 394 analyzed artifact(s), 80490 LOC.
- **Load-bearing artifact:** `test/utils/SoladyTest.sol` -- 87 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/Milady.sol` -- pulls in 71 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `test/FixedPointMathLib.t.sol` at magnitude 1176.62 (structural weight, not risk).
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
| Total Artifacts | 418 |
| Analyzed Artifacts (Scanned) | 394 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24 |
| Total LOC | 80490 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.3% |
| Dominant Lang | SOLIDITY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5714 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2726 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7904 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 32 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| SOLIDITY | 274 | 76920 | 69.5% |
| MARKDOWN | 83 | 0 | 21.1% |
| JAVASCRIPT | 12 | 952 | 3.0% |
| PYTHON | 11 | 1672 | 2.8% |
| YAML | 6 | 361 | 1.5% |
| PLAINTEXT | 2 | 0 | 0.5% |
| JSON | 2 | 18 | 0.5% |
| CSS | 1 | 131 | 0.3% |
| HTML | 1 | 422 | 0.3% |
| TYPESCRIPT | 1 | 12 | 0.3% |
| XML | 1 | 2 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 394 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Encapsulated Accessors Files 21%, Large Core Modules (3) 21%, Parameter Forwarders Files 11%, Large Core Modules (2) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 308 | 78.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 85 | 21.6% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24*

**Composition by Extension & Reason:**
- `.pdf`: 5x Excluded (Explicitly Denied Extension: '.pdf')
- `.sol`: 1x Excluded (Saturation: Line 35 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 1021 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1323 LOC)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.css`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.eot`: 1x Excluded (Explicitly Denied Extension: '.eot')
- `.svg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttf`: 1x Excluded (Explicitly Denied Extension: '.ttf')
- `.woff`: 1x Excluded (Explicitly Denied Extension: '.woff')
- `.woff2`: 1x Excluded (Explicitly Denied Extension: '.woff2')
- `.js`: 1x Excluded (Machine-Generated Source Code Signature: 50 LOC)
- `.jsonl`: 1x Excluded (Embedded Array/Matrix Payload: 5466 commas in 778 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.1 | 16.7 | 12.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.7 | 48.7 | 52.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.5 | 17.8 | 9.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 2.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.9 | 97.1 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 15.3 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5656 | 186 | 33 | `test/SafeCastLib.t.sol` |
| cleanup | 84 | 14 | 0 | `ext/wake/test_erc1155.py` |
| guards | 6175 | 276 | 40 | `src/auth/OwnableRoles.sol` |
| danger | 5337 | 240 | 35 | `src/utils/LibClone.sol` |
| concurrency | 57 | 19 | 0 | `docs/index.html` |
| connectivity | 5058 | 270 | 29 | `test/utils/forge-std/Vm.sol` |
| io | 27 | 2 | 0 | `docs/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 248 | 65 | 2 | `src/utils/SignatureCheckerLib.sol` |
| time | 37 | 10 | 0 | `test/ERC20.t.sol` |
| serialization | 685 | 74 | 5 | `test/LibRLP.t.sol` |
| regex | 138 | 25 | 0 | `prep/gen-docs.js` |
| events | 424 | 80 | 4 | `test/utils/TestPlus.sol` |
| tests | 8068 | 100 | 71 | `test/FixedPointMathLib.t.sol` |
| docs | 10161 | 227 | 85 | `test/utils/forge-std/Vm.sol` |
| debt | 119 | 38 | 0 | `src/tokens/ext/zksync/ERC1155.sol` |
| mutation | 11838 | 260 | 86 | `test/LibSort.t.sol` |
| dead_code | 1693 | 135 | 16 | `test/FixedPointMathLib.t.sol` |
| credential | 23 | 8 | 0 | `test/Base58.t.sol` |
| threat | 7 | 4 | 0 | `ext/wake/test_erc1155.py` |
| ml_ai | 1153 | 146 | 11 | `test/P256.t.sol` |
| ui | 12 | 2 | 0 | `docs/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docs/index.html` (Hits: 15)
- `prep/common.js` (Hits: 12)
- `.github/ISSUE_TEMPLATE/bug-or-vulnerability-report.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **SoladyTest.sol** (`test/utils/SoladyTest.sol`) — 87 inbound connections
2. **LibString.sol** (`src/utils/LibString.sol`) — 22 inbound connections
3. **Brutalizer.sol** (`test/utils/Brutalizer.sol`) — 21 inbound connections
4. **LibClone.sol** (`src/utils/LibClone.sol`) — 19 inbound connections
5. **ERC20.sol** (`ext/wake/weird/ERC20.sol`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Milady.sol** (`src/Milady.sol`) — 71 outbound dependencies
2. **sidebar.md** (`docs/sidebar.md`) — 62 outbound dependencies
3. **test_erc20.py** (`ext/wake/test_erc20.py`) — 18 outbound dependencies
4. **index.html** (`docs/index.html`) — 16 outbound dependencies
5. **SafeTransferLib.t.sol** (`test/SafeTransferLib.t.sol`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `testSafeCastUintToUint` **(Many-Argument Workhorses)** (@ `test/SafeCastLib.t.sol`) -> Impact: **180.6** | LOC: 286
- `testSafeCastInt256ToInt` **(Type Conversions)** (@ `test/SafeCastLib.t.sol`) -> Impact: **180.6** | LOC: 286
- `testSafeCastUint256ToInt` **(Type Conversions)** (@ `test/SafeCastLib.t.sol`) -> Impact: **180.6** | LOC: 286
- `_query` **(Many-Argument Workhorses)** (@ `src/utils/JSONParserLib.sol`) -> Impact: **119.9** | LOC: 320
  * *Intent:* /*´:°•.°+.*•´.*:˚.°*.˚•´.°:°•.°•.*•´.*:˚.°*.˚•´.°:°•.°+.*•´.*:*/ /* PRIVATE HELPERS */ /*.•°:°.´+˚.*°.˚:*.´•*.+°.•°:´*.´•*.•°.•°:°.´:•˚°.*°.˚:*.´+°.•*...
- `_query` **(Many-Argument Workhorses)** (@ `src/utils/g/JSONParserLib.sol`) -> Impact: **119.9** | LOC: 320
  * *Intent:* /*´:°•.°+.*•´.*:˚.°*.˚•´.°:°•.°•.*•´.*:˚.°*.˚•´.°:°•.°+.*•´.*:*/ /* PRIVATE HELPERS */ /*.•°:°.´+˚.*°.˚:*.´•*.+°.•°:´*.´•*.•°.•°:°.´:•˚°.*°.˚:*.´+°.•*...
- `_update` **(Many-Argument Workhorses)** (@ `src/utils/RedBlackTreeLib.sol`) -> Impact: **116.7** | LOC: 325
  * *Intent:* /// @dev Inserts or delete the value `x` from the tree.
- `_update` **(Many-Argument Workhorses)** (@ `src/utils/g/RedBlackTreeLib.sol`) -> Impact: **116.7** | LOC: 325
  * *Intent:* /// @dev Inserts or delete the value `x` from the tree.
- `testDynamicBufferPushSingles` **(Type Conversions)** (@ `test/DynamicBufferLib.t.sol`) -> Impact: **69.7** | LOC: 114
- `_set` **(Many-Argument Workhorses)** (@ `src/utils/MinHeapLib.sol`) -> Impact: **57.5** | LOC: 122
  * *Intent:* /// @dev Helper function for heap operations. /// Designed for code conciseness, bytecode compactness, and decent performance.
- `_set` **(Many-Argument Workhorses)** (@ `src/utils/g/MinHeapLib.sol`) -> Impact: **57.5** | LOC: 122
  * *Intent:* /// @dev Helper function for heap operations. /// Designed for code conciseness, bytecode compactness, and decent performance.

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test` | 76 | 18964.72 | 17.04% | 0.0% |
| `src/utils` | 50 | 7592.68 | 14.67% | 4.73% |
| `src/utils/g` | 15 | 3134.7 | 16.25% | 46.11% |
| `test/clz` | 4 | 1954.04 | 16.24% | 0.0% |
| `ext/wake` | 18 | 1926.6 | 24.81% | 76.7% |
| `test/ext/zksync` | 5 | 1760.4 | 12.7% | 0.0% |
| `test/utils/forge-std` | 3 | 1641.62 | 3.56% | 0.0% |
| `test/utils/mocks` | 33 | 1108.24 | 8.13% | 0.0% |
| `src/tokens` | 8 | 1092.96 | 12.9% | 3.01% |
| `src/utils/clz` | 4 | 763.82 | 24.24% | 13.95% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ext/wake/ERC20Mock.sol` -> **100.0%** Exposure
- `ext/wake/ERC721Mock.sol` -> **100.0%** Exposure
- `ext/wake/weird/Pausable.sol` -> **99.9925%** Exposure
- `ext/wake/ERC1155Mock.sol` -> **99.9818%** Exposure
- `ext/wake/weird/Uint96.sol` -> **99.9744%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/utils/EIP712.sol` -> **100.0%** Exposure
- `src/utils/EnumerableMapLib.sol` -> **100.0%** Exposure
- `src/utils/LibBitmap.sol` -> **100.0%** Exposure
- `src/utils/LibMap.sol` -> **100.0%** Exposure
- `src/utils/g/EnumerableMapLib.sol` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/FixedPointMathLib.t.sol` -> **72** Orphaned Functions | **0** Duplicates
- `test/clz/FixedPointMathLib.t.sol` -> **70** Orphaned Functions | **0** Duplicates
- `test/LibString.t.sol` -> **61** Orphaned Functions | **0** Duplicates
- `test/ERC721.t.sol` -> **51** Orphaned Functions | **0** Duplicates
- `test/ext/zksync/ERC721.t.sol` -> **50** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/JSONParserLib.t.sol` -> **15.299%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `182` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `test/FixedPointMathLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.226)
- **Top Global Matches:** file_cluster_12: 7.226, file_cluster_7: 9.641, file_cluster_5: 10.15
- **Magnitude:** 1176.62 | **LOC:** 2496 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.2%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_lerpIntOriginal2` **(Stateful Encapsulated Methods)** (Impact: 33.5)
  * `_lerpUintOriginal` **(Stateful Encapsulated Methods)** (Impact: 33.4)
  * `_log2Original` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `_sampleEdgeCases` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `_sampleEdgeCases` **(Stateful Encapsulated Methods)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 891`, Calls & Signatures With Arguments `args: 207`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 104`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 183`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 22`, Test Assertions `test: 649`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` FixedPointMathLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/clz/FixedPointMathLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.183)
- **Top Global Matches:** file_cluster_12: 7.183, file_cluster_7: 9.561, file_cluster_5: 10.095
- **Magnitude:** 1154.52 | **LOC:** 2434 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (14.0%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_lerpIntOriginal2` **(Stateful Encapsulated Methods)** (Impact: 33.5)
  * `_lerpUintOriginal` **(Stateful Encapsulated Methods)** (Impact: 33.4)
  * `_log2Original` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `_sampleEdgeCases` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `_sampleEdgeCases` **(Stateful Encapsulated Methods)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 869`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 201`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* Public / Exported Surface `api: 177`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 22`, Test Assertions `test: 614`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` FixedPointMathLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/utils/forge-std/Vm.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.752)
- **Top Global Matches:** file_cluster_15: 5.752, file_cluster_11: 6.57, file_cluster_2: 7.541
- **Magnitude:** 1116.58 | **LOC:** 1947 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 17.107; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertApproxEqAbsDecimal` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* /// Compares two `uint256` values. Expects difference to be less than or equal to `maxDelta`. /// Fo...
  * `assertApproxEqAbsDecimal` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* /// Compares two `int256` values. Expects difference to be less than or equal to `maxDelta`. /// For...
  * `assertApproxEqRelDecimal` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* /// Compares two `uint256` values. Expects relative difference in percents to be less than or equal ...
  * `assertApproxEqRelDecimal` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* /// Compares two `int256` values. Expects relative difference in percents to be less than or equal t...
  * `expectCallMinGas` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* /// Expect given number of calls to an address with the specified `msg.value` and calldata, and a *m...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 994`, Calls & Signatures With Arguments `args: 375`, Function Declarations `func_start: 375`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 417`
* *Defense:* Documentation Blocks `doc: 567`, Test Assertions `test: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.107
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058222
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/LibSort.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.854)
- **Top Global Matches:** file_cluster_12: 7.854, file_cluster_7: 8.322, file_cluster_5: 9.658
- **Magnitude:** 1101.9 | **LOC:** 1525 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.5%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sortOriginal` **(Type Conversions)** (Impact: 17.4)
  * `testSearchSortedElementNotInArray` **(Compute Cores)** (Impact: 14.4)
  * `testSortedDifferenceUnionIntersection` **(Compute Cores)** (Impact: 11.1)
  * `testHasDuplicate` **(Compute Cores)** (Impact: 9.8)
  * `testIsSortedIntsDifferential` **(Type Conversions)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 164 instances
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 516`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 240`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 77`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 19`, Test Assertions `test: 232`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SoladyTest.sol, LibSort.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/SafeCastLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.86)
- **Top Global Matches:** file_cluster_15: 7.86, file_cluster_12: 9.159, file_cluster_11: 9.376
- **Magnitude:** 1003.78 | **LOC:** 1408 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSafeCastUintToUint` **(Many-Argument Workhorses)** (Impact: 180.6)
  * `testSafeCastInt256ToInt` **(Type Conversions)** (Impact: 180.6)
  * `testSafeCastUint256ToInt` **(Type Conversions)** (Impact: 180.6)
  * `testSafeCastToInt256` **(Type Conversions)** (Impact: 4.6)
  * `testSafeCastToUint256` **(Type Conversions)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 293`, Structural Keywords (return/def/void/export) `structural_boundaries: 876`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 107`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 106`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 296`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SafeCastLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/LibString.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.149)
- **Top Global Matches:** file_cluster_12: 8.149, file_cluster_7: 10.431, file_cluster_5: 10.79
- **Magnitude:** 960.62 | **LOC:** 1905 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (23.8%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encodeURIComponentOriginal` **(Compute Cores)** (Impact: 52.5)
    * *Intent:* // Original implementation of `_encodeURIComponentOriginal` // credit to John Shankman aka White Lig...
  * `_decodeURIComponentOriginal` **(Compute Cores)** (Impact: 40.0)
    * *Intent:* // Original implementation of `_decodeURIComponentOriginal` // credit to John Shankman aka White Lig...
  * `_runeCountOriginal` **(Stateful Encapsulated Methods)** (Impact: 18.2)
  * `_testSetAndGetStringStorage` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `testStringIndexOf` **(Type Conversions)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 611`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 171`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 28`, Test Assertions `test: 470`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` LibString.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/MinHeapLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_12: 6.943, file_cluster_7: 8.78, file_cluster_5: 9.778
- **Magnitude:** 732.7 | **LOC:** 696 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.3%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 94.831% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testMemHeapPushPopLength` **(Compute Cores)** (Impact: 25.7)
  * `testHeapSmallest` **(Compute Cores)** (Impact: 19.7)
  * `testMemHeapSmallest` **(Compute Cores)** (Impact: 19.7)
  * `testMemHeapPushPop` **(Compute Cores)** (Impact: 16.0)
  * `testMemHeapEnqueue` **(Compute Cores)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 137 instances
* *State Mutation (weighted view):* 420
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 146`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` LibPRNG.sol, LibSort.sol, MinHeapLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/LibClone.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.843)
- **Top Global Matches:** file_cluster_16: 7.843, file_cluster_15: 7.923, file_cluster_12: 9.098
- **Magnitude:** 717.72 | **LOC:** 1738 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%), Connectivity (formerly Api Exposure) (8.8%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSlicingRevertsOnZeroCodeAddress` **(Compute Cores)** (Impact: 37.0)
  * `testERC1967Bootstrap` **(Type Conversions)** (Impact: 19.9)
  * `testInitCode` **(Compute Cores)** (Impact: 17.6)
  * `testDeployERC1967BeaconProxyWithImmutableArgs` **(Compute Cores)** (Impact: 15.8)
  * `testDeployERC1967IBeaconProxyWithImmutableArgs` **(Compute Cores)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 652`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 104`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Test Assertions `test: 274`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` LibClone.sol, LibString.sol, UpgradeableBeacon.t.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ext/wake/test_erc1155_fuzz.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 12.052)
- **Top Global Matches:** file_cluster_3: 12.052, file_cluster_8: 15.741, file_cluster_6: 27.818
- **Magnitude:** 699.62 | **LOC:** 537 | **CtrlFlow:** 35.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.587; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.2%), Debt Markers (formerly Tech Debt) (74.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flow_safe_batch_transfer_unchecked` **(Defensive Guards)** (Impact: 44.5)
  * `flow_safe_batch_transfer` **(Defensive Guards)** (Impact: 41.0)
  * `flow_safe_transfer_unchecked` **(Defensive Guards)** (Impact: 33.5)
  * `flow_burn_batch_unchecked` **(Defensive Guards)** (Impact: 32.3)
  * `flow_safe_transfer` **(Defensive Guards)** (Impact: 30.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 376
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 142`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` collections, logging, pytypes.tests.ERC1155Mock, random, typing, wake.testing, wake.testing.fuzzing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/SafeTransferLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.905)
- **Top Global Matches:** file_cluster_15: 6.905, file_cluster_16: 7.738, file_cluster_12: 7.976
- **Magnitude:** 632.86 | **LOC:** 1284 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.9%), Complexity Load (formerly Cognitive Load) (12.5%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifySafeTransferFrom` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `verifySafeTransfer` **(Type Conversions)** (Impact: 12.8)
  * `testForceTransferETHToGriever` **(Type Conversions)** (Impact: 11.4)
  * `testTransferAllFromWithStandardERC20` **(Type Conversions)** (Impact: 11.3)
  * `verifySafeTransferFrom` **(Many-Argument Workhorses)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 594`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 99`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 118`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Test Assertions `test: 199`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` ERC20.sol, SafeTransferLib.sol, SoladyTest.sol, MockERC20.sol, MockERC20LikeUSDT.sol, MockETHRecipient.sol, MissingReturnToken.sol, ReturnsFalseToken.sol...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ERC1155.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_16: 7.118, file_cluster_15: 7.132, file_cluster_12: 7.893
- **Magnitude:** 601.54 | **LOC:** 1216 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.3%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSafeBatchTransferFromToEOA` **(Compute Cores)** (Impact: 12.2)
  * `testBatchBurn` **(Compute Cores)** (Impact: 12.0)
  * `testSafeTransferFromToEOA` **(Compute Cores)** (Impact: 11.4)
  * `testAuthorizedEquivalence` **(Compute Cores)** (Impact: 8.5)
  * `testBurn` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 533`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 113`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SoladyTest.sol, MockERC1155.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ext/zksync/ERC1155.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_16: 7.118, file_cluster_15: 7.132, file_cluster_12: 7.893
- **Magnitude:** 601.54 | **LOC:** 1216 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.3%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSafeBatchTransferFromToEOA` **(Compute Cores)** (Impact: 12.2)
  * `testBatchBurn` **(Compute Cores)** (Impact: 12.0)
  * `testSafeTransferFromToEOA` **(Compute Cores)** (Impact: 11.4)
  * `testAuthorizedEquivalence` **(Compute Cores)** (Impact: 8.5)
  * `testBurn` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 533`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 113`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SoladyTest.sol, MockERC1155.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/LibClone.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.474)
- **Top Global Matches:** file_cluster_12: 7.474, file_cluster_7: 8.131, file_cluster_5: 9.264
- **Magnitude:** 600.22 | **LOC:** 2860 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); blast radius 8.189; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (18.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createDeterministicERC1967I` **(Many-Argument Workhorses)** (Impact: 15.7)
    * *Intent:* /// @dev Creates a deterministic ERC1967I proxy with `implementation`, `args` and `salt`. /// Deposi...
  * `createDeterministicERC1967` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /// @dev Creates a deterministic minimal ERC1967 proxy with `implementation`, `args` and `salt`. ///...
  * `createDeterministicERC1967BeaconProxy` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /// @dev Creates a deterministic minimal ERC1967 beacon proxy with `args` and `salt`. /// Deposits `...
  * `createDeterministicERC1967IBeaconProxy` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /// @dev Creates a deterministic ERC1967I beacon proxy with `args` and `salt`. /// Deposits `value` ...
  * `createDeterministicClone` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* /// @dev Deploys a deterministic clone of `implementation` /// with immutable arguments encoded in `...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 500`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 125`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 387`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.189
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.048346
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `test/LibPRNG.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_12: 7.037, file_cluster_7: 8.901, file_cluster_5: 9.722
- **Magnitude:** 567.14 | **LOC:** 686 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.6%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLazyShufflerProducesShuffledRange` **(Compute Cores)** (Impact: 14.5)
  * `_testPRNGPartialShuffleDistribution` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `testLazyShufflerProducesShuffledRangeWithGrow` **(Compute Cores)** (Impact: 9.9)
  * `_testPRNGPartialShuffle` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `testLazyShufflerRevertsOnGrowWithInvalidLength` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 329
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 119`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 97`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` FixedPointMathLib.sol, LibPRNG.sol, LibSort.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/DateTimeLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.014)
- **Top Global Matches:** file_cluster_12: 7.014, file_cluster_15: 8.317, file_cluster_11: 9.525
- **Magnitude:** 531.24 | **LOC:** 869 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Complexity Load (formerly Cognitive Load) (23.0%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDaysToDate` **(I/O & Config Routines)** (Impact: 36.9)
  * `testDaysInMonth` **(Compute Cores)** (Impact: 25.0)
  * `testAddSubDiffSeconds` **(Compute Cores)** (Impact: 18.6)
  * `testAddSubDiffMinutes` **(Compute Cores)** (Impact: 16.9)
  * `testAddSubDiffMonths` **(Compute Cores)** (Impact: 16.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 84`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 266`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` DateTimeLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ext/zksync/SafeTransferLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.362)
- **Top Global Matches:** file_cluster_15: 7.362, file_cluster_12: 7.524, file_cluster_11: 8.187
- **Magnitude:** 522.74 | **LOC:** 939 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.2%), Complexity Load (formerly Cognitive Load) (14.2%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifySafeTransferFrom` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `verifySafeTransfer` **(Type Conversions)** (Impact: 12.8)
  * `testTransferAllFromWithStandardERC20` **(Type Conversions)** (Impact: 11.3)
  * `verifySafeTransferFrom` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `verifySafeTransfer` **(Type Conversions)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 461`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Test Assertions `test: 148`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` ERC20.sol, SafeTransferLib.sol, SoladyTest.sol, MockERC20.sol, MockERC20LikeUSDT.sol, MockETHRecipient.sol, MissingReturnToken.sol, ReturnsFalseToken.sol...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/utils/forge-std/Test.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.757)
- **Top Global Matches:** file_cluster_16: 6.757, file_cluster_12: 7.209, file_cluster_15: 8.979
- **Magnitude:** 509.92 | **LOC:** 782 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 19.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Complexity Load (formerly Cognitive Load) (10.7%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `__eq` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `__eq` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `__eq` **(Stateful Encapsulated Methods)** (Impact: 5.9)
  * `assertEqDecimal` **(Encapsulated Accessors)** (Impact: 4.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 387`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 80`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.619
  * `Betweenness (structural):` 0.001142 | `Closeness (structural):` 0.112599
  * `Imports (Out-Degree: 1):` Script.sol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/ERC721.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.735)
- **Top Global Matches:** file_cluster_12: 7.735, file_cluster_15: 8.087, file_cluster_16: 8.179
- **Magnitude:** 487.62 | **LOC:** 1017 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (15.1%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testEverything` **(Compute Cores)** (Impact: 37.1)
  * `testTransferFrom` **(Type Conversions)** (Impact: 16.4)
  * `_testHooks` **(Stateful Encapsulated Methods)** (Impact: 15.5)
  * `testSafetyOfCustomStorage` **(Defensive Guards)** (Impact: 15.0)
  * `testExtraData` **(Compute Cores)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 379`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`, Test Assertions `test: 186`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SoladyTest.sol, MockERC721.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ext/zksync/ERC721.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_12: 7.869, file_cluster_15: 7.978, file_cluster_16: 8.057
- **Magnitude:** 481.4 | **LOC:** 1004 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (15.4%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testEverything` **(Compute Cores)** (Impact: 37.1)
  * `testTransferFrom` **(Type Conversions)** (Impact: 16.4)
  * `_testHooks` **(Stateful Encapsulated Methods)** (Impact: 15.5)
  * `testSafetyOfCustomStorage` **(Defensive Guards)** (Impact: 15.0)
  * `testExtraData` **(Compute Cores)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* Public / Exported Surface `api: 64`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Test Assertions `test: 185`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` SoladyTest.sol, MockERC721.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/DynamicArrayLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.755)
- **Top Global Matches:** file_cluster_12: 7.755, file_cluster_7: 9.623, file_cluster_4: 10.283
- **Magnitude:** 478.68 | **LOC:** 672 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.6%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDynamicArrayPushPop` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `testUint256ArrayOperations` **(Compute Cores)** (Impact: 21.1)
  * `testDynamicArrayResize` **(Compute Cores)** (Impact: 15.4)
  * `testDynamicArrayExpandAndTruncate` **(Compute Cores)** (Impact: 14.7)
  * `testDynamicArrayCopyOrAllSlice` **(Many-Argument Workhorses)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 86`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 172`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` DynamicArrayLib.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/FixedPointMathLib.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.56)
- **Top Global Matches:** file_cluster_7: 8.56, file_cluster_12: 9.894, file_cluster_5: 10.157
- **Magnitude:** 452.12 | **LOC:** 1316 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); blast radius 6.197; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lambertW0Wad` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* /// @dev Returns `W_0(x)`, denominated in `WAD`. /// See: https://en.wikipedia.org/wiki/Lambert_W_fu...
  * `rpow` **(Stateful Encapsulated Methods)** (Impact: 15.8)
    * *Intent:* /// @dev Exponentiate `x` to `y` by squaring, denominated in base `b`. /// Reverts if the computatio...
  * `sci` **(Stateful Encapsulated Methods)** (Impact: 14.5)
    * *Intent:* /// @dev Returns the scientific notation format `mantissa * 10 ** exponent` of `x`. /// Useful for c...
  * `lerp` **(Type Conversions)** (Impact: 13.0)
    * *Intent:* /// @dev Returns `a + (b - a) * (t - begin) / (end - begin)`. /// with `t` clamped between `begin` a...
  * `lerp` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /// @dev Returns `a + (b - a) * (t - begin) / (end - begin)`, /// with `t` clamped between `begin` a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 217`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.197
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028186
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/utils/clz/FixedPointMathLib.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.65)
- **Top Global Matches:** file_cluster_7: 8.65, file_cluster_12: 10.113, file_cluster_5: 10.262
- **Magnitude:** 443.74 | **LOC:** 1260 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.307; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lambertW0Wad` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* /// @dev Returns `W_0(x)`, denominated in `WAD`. /// See: https://en.wikipedia.org/wiki/Lambert_W_fu...
  * `rpow` **(Stateful Encapsulated Methods)** (Impact: 15.8)
    * *Intent:* /// @dev Exponentiate `x` to `y` by squaring, denominated in base `b`. /// Reverts if the computatio...
  * `sci` **(Stateful Encapsulated Methods)** (Impact: 14.5)
    * *Intent:* /// @dev Returns the scientific notation format `mantissa * 10 ** exponent` of `x`. /// Useful for c...
  * `lerp` **(Type Conversions)** (Impact: 13.0)
    * *Intent:* /// @dev Returns `a + (b - a) * (t - begin) / (end - begin)`. /// with `t` clamped between `begin` a...
  * `lerp` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /// @dev Returns `a + (b - a) * (t - begin) / (end - begin)`, /// with `t` clamped between `begin` a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 217`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.307
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005089
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/EnumerableSetLib.t.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.322)
- **Top Global Matches:** file_cluster_12: 7.322, file_cluster_16: 9.777, file_cluster_7: 9.83
- **Magnitude:** 441.92 | **LOC:** 940 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.2%), Complexity Load (formerly Cognitive Load) (20.2%), Connectivity (formerly Api Exposure) (6.5%)
- **Documentation Coverage:** 97.144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testEnumerableUint8Set` **(Compute Cores)** (Impact: 23.0)
  * `testEnumerableAddressSetRevertsOnSentinel` **(Type Conversions)** (Impact: 15.5)
  * `testEnumerableBytes32SetRevertsOnSentinel` **(Type Conversions)** (Impact: 15.5)
  * `_testEnumerableAddressSetFuzz` **(Type Conversions)** (Impact: 12.6)
  * `_testEnumerableUint256SetFuzz` **(I/O & Config Routines)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`, Test Assertions `test: 240`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` EnumerableSetLib.sol, LibPRNG.sol, LibSort.sol, SoladyTest.sol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/JSONParserLib.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.718)
- **Top Global Matches:** file_cluster_12: 7.718, file_cluster_16: 9.831, file_cluster_7: 9.838
- **Magnitude:** 436.7 | **LOC:** 822 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 1.944; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (31.2%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_query` **(Many-Argument Workhorses)** (Impact: 119.9)
    * *Intent:* /*´:°•.°+.*•´.*:˚.°*.˚•´.°:°•.°•.*•´.*:˚.°*.˚•´.°:°•.°+.*•´.*:*/ /* PRIVATE HELPERS */ /*.•°:°.´+˚.*...
  * `parseValue` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `decodeString` **(Compute Cores)** (Impact: 26.7)
    * *Intent:* /// @dev Decodes a JSON encoded string. /// The string MUST be double-quoted, JSON encoded. /// Reve...
  * `parseObject` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `parseStringSub` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 9`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 101`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.944
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005089
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/utils/DynamicBufferLib.sol` (SOLIDITY | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.572)
- **Top Global Matches:** file_cluster_16: 7.572, file_cluster_12: 9.293, file_cluster_15: 9.783
- **Magnitude:** 424.94 | **LOC:** 1319 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 2.6; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `p` **(Many-Argument Workhorses)** (Impact: 18.9)
    * *Intent:* /// @dev Appends `data` to `buffer`.
  * `reserve` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* /// @dev Reserves at least `minimum` amount of contiguous memory.
  * `p` **(Stateful Encapsulated Methods)** (Impact: 3.6)
    * *Intent:* /// @dev Appends `data0` .. `data6` to `buffer`.
  * `p` **(Stateful Encapsulated Methods)** (Impact: 3.4)
    * *Intent:* /// @dev Appends `data0` .. `data5` to `buffer`.
  * `p` **(Stateful Encapsulated Methods)** (Impact: 3.4)
    * *Intent:* /// @dev Shorthand for `p(p(), data0, .., data6)`.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Documentation Blocks `doc: 173`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.6
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010178
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/utils/g/LibString.sol` (SOLIDITY) | Magnitude: 216.52 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 619), Structural Keywords (return/def/void/export) (structural_boundaries: 231), Documentation Blocks (doc: 175), Pointers & Addressing (pointers: 93)
- `test/ERC1967Factory.t.sol` (SOLIDITY) | Magnitude: 82.92 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Structural Keywords (return/def/void/export) (structural_boundaries: 109), Test Assertions (test: 48), Variable Declarations (core_var_decl: 33)
- `test/CREATE3.t.sol` (SOLIDITY) | Magnitude: 34.36 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Test Assertions (test: 20), Variable Declarations (core_var_decl: 11)
- `test/ext/zksync/ERC721.t.sol` (SOLIDITY) | Magnitude: 481.4 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 802), Structural Keywords (return/def/void/export) (structural_boundaries: 370), Test Assertions (test: 185), Explicit Casts & Conversions (explicit_casts: 102)
- `src/utils/SafeTransferLib.sol` (SOLIDITY) | Magnitude: 198.44 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 469), Documentation Blocks (doc: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/CallContextChecker.t.sol` (SOLIDITY) | Magnitude: 18.0 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 16), Calls & Signatures With Arguments (args: 7)
- `test/UUPSUpgradeable.t.sol` (SOLIDITY) | Magnitude: 21.38 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Explicit Casts & Conversions (explicit_casts: 24), Test Assertions (test: 16)
- `test/LibStorage.t.sol` (SOLIDITY) | Magnitude: 5.82 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Explicit Casts & Conversions (explicit_casts: 4), Test Assertions (test: 3)
- `test/Receiver.t.sol` (SOLIDITY) | Magnitude: 13.7 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Explicit Casts & Conversions (explicit_casts: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/ERC1155.t.sol` (SOLIDITY) | Magnitude: 601.54 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 904), Structural Keywords (return/def/void/export) (structural_boundaries: 533), Variable Declarations (core_var_decl: 152), State Mutation (state_mutation: 138)
- `test/ext/zksync/ERC1155.t.sol` (SOLIDITY) | Magnitude: 601.54 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 904), Structural Keywords (return/def/void/export) (structural_boundaries: 533), Variable Declarations (core_var_decl: 152), State Mutation (state_mutation: 138)
- `ext/wake/EIP712Mock.sol` (SOLIDITY) | Magnitude: 4.92 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `test/LibClone.t.sol` (SOLIDITY) | Magnitude: 717.72 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1559), Structural Keywords (return/def/void/export) (structural_boundaries: 652), Test Assertions (test: 274), Variable Declarations (core_var_decl: 205)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/Milady.sol` (SOLIDITY) | Magnitude: 16.52 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 75), Imports & Includes (import: 71), Immutability (const/readonly/final) (immutability_locks: 2), Private Scope (private/static/_name) (encapsulation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/ReentrancyGuard.t.sol` (SOLIDITY) | Magnitude: 19.12 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Test Assertions (test: 20), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `test/EIP712.t.sol` (SOLIDITY) | Magnitude: 108.42 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Test Assertions (test: 44), Calls & Signatures With Arguments (args: 35)
- `ext/wake/NoETHMock.sol` (SOLIDITY) | Magnitude: 4.38 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/utils/LibString.sol` (SOLIDITY) | Magnitude: 250.5 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 621), Structural Keywords (return/def/void/export) (structural_boundaries: 231), Documentation Blocks (doc: 175), Pointers & Addressing (pointers: 93)
- `test/utils/weird-tokens/ReturnsTooLittleToken.sol` (SOLIDITY) | Magnitude: 23.46 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 34), Space Indentation (indent_spaces: 30), Public / Exported Surface (api: 10), Calls & Signatures With Arguments (args: 6)
- `src/utils/CallContextChecker.sol` (SOLIDITY) | Magnitude: 19.78 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 11)
- `ext/wake/weird/Upgradable.sol` (SOLIDITY) | Magnitude: 18.72 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 9), Variable Declarations (core_var_decl: 9)
- `src/utils/DateTimeLib.sol` (SOLIDITY) | Magnitude: 159.84 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 324), Structural Keywords (return/def/void/export) (structural_boundaries: 179), Documentation Blocks (doc: 119), Variable Declarations (core_var_decl: 64)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `ext/wake/test_erc1155_fuzz.py` -> **atarpara** (100.0% isolated ownership) | Magnitude: 699.62
- `src/utils/DynamicBufferLib.sol` -> **atarpara** (100.0% isolated ownership) | Magnitude: 424.94
- `src/utils/EnumerableSetLib.sol` -> **atarpara** (100.0% isolated ownership) | Magnitude: 367.98
- `src/utils/EnumerableMapLib.sol` -> **atarpara** (100.0% isolated ownership) | Magnitude: 353.16
- `src/tokens/ext/zksync/ERC1155.sol` -> **atarpara** (100.0% isolated ownership) | Magnitude: 342.54

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `test/utils/TestPlus.sol` -> **Severity: 0.028** (Bridge: 0.0004 * Flux: 69.9687%)
- `test/utils/mocks/MockERC20.sol` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 68.8491%)
- `src/accounts/ERC1271.sol` -> **Severity: 0.004** (Bridge: 0.0001 * Flux: 60.8476%)
- `test/utils/mocks/MockERC1155.sol` -> **Severity: 0.004** (Bridge: 0.0001 * Flux: 75.4945%)
- `src/accounts/ERC4337.sol` -> **Severity: 0.002** (Bridge: 0.0002 * Flux: 11.0682%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/utils/Brutalizer.sol` -> **Severity: 9.61** (Embedded: 0.1201 * Error Risk: 80.0%)
- `test/utils/TestPlus.sol` -> **Severity: 6.546** (Embedded: 0.1126 * Error Risk: 58.1341%)
- `test/utils/forge-std/Test.sol` -> **Severity: 5.166** (Embedded: 0.1126 * Error Risk: 45.8773%)
- `src/utils/LibString.sol` -> **Severity: 3.316** (Embedded: 0.058 * Error Risk: 57.2%)
- `src/utils/LibClone.sol` -> **Severity: 2.549** (Embedded: 0.0483 * Error Risk: 52.7272%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/utils/forge-std/Test.sol` -> **Severity: 1961.9** (Blast Radius: 19.619 * Doc Risk: 100.0%)
- `ext/wake/weird/ERC20.sol` -> **Severity: 1642.8** (Blast Radius: 16.428 * Doc Risk: 100.0%)
- `prep/common.js` -> **Severity: 1372.9** (Blast Radius: 13.729 * Doc Risk: 100.0%)
- `test/utils/mocks/MockERC20.sol` -> **Severity: 595.4** (Blast Radius: 5.954 * Doc Risk: 100.0%)
- `ext/wake/utils.py` -> **Severity: 428.6** (Blast Radius: 4.286 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 675 literal sites + 41 sites through wrappers = 716

- `_revertNotFound` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `src/utils/EnumerableMapLib.sol`
- `_revertNotFound` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `src/utils/g/EnumerableMapLib.sol`
- `_revert` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/tokens/ERC4626.sol`
- `_revert` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/utils/RedBlackTreeLib.sol`
- `_revert` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/utils/g/RedBlackTreeLib.sol`
- `_revertEnumerableRolesUnauthorized` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/auth/EnumerableRoles.sol`
- `_revertTimedRolesUnauthorized` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/auth/TimedRoles.sol`
- `_revertUnauthorizedCallContext` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/utils/CallContextChecker.sol`
- `_revertERC5805FutureLookup` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/tokens/ERC20Votes.sol`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 16248 call pairs -- scoped 51.5%, unique 0.0%, ambiguous 10.2%, external 38.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| solidity | 15152 | 53.7% | 0.0% | 10.7% | 35.5% |
| python | 670 | 8.5% | 0.0% | 4.0% | 87.5% |
| javascript | 366 | 40.7% | 0.0% | 0.0% | 59.3% |
| html | 60 | 40.0% | 0.0% | 0.0% | 60.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 301 source files by call graph, 0 headers by include count, 93 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `prep/common.js` | 9 | 11 | 8 |
| `src/utils/LibSort.sol` | 8 | 87 | 26 |
| `ext/wake/test_erc721_fuzz.py` | 3 | 12 | 23 |
| `ext/wake/utils.py` | 3 | 19 | 11 |
| `src/auth/Ownable.sol` | 3 | 11 | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytypes | 9 | 27 | 0 |
| eth_account | 2 | 2 | 0 |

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
