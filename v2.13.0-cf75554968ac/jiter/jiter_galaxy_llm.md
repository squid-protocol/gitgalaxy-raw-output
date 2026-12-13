# ARCHITECTURAL_BRIEF: jiter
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
- **Scope:** 43 analyzed artifact(s), 5828 LOC.
- **Load-bearing artifact:** `jiter-0.13.0/crates/jiter/src/errors.rs` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jiter-0.13.0/crates/jiter/src/lib.rs` -- pulls in 35 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jiter-0.13.0/crates/jiter/src/value.rs` at magnitude 564.68 (structural weight, not risk).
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
| Total Artifacts | 52 |
| Analyzed Artifacts (Scanned) | 43 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 5828 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 82.7% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2087 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0794 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 25.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.976 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 17 | 5212 | 39.5% |
| JSON | 14 | 161 | 32.6% |
| MARKDOWN | 4 | 0 | 9.3% |
| PYTHON | 3 | 323 | 7.0% |
| PLAINTEXT | 3 | 0 | 7.0% |
| EMBEDDED_PYTHON | 1 | 73 | 2.3% |
| JAVASCRIPT | 1 | 59 | 2.3% |

## 4.1 SOURCE ENCODINGS
All 43 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 51%, Large Core Modules (3) 16%, Generic / Templated Code Files 12%, Callbacks & Closures Files 7%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 30 | 69.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 16.3% |
| Static: Minified & Vendor Opaque Mass | 6 | 14.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `.toml`: 4x Excluded (Unsupported Extension: '.toml')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 89.8 | 11.3 | 3.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 30.3 | 40.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.1 | 10.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 70.6 | 17.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.4 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 41.7 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.9 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 62 | 10 | 7 | `jiter-0.13.0/crates/jiter/tests/main.rs` |
| cleanup | 23 | 3 | 0 | `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` |
| guards | 242 | 16 | 21 | `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` |
| danger | 410 | 14 | 7 | `jiter-0.13.0/crates/jiter/tests/main.rs` |
| concurrency | 14 | 3 | 0 | `jiter-0.13.0/crates/jiter-python/tests/emscripten_runner.js` |
| connectivity | 240 | 16 | 15 | `jiter-0.13.0/crates/jiter/src/jiter.rs` |
| io | 24 | 5 | 1 | `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 16 | 5 | 1 | `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 446 | 7 | 1 | `jiter-0.13.0/crates/jiter/tests/main.rs` |
| docs | 362 | 14 | 18 | `jiter-0.13.0/crates/jiter/src/lib.rs` |
| debt | 16 | 8 | 1 | `jiter-0.13.0/crates/jiter-python/bench.py` |
| mutation | 1172 | 20 | 85 | `jiter-0.13.0/crates/jiter/tests/main.rs` |
| dead_code | 129 | 6 | 1 | `jiter-0.13.0/crates/jiter/tests/main.rs` |
| credential | 3 | 2 | 0 | `jiter-0.13.0/crates/jiter/benches/medium_response.json` |
| threat | 2 | 1 | 0 | `jiter-0.13.0/crates/jiter/benches/pass1.json` |
| ml_ai | 22 | 5 | 1 | `jiter-0.13.0/crates/jiter/src/number_decoder.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` (Hits: 14)
- `jiter-0.13.0/crates/jiter/benches/main.rs` (Hits: 3)
- `jiter-0.13.0/crates/jiter/benches/python.rs` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **errors.rs** (`jiter-0.13.0/crates/jiter/src/errors.rs`) — 9 inbound connections
2. **number_decoder.rs** (`jiter-0.13.0/crates/jiter/src/number_decoder.rs`) — 7 inbound connections
3. **parse.rs** (`jiter-0.13.0/crates/jiter/src/parse.rs`) — 7 inbound connections
4. **string_decoder.rs** (`jiter-0.13.0/crates/jiter/src/string_decoder.rs`) — 7 inbound connections
5. **lib.rs** (`jiter-0.13.0/crates/jiter/src/lib.rs`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`jiter-0.13.0/crates/jiter/src/lib.rs`) — 35 outbound dependencies
2. **simd_aarch64.rs** (`jiter-0.13.0/crates/jiter/src/simd_aarch64.rs`) — 35 outbound dependencies
3. **python.rs** (`jiter-0.13.0/crates/jiter/src/python.rs`) — 33 outbound dependencies
4. **jiter.rs** (`jiter-0.13.0/crates/jiter/src/jiter.rs`) — 21 outbound dependencies
5. **value.rs** (`jiter-0.13.0/crates/jiter/src/value.rs`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `take_value_recursive` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/value.rs`) -> Impact: **234.9** | LOC: 258
- `take_value_skip_recursive` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/value.rs`) -> Impact: **78.4** | LOC: 87
- `decode` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/number_decoder.rs`) -> Impact: **64.9** | LOC: 90
- `take_value` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/value.rs`) -> Impact: **55.2** | LOC: 86
- `decode_to_tape` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/string_decoder.rs`) -> Impact: **40.1** | LOC: 62
- `json_vec` **(Defensive Guards)** (@ `jiter-0.13.0/crates/jiter/tests/main.rs`) -> Impact: **39.3** | LOC: 58
- `parse` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/number_decoder.rs`) -> Impact: **35.5** | LOC: 110
- `decode` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/number_decoder.rs`) -> Impact: **31.1** | LOC: 40
- `take_value_skip` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/value.rs`) -> Impact: **28.8** | LOC: 38
  * *Intent:* /// like `take_value`, but nothing is returned, should be faster than `take_value`, useful when you don't care /// about the value, but just want to c...
- `py_take_value` **(Many-Argument Workhorses)** (@ `jiter-0.13.0/crates/jiter/src/python.rs`) -> Impact: **28.5** | LOC: 50

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jiter-0.13.0/crates/jiter/src` | 11 | 2061.76 | 12.95% | 21.33% |
| `jiter-0.13.0/crates/jiter/tests` | 2 | 338.56 | 2.64% | 0.0% |
| `jiter-0.13.0/crates/jiter-python/tests` | 3 | 262.38 | 30.24% | 0.0% |
| `jiter-0.13.0/crates/jiter/benches` | 18 | 237.0 | 4.06% | 0.0% |
| `jiter-0.13.0/crates/jiter-python` | 5 | 100.76 | 17.97% | 0.0% |
| `jiter-0.13.0/crates/jiter-python/src` | 1 | 19.24 | 6.67% | 98.11% |
| `jiter-0.13.0/crates/jiter` | 2 | 4.26 | 0.0% | 18.88% |
| `jiter-0.13.0` | 1 | 2.26 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jiter-0.13.0/crates/jiter-python/src/lib.rs` -> **98.1139%** Exposure
- `jiter-0.13.0/crates/jiter/src/lib.rs` -> **96.7148%** Exposure
- `jiter-0.13.0/crates/jiter/src/py_string_cache.rs` -> **57.6638%** Exposure
- `jiter-0.13.0/crates/jiter/src/errors.rs` -> **44.8577%** Exposure
- `jiter-0.13.0/crates/jiter/build.rs` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jiter-0.13.0/crates/jiter-python/bench.py` -> **100.0%** Exposure
- `jiter-0.13.0/crates/jiter/benches/generate_big.py` -> **99.9994%** Exposure
- `jiter-0.13.0/crates/jiter/src/number_decoder.rs` -> **99.41%** Exposure
- `jiter-0.13.0/crates/jiter/src/string_decoder.rs` -> **97.367%** Exposure
- `jiter-0.13.0/crates/jiter/src/parse.rs` -> **92.5744%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jiter-0.13.0/crates/jiter/tests/main.rs` -> **86** Orphaned Functions | **0** Duplicates
- `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` -> **33** Orphaned Functions | **0** Duplicates
- `jiter-0.13.0/crates/jiter-python/src/lib.rs` -> **4** Orphaned Functions | **0** Duplicates
- `jiter-0.13.0/crates/jiter/src/lib.rs` -> **3** Orphaned Functions | **0** Duplicates
- `jiter-0.13.0/crates/jiter/src/errors.rs` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `266` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jiter-0.13.0/crates/jiter/src/value.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.129)
- **Top Global Matches:** file_cluster_6: 8.129, file_cluster_4: 11.79, file_cluster_8: 16.091
- **Magnitude:** 564.68 | **LOC:** 717 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **20**; blast radius 45.714; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `take_value_recursive` **(Many-Argument Workhorses)** (Impact: 234.9)
  * `take_value_skip_recursive` **(Many-Argument Workhorses)** (Impact: 78.4)
  * `take_value` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `take_value_skip` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* /// like `take_value`, but nothing is returned, should be faster than `take_value`, useful when you ...
  * `into_pyobject` **(Compute Cores)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 24`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.714
  * `Betweenness (structural):` 0.002417 | `Closeness (structural):` 0.167411
  * `Imports (Out-Degree: 5):` crate::PartialMode, crate::errors::DEFAULT_RECURSION_LIMIT, crate::errors::JsonError, crate::errors::JsonResult, crate::errors::json_error, crate::number_decoder::NumberAny, crate::number_decoder::NumberInt, crate::number_decoder::NumberRange...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/number_decoder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.034)
- **Top Global Matches:** file_cluster_4: 7.034, file_cluster_15: 9.819, file_cluster_9: 9.924
- **Magnitude:** 356.0 | **LOC:** 543 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 71.865; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `decode` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `consume_exponential` **(Defensive Guards)** (Impact: 15.2)
  * `decode_int_chunk_fallback` **(Stateful Encapsulated Methods)** (Impact: 14.9)
    * *Intent:* /// Turns out this is faster than fancy bit manipulation, see /// https://github.com/Alexhuszagh/rus...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 71.865
  * `Betweenness (structural):` 0.003021 | `Closeness (structural):` 0.223214
  * `Imports (Out-Degree: 3):` crate::errors::JsonError, crate::errors::JsonResult, crate::errors::json_err, crate::errors::json_error, lexical_parse_float::FromLexicalWithOptions, lexical_parse_float::Options, lexical_parse_float::format, num_bigint::BigInt...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/tests/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.478)
- **Top Global Matches:** file_cluster_7: 9.478, file_cluster_14: 9.898, file_cluster_5: 10.318
- **Magnitude:** 323.02 | **LOC:** 1692 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (8.7%), Complexity Load (formerly Cognitive Load) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json_vec` **(Defensive Guards)** (Impact: 39.3)
  * `jiter_wrong_types` **(I/O & Config Routines)** (Impact: 6.2)
  * `display_number` **(Generic / Templated Code)** (Impact: 6.0)
  * `test_value_partial_object` **(Annotated & Test Methods)** (Impact: 4.3)
  * `test_into_static` **(Annotated & Test Methods)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 366`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 259`, Process Exit, Eval & Shell Execution `high_risk_execution: 24`, State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 86`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 370`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` jiter::Jiter, jiter::JiterErrorType, jiter::JiterResult, jiter::JsonErrorType, jiter::JsonObject, jiter::JsonType, jiter::JsonValue, jiter::LinePosition...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/src/string_decoder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.031)
- **Top Global Matches:** file_cluster_0: 7.031, file_cluster_16: 9.524, file_cluster_15: 9.59
- **Magnitude:** 243.42 | **LOC:** 465 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 82.27; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 69.5652% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_to_tape` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `parse_escape` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* /// Taken approximately from https://github.com/serde-rs/json/blob/v1.0.107/src/read.rs#L872-L945
  * `decode` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `decode_fallback` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `to_str` **(Many-Argument Workhorses)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 26`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 82.27
  * `Betweenness (structural):` 0.007024 | `Closeness (structural):` 0.232919
  * `Imports (Out-Degree: 2):` crate::errors::JsonErrorType, crate::errors::JsonResult, crate::errors::json_err, crate::errors::json_error, self::StringOutputType, std::borrow::Cow, std::ops::Range, std::str::from_utf8...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter-python/tests/test_jiter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.609)
- **Top Global Matches:** file_cluster_12: 7.609, file_cluster_15: 9.344, file_cluster_11: 9.617
- **Magnitude:** 222.6 | **LOC:** 408 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (45.2%), Complexity Load (formerly Cognitive Load) (41.5%), Guard Balance (formerly Safety Score) (33.3%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multithreaded_parsing` **(Annotated & Test Methods)** (Impact: 5.8)
    * *Intent:* """Basic sanity check that running a parse in multiple threads is fine."""
  * `test_partial_json_invalid_utf8_bytes` **(I/O & Config Routines)** (Impact: 3.6)
  * `test_partial_array` **(Defensive Guards)** (Impact: 2.8)
  * `test_partial_object_string` **(Defensive Guards)** (Impact: 2.8)
  * `test_partial_object_string_trailing_strings` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 69`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Documentation Blocks `doc: 1`, Test Assertions `test: 55`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` concurrent.futures, decimal, dirty_equals, jiter, json, math, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/src/python.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.03)
- **Top Global Matches:** file_cluster_0: 7.03, file_cluster_15: 9.712, file_cluster_5: 9.715
- **Magnitude:** 204.06 | **LOC:** 396 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **33**; blast radius 14.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Connectivity (formerly Api Exposure) (43.8%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `py_take_value` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `parse_object` **(Generic / Templated Code)** (Impact: 23.4)
  * `parse_number` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `parse_number` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `parse` **(Generic / Templated Code)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 18`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.738
  * `Betweenness (structural):` 0.008389 | `Closeness (structural):` 0.137363
  * `Imports (Out-Degree: 7):` ahash::AHashSet, crate::JsonErrorType, crate::LosslessFloat, crate::PartialMode, crate::errors::DEFAULT_RECURSION_LIMIT, crate::errors::JsonError, crate::errors::JsonResult, crate::errors::json_err...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/parse.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.644)
- **Top Global Matches:** file_cluster_0: 6.644, file_cluster_15: 8.689, file_cluster_16: 9.479
- **Magnitude:** 196.2 | **LOC:** 294 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 43.421; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.3%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 97.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consume_ident` **(Compute Cores)** (Impact: 14.9)
  * `object_key` **(Generic / Templated Code)** (Impact: 11.2)
    * *Intent:* /// private method to get an object key, then consume the colon which should follow
  * `array_step` **(Defensive Guards)** (Impact: 11.1)
  * `object_step` **(Generic / Templated Code)** (Impact: 10.1)
  * `object_first` **(Generic / Templated Code)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.421
  * `Betweenness (structural):` 0.000871 | `Closeness (structural):` 0.206044
  * `Imports (Out-Degree: 3):` crate::errors::JsonResult, crate::errors::LinePosition, crate::errors::json_err, crate::number_decoder::AbstractNumberDecoder, crate::string_decoder::AbstractStringDecoder, crate::string_decoder::Tape, std::fmt, std::ops::Range
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/jiter.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.464)
- **Top Global Matches:** file_cluster_0: 5.464, file_cluster_15: 8.638, file_cluster_10: 9.538
- **Magnitude:** 185.68 | **LOC:** 398 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **21**; blast radius 197.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Mutation Surface (formerly State Flux) (10.8%)
- **Documentation Coverage:** 7.4074% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `known_bool` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /// Knowing the next value is `true` or `false`, parse it.
  * `maybe_number_error` **(State Mutators)** (Impact: 7.1)
  * `wrong_type` **(State Mutators)** (Impact: 6.5)
  * `next_object_bytes` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* /// Assuming the next value is an object, peek at the first key.
  * `known_int` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /// Knowing the next value is an integer, parse it.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 73`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 197.742
  * `Betweenness (structural):` 0.025552 | `Closeness (structural):` 0.191327
  * `Imports (Out-Degree: 6):` crate::JsonError, crate::JsonErrorType, crate::PartialMode, crate::errors::DEFAULT_RECURSION_LIMIT, crate::errors::JiterError, crate::errors::JsonType, crate::errors::LinePosition, crate::errors::json_error...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/py_string_cache.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.665)
- **Top Global Matches:** file_cluster_0: 6.665, file_cluster_5: 9.631, file_cluster_13: 10.816
- **Magnitude:** 96.16 | **LOC:** 266 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 22.327; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (57.7%), Connectivity (formerly Api Exposure) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 59.2593% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_or_insert` **(Many-Argument Workhorses)** (Impact: 24.5)
    * *Intent:* /// Lookup the cache for an entry with the given string. If it exists, return it. /// If it is not s...
  * `extract` **(Defensive Guards)** (Impact: 9.4)
  * `cached_py_string_maybe_ascii` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /// # Safety /// /// Caller must match the ascii_only flag to the string passed in.
  * `pystring_fast_new_maybe_ascii` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /// Creatate a new Python `str` from a string slice, with a fast path for ASCII strings /// /// # Sa...
  * `from` **(State Mutators)** (Impact: 4.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 30`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.327
  * `Betweenness (structural):` 0.000906 | `Closeness (structural):` 0.153061
  * `Imports (Out-Degree: 1):` ahash::random_state::RandomState, crate::string_decoder::StringOutput, pyo3::exceptions::PyTypeError, pyo3::exceptions::PyValueError, pyo3::prelude::*, pyo3::types::PyBool, pyo3::types::PyString, std::sync::Mutex...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/errors.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_0: 6.014, file_cluster_15: 7.802, file_cluster_16: 8.07
- **Magnitude:** 86.66 | **LOC:** 314 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 206.213; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Debt Markers (formerly Tech Debt) (44.9%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /// Find the line and column of a byte index in a string.
  * `fmt` **(Compute Cores)** (Impact: 5.0)
  * `fmt` **(Generic / Templated Code)** (Impact: 4.0)
  * `fmt` **(Generic / Templated Code)** (Impact: 3.9)
  * `wrong_type` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 41`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 206.213
  * `Betweenness (structural):` 0.018331 | `Closeness (structural):` 0.255102
  * `Imports (Out-Degree: 1):` crate::Jiter, json_err, json_error
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter-python/bench.py` (EMBEDDED_PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.386)
- **Top Global Matches:** file_cluster_10: 6.386, file_cluster_15: 8.344, file_cluster_2: 8.772
- **Magnitude:** 71.46 | **LOC:** 107 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Guard Balance (formerly Safety Score) (69.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_bench` **(Defensive Guards)** (Impact: 8.7)
  * `main` **(I/O & Config Routines)** (Impact: 7.3)
  * `setup_orjson` **(Callbacks & Closures)** (Impact: 1.2)
  * `setup_jiter_cache` **(Callbacks & Closures)** (Impact: 1.2)
  * `setup_jiter` **(Callbacks & Closures)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 15`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` argparse, jiter, json, orjson, os, pathlib, timeit, ujson
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/src/simd_aarch64.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.188)
- **Top Global Matches:** file_cluster_15: 6.188, file_cluster_16: 7.093, file_cluster_13: 8.165
- **Magnitude:** 69.76 | **LOC:** 261 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **35**; blast radius 32.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_int_chunk` **(Stateful Encapsulated Methods)** (Impact: 17.1)
  * `decode_string_chunk` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `first_half_calc` **(Compute Cores)** (Impact: 5.2)
  * `full_calc` **(Compute Cores)** (Impact: 5.1)
  * `find_end` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 32.086
  * `Betweenness (structural):` 0.002033 | `Closeness (structural):` 0.172811
  * `Imports (Out-Degree: 3):` crate::JsonResult, crate::number_decoder::IntChunk, crate::number_decoder::decode_int_chunk_fallback, crate::string_decoder::StringChunk, std::arch::aarch64::uint16x4_t, std::arch::aarch64::uint16x8_t, std::arch::aarch64::uint32x2_t, std::arch::aarch64::uint32x4_t...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/benches/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.672)
- **Top Global Matches:** file_cluster_7: 7.672, file_cluster_14: 9.494, file_cluster_12: 9.879
- **Magnitude:** 69.2 | **LOC:** 404 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 95.385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jiter_iter_big` **(Defensive Guards)** (Impact: 11.7)
  * `jiter_iter_true_object` **(Defensive Guards)** (Impact: 6.2)
  * `jiter_iter_string_array` **(Callbacks & Closures)** (Impact: 4.5)
  * `jiter_iter_true_array` **(Callbacks & Closures)** (Impact: 4.4)
  * `jiter_iter_ints_array` **(Callbacks & Closures)** (Impact: 4.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` codspeed_criterion_compat::Criterion, codspeed_criterion_compat::criterion_group, codspeed_criterion_compat::criterion_main, jiter::Jiter, jiter::JsonValue, jiter::PartialMode, jiter::Peek, serde_json::Value...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/src/py_lossless_float.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.756)
- **Top Global Matches:** file_cluster_0: 5.756, file_cluster_10: 9.745, file_cluster_13: 9.848
- **Magnitude:** 39.32 | **LOC:** 93 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 12.783; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (55.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.7%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract` **(Generic / Templated Code)** (Impact: 6.3)
  * `as_decimal` **(Generic / Templated Code)** (Impact: 5.4)
  * `__float__` **(Callbacks & Closures)** (Impact: 4.8)
  * `__repr__` **(Generic / Templated Code)** (Impact: 3.7)
  * `new` **(Generic / Templated Code)** (Impact: 3.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.783
  * `Betweenness (structural):` 0.000794 | `Closeness (structural):` 0.137363
  * `Imports (Out-Degree: 1):` crate::Jiter, pyo3::exceptions::PyTypeError, pyo3::exceptions::PyValueError, pyo3::prelude::*, pyo3::py_format, pyo3::sync::PyOnceLock, pyo3::types::PyString, pyo3::types::PyType
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter-python/tests/emscripten_runner.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.632)
- **Top Global Matches:** file_cluster_10: 6.632, file_cluster_15: 7.898, file_cluster_2: 8.039
- **Magnitude:** 38.78 | **LOC:** 72 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.388; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (49.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_wheel` **(Compute Cores)** (Impact: 4.6)
  * `main` **(I/O & Config Routines)** (Impact: 3.8)
  * `stdout` **(Callbacks & Closures)** (Impact: 1.6)
  * `stderr` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 3`
* *Architecture:* Async & Concurrency `concurrency: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` promises, path, pyodide
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/generate_big.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.203)
- **Top Global Matches:** file_cluster_7: 6.203, file_cluster_12: 8.508, file_cluster_5: 9.677
- **Magnitude:** 33.32 | **LOC:** 20 | **CtrlFlow:** 43.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.388; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.6%), Complexity Load (formerly Cognitive Load) (60.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` json, pathlib, random
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/python.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.962)
- **Top Global Matches:** file_cluster_7: 6.962, file_cluster_12: 7.68, file_cluster_5: 9.224
- **Magnitude:** 31.4 | **LOC:** 141 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 89.026% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `python_parse_file` **(Callbacks & Closures)** (Impact: 5.7)
  * `python_parse_numeric` **(Callbacks & Closures)** (Impact: 2.2)
  * `python_parse_other` **(Callbacks & Closures)** (Impact: 2.0)
  * `python_parse_massive_ints_array` **(Parameter Forwarders)** (Impact: 1.6)
  * `python_parse_medium_response_not_cached` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` codspeed_criterion_compat::Criterion, codspeed_criterion_compat::criterion_group, codspeed_criterion_compat::criterion_main, jiter::PythonParse, jiter::StringCacheMode, jiter::cache_clear, pyo3::Python, std::fs::File...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter-python/jiter.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_5: 7.436, file_cluster_7: 9.134, file_cluster_12: 10.386
- **Magnitude:** 25.04 | **LOC:** 71 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 19.947; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (68.4%), Guard Balance (formerly Safety Score) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_json` **(Generic / Templated Code)** (Impact: 3.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Construct a LosslessFloat object from a JSON bytes slice"""
  * `as_decimal` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """Construct a Python Decimal from the JSON bytes slice"""
  * `__float__` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """Construct a Python float from the JSON bytes slice"""
  * `__bytes__` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """Return the JSON bytes slice as bytes"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.947
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.047619
  * `Imports (Out-Degree: 0):` decimal, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.427)
- **Top Global Matches:** file_cluster_13: 9.427, file_cluster_0: 9.902, file_cluster_15: 10.857
- **Magnitude:** 19.82 | **LOC:** 208 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **35**; blast radius 21.876; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.3%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from` **(State Mutators)** (Impact: 4.6)
  * `is_active` **(State Mutators)** (Impact: 1.6)
  * `allow_trailing_str` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 149`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.876
  * `Betweenness (structural):` 0.025321 | `Closeness (structural):` 0.178571
  * `Imports (Out-Degree: 10):` errors, jiter, number_decoder, parse, py_lossless_float, py_string_cache, python, simd_aarch64...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jiter-0.13.0/crates/jiter-python/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.054)
- **Top Global Matches:** file_cluster_0: 7.054, file_cluster_13: 8.886, file_cluster_10: 9.688
- **Magnitude:** 19.24 | **LOC:** 77 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.1%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (11.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_json` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `init_jiter_python` **(Generic / Templated Code)** (Impact: 4.5)
  * `get_jiter_version` **(Callbacks & Closures)** (Impact: 1.6)
  * `cache_clear` **(Annotated & Test Methods)** (Impact: 1.2)
  * `cache_usage` **(Annotated & Test Methods)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` jiter::FloatMode, jiter::LosslessFloat, jiter::PartialMode, jiter::PythonParse, jiter::StringCacheMode, jiter::map_json_error, pyo3::prelude::*, self::get_jiter_version...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/medium_response.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.032)
- **Top Global Matches:** file_cluster_2: 2.032, file_cluster_17: 4.894, file_cluster_13: 6.252
- **Magnitude:** 16.86 | **LOC:** 94 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/pass1.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.997)
- **Top Global Matches:** file_cluster_2: 1.997, file_cluster_17: 4.881, file_cluster_13: 6.237
- **Magnitude:** 16.1 | **LOC:** 58 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/tests/python.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.627)
- **Top Global Matches:** file_cluster_7: 8.627, file_cluster_14: 8.965, file_cluster_5: 9.747
- **Magnitude:** 15.54 | **LOC:** 89 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cache_into` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_to_py_object_numeric` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_to_py_object_other` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_pystring_ascii_new` **(Annotated & Test Methods)** (Impact: 1.4)
  * `test_python_parse_default` **(Annotated & Test Methods)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jiter::JsonValue, jiter::PythonParse, jiter::StringCacheMode, jiter::pystring_ascii_new, pyo3::prelude::*, pyo3::types::PyString
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/pass2.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jiter-0.13.0/crates/jiter/benches/sentence.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jiter-0.13.0/crates/jiter/src/string_decoder.rs` -> **Severity: 0.684** (Bridge: 0.007 * Flux: 97.367%)
- `jiter-0.13.0/crates/jiter/src/errors.rs` -> **Severity: 0.422** (Bridge: 0.0183 * Flux: 23.0172%)
- `jiter-0.13.0/crates/jiter/src/number_decoder.rs` -> **Severity: 0.3** (Bridge: 0.003 * Flux: 99.41%)
- `jiter-0.13.0/crates/jiter/src/jiter.rs` -> **Severity: 0.275** (Bridge: 0.0256 * Flux: 10.7815%)
- `jiter-0.13.0/crates/jiter/src/python.rs` -> **Severity: 0.239** (Bridge: 0.0084 * Flux: 28.4813%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jiter-0.13.0/crates/jiter/src/string_decoder.rs` -> **Severity: 13.146** (Embedded: 0.2329 * Error Risk: 56.4418%)
- `jiter-0.13.0/crates/jiter/src/number_decoder.rs` -> **Severity: 12.85** (Embedded: 0.2232 * Error Risk: 57.5702%)
- `jiter-0.13.0/crates/jiter/src/errors.rs` -> **Severity: 12.584** (Embedded: 0.2551 * Error Risk: 49.3278%)
- `jiter-0.13.0/crates/jiter/src/parse.rs` -> **Severity: 11.103** (Embedded: 0.206 * Error Risk: 53.885%)
- `jiter-0.13.0/crates/jiter/src/value.rs` -> **Severity: 9.416** (Embedded: 0.1674 * Error Risk: 56.2473%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jiter-0.13.0/crates/jiter/src/errors.rs` -> **Severity: 16497.04** (Blast Radius: 206.213 * Doc Risk: 80.0%)
- `jiter-0.13.0/crates/jiter/src/number_decoder.rs` -> **Severity: 6533.182** (Blast Radius: 71.865 * Doc Risk: 90.9091%)
- `jiter-0.13.0/crates/jiter/src/string_decoder.rs` -> **Severity: 5723.129** (Blast Radius: 82.27 * Doc Risk: 69.5652%)
- `jiter-0.13.0/crates/jiter/src/parse.rs` -> **Severity: 4243.417** (Blast Radius: 43.421 * Doc Risk: 97.7273%)
- `jiter-0.13.0/crates/jiter/src/simd_aarch64.rs` -> **Severity: 2941.218** (Blast Radius: 32.086 * Doc Risk: 91.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1942 call pairs -- scoped 37.1%, unique 0.0%, ambiguous 1.6%, external 61.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 1773 | 37.7% | 0.0% | 1.7% | 60.5% |
| python | 125 | 36.0% | 0.0% | 0.0% | 64.0% |
| embedded_python | 26 | 15.4% | 0.0% | 0.0% | 84.6% |
| javascript | 18 | 11.1% | 0.0% | 0.0% | 88.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 21 source files by call graph, 0 headers by include count, 22 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jiter-0.13.0/crates/jiter/src/errors.rs` | 6 | 22 | 35 |
| `jiter-0.13.0/crates/jiter/src/jiter.rs` | 6 | 65 | 70 |
| `jiter-0.13.0/crates/jiter/src/parse.rs` | 6 | 31 | 62 |
| `jiter-0.13.0/crates/jiter/src/value.rs` | 5 | 18 | 28 |
| `jiter-0.13.0/crates/jiter/src/string_decoder.rs` | 4 | 9 | 18 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pyo3 | 8 | 27 | 0 |
| num_bigint | 3 | 3 | 0 |
| ahash | 2 | 2 | 0 |
| codspeed_criterion_compat | 2 | 6 | 0 |
| smallvec | 2 | 2 | 0 |
| dirty_equals | 1 | 1 | 0 |
| json_err | 1 | 1 | 0 |
| json_error | 1 | 1 | 0 |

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
