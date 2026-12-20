# ARCHITECTURAL_BRIEF: serde
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/serde-rs/serde.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 232 analyzed artifact(s), 33469 LOC.
- **Load-bearing artifact:** `serde_derive/src/lib.rs` -- 155 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `serde_core/src/crate_root.rs` -- pulls in 99 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `serde_derive/src/internals/attr.rs` at magnitude 1058.84 (structural weight, not risk).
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
| Total Artifacts | 359 |
| Analyzed Artifacts (Scanned) | 232 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 127 |
| Total LOC | 33469 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 64.6% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5663 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5298 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 18.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1803 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 208 | 33303 | 89.7% |
| MARKDOWN | 12 | 0 | 5.2% |
| PLAINTEXT | 10 | 0 | 4.3% |
| YAML | 2 | 166 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 232 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, State Mutators Files 27%, Generic / Templated Code Files 12%, Declarative / Non-Code 8%, Large Core Modules 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 210 | 90.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 9.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 127*

**Composition by Extension & Reason:**
- `.stderr`: 118x Excluded (Unsupported Extension: '.stderr')
- `.toml`: 7x Unsupported Format (.toml)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 21.1 | 1.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.0 | 12.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 95.8 | 8.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 96.1 | 4.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 76.9 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.7 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 86.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 113 | 17 | 0 | `serde_core/src/de/impls.rs` |
| cleanup | 1 | 1 | 0 | `serde/src/private/de.rs` |
| guards | 400 | 43 | 3 | `serde_derive/src/internals/attr.rs` |
| danger | 166 | 33 | 2 | `test_suite/tests/test_de.rs` |
| concurrency | 28 | 6 | 0 | `serde_core/src/crate_root.rs` |
| connectivity | 728 | 85 | 7 | `test_suite/tests/test_gen.rs` |
| io | 9 | 6 | 0 | `serde/build.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 2 | 0 | `serde/build.rs` |
| time | 10 | 3 | 0 | `serde_core/src/de/impls.rs` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 1 | 1 | 0 | `.github/workflows/ci.yml` |
| tests | 1261 | 26 | 1 | `test_suite/tests/test_de.rs` |
| docs | 6703 | 52 | 18 | `serde_core/src/ser/mod.rs` |
| debt | 299 | 28 | 2 | `serde/src/private/de.rs` |
| mutation | 1983 | 69 | 22 | `serde_derive/src/ser.rs` |
| dead_code | 654 | 150 | 2 | `test_suite/tests/test_de.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `serde_derive/src/lib.rs` |
| ml_ai | 130 | 23 | 0 | `serde_core/src/de/value.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `serde/build.rs` (Hits: 2)
- `serde_core/build.rs` (Hits: 2)
- `serde_core/src/crate_root.rs` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`serde_derive/src/lib.rs`) — 155 inbound connections
2. **mod.rs** (`serde_core/src/de/mod.rs`) — 28 inbound connections
3. **lib.rs** (`serde_core/src/lib.rs`) — 22 inbound connections
4. **attr.rs** (`serde_derive/src/internals/attr.rs`) — 16 inbound connections
5. **ast.rs** (`serde_derive/src/internals/ast.rs`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **crate_root.rs** (`serde_core/src/crate_root.rs`) — 99 outbound dependencies
2. **test_de.rs** (`test_suite/tests/test_de.rs`) — 59 outbound dependencies
3. **lib.rs** (`serde/src/lib.rs`) — 45 outbound dependencies
4. **de.rs** (`serde_derive/src/de.rs`) — 42 outbound dependencies
5. **test_ser.rs** (`test_suite/tests/test_ser.rs`) — 40 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `from_ast` **(Many-Argument Workhorses)** (@ `serde_derive/src/internals/attr.rs`) -> Impact: **216.1** | LOC: 248
  * *Intent:* /// Extract out the `#[serde(...)]` attributes from a struct field.
- `from_ast` **(Many-Argument Workhorses)** (@ `serde_derive/src/internals/attr.rs`) -> Impact: **180.0** | LOC: 309
  * *Intent:* /// Extract out the `#[serde(...)]` attributes from an item.
- `deserialize` **(Many-Argument Workhorses)** (@ `serde_derive/src/de/enum_adjacently.rs`) -> Impact: **110.8** | LOC: 306
  * *Intent:* /// Generates `Deserialize::deserialize` body for an `enum Enum {...}` with `#[serde(tag, content)]` attributes
- `from_ast` **(Many-Argument Workhorses)** (@ `serde_derive/src/internals/attr.rs`) -> Impact: **105.4** | LOC: 168
- `deserialize_map` **(Many-Argument Workhorses)** (@ `serde_derive/src/de/struct_.rs`) -> Impact: **104.1** | LOC: 221
- `deserialize_identifier` **(Many-Argument Workhorses)** (@ `serde_derive/src/de/identifier.rs`) -> Impact: **88.2** | LOC: 293
- `with_bound` **(Many-Argument Workhorses)** (@ `serde_derive/src/bound.rs`) -> Impact: **83.0** | LOC: 228
  * *Intent:* // Puts the given bound on any generic type parameters that are used in fields // for which filter returns true. // // For example, the following stru...
- `serialize_adjacently_tagged_variant` **(Many-Argument Workhorses)** (@ `serde_derive/src/ser.rs`) -> Impact: **56.4** | LOC: 123
- `deserialize_map_in_place` **(Many-Argument Workhorses)** (@ `serde_derive/src/de/struct_.rs`) -> Impact: **53.9** | LOC: 158
- `deserialize` **(Many-Argument Workhorses)** (@ `serde_derive/src/de/struct_.rs`) -> Impact: **51.5** | LOC: 181
  * *Intent:* /// Generates `Deserialize::deserialize` body for a `struct Struct {...}`

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `serde_derive/src/internals` | 10 | 1690.94 | 9.57% | 22.11% |
| `serde_core/src/de` | 4 | 1539.4 | 3.78% | 63.73% |
| `test_suite/tests` | 21 | 1384.26 | 1.22% | 0.0% |
| `serde/src/private` | 3 | 1348.56 | 2.94% | 46.47% |
| `serde_derive/src` | 9 | 1174.38 | 8.6% | 11.11% |
| `serde_derive/src/de` | 9 | 872.7 | 5.51% | 22.53% |
| `serde_core/src/ser` | 4 | 451.0 | 4.23% | 69.01% |
| `serde_core/src` | 5 | 129.32 | 2.54% | 18.6% |
| `test_suite/tests/regression` | 8 | 106.44 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 80.9 | 7.02% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `serde_core/src/ser/impossible.rs` -> **100.0%** Exposure
- `serde_core/src/ser/mod.rs` -> **100.0%** Exposure
- `serde_core/src/de/mod.rs` -> **99.9997%** Exposure
- `serde_derive/src/lib.rs` -> **99.9993%** Exposure
- `serde_derive_internals/lib.rs` -> **99.9925%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `serde_derive/src/internals/ctxt.rs` -> **96.0834%** Exposure
- `serde_derive/src/this.rs` -> **91.6827%** Exposure
- `serde_derive/src/internals/case.rs` -> **84.4693%** Exposure
- `serde_derive/src/bound.rs` -> **64.7566%** Exposure
- `serde_core/src/format.rs` -> **50.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test_suite/tests/test_de.rs` -> **97** Orphaned Functions | **0** Duplicates
- `serde_core/src/de/mod.rs` -> **68** Orphaned Functions | **4** Duplicates
- `test_suite/tests/test_de_error.rs` -> **66** Orphaned Functions | **0** Duplicates
- `test_suite/tests/test_ser.rs` -> **63** Orphaned Functions | **0** Duplicates
- `serde/src/private/de.rs` -> **0** Orphaned Functions | **56** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1063` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `serde_derive/src/internals/attr.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.071)
- **Top Global Matches:** file_cluster_4: 8.071, file_cluster_0: 8.795, file_cluster_15: 9.181
- **Magnitude:** 1058.84 | **LOC:** 1819 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **21**; blast radius 36.992; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (83.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.1%), Mutation Surface (formerly State Flux) (49.7%)
- **Documentation Coverage:** 90.3448% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_ast` **(Many-Argument Workhorses)** (Impact: 216.1)
    * *Intent:* /// Extract out the `#[serde(...)]` attributes from a struct field.
  * `from_ast` **(Many-Argument Workhorses)** (Impact: 180.0)
    * *Intent:* /// Extract out the `#[serde(...)]` attributes from an item.
  * `from_ast` **(Many-Argument Workhorses)** (Impact: 105.4)
  * `get_ser_and_de` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `parse_lit_into_lifetimes` **(Compute Cores)** (Impact: 20.9)
    * *Intent:* // Parses a string literal like "'a + 'b + 'c" containing a nonempty list of // lifetimes separated ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 40`, Commented-Out Code `dead_code: 5`, Duplicated Logic `duplicate_logic: 25`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.992
  * `Betweenness (structural):` 0.001906 | `Closeness (structural):` 0.257225
  * `Imports (Out-Degree: 5):` crate::internals::Ctxt, crate::internals::case::RenameRule, crate::internals::name::MultiName, crate::internals::name::Name, crate::internals::symbol::*, crate::internals::ungroup, proc_macro2::Spacing, proc_macro2::Span...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `serde/src/private/de.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.721)
- **Top Global Matches:** file_cluster_0: 5.721, file_cluster_15: 10.846, file_cluster_13: 10.989
- **Magnitude:** 965.92 | **LOC:** 3502 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **33**; blast radius 2.012; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.6%), Guard Balance (formerly Safety Score) (49.2%)
- **Documentation Coverage:** 95.1673% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_enum` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `deserialize_enum` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `borrow_cow_str` **(Generic / Templated Code)** (Impact: 10.7)
  * `visit_map` **(Generic / Templated Code)** (Impact: 10.1)
  * `deserialize_unit_struct` **(Generic / Templated Code)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 622`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 258`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 56`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.012
  * `Betweenness (structural):` 0.000905 | `Closeness (structural):` 0.185169
  * `Imports (Out-Degree: 4):` crate::de, crate::de::Deserialize, crate::de::DeserializeSeed, crate::de::Deserializer, crate::de::EnumAccess, crate::de::Error, crate::de::Expected, crate::de::IgnoredAny...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `serde_core/src/de/impls.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.435)
- **Top Global Matches:** file_cluster_0: 6.435, file_cluster_15: 10.84, file_cluster_13: 11.132
- **Magnitude:** 829.7 | **LOC:** 3174 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 6.424; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (55.3%), Guard Balance (formerly Safety Score) (46.2%), Connectivity (formerly Api Exposure) (43.7%)
- **Documentation Coverage:** 99.4595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize` **(Generic / Templated Code)** (Impact: 28.2)
  * `deserialize` **(Generic / Templated Code)** (Impact: 28.0)
  * `deserialize` **(Generic / Templated Code)** (Impact: 17.7)
  * `deserialize` **(Generic / Templated Code)** (Impact: 17.7)
  * `visit_map` **(Generic / Templated Code)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 599`, Calls & Signatures With Arguments `args: 191`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 802`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.424
  * `Betweenness (structural):` 0.01469 | `Closeness (structural):` 0.22314
  * `Imports (Out-Degree: 6):` crate::de::Deserialize, crate::de::Deserializer, crate::de::EnumAccess, crate::de::Error, crate::de::MapAccess, crate::de::SeqAccess, crate::de::Unexpected, crate::de::VariantAccess...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `serde_derive/src/ser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_4: 6.686, file_cluster_15: 8.843, file_cluster_0: 9.662
- **Magnitude:** 488.78 | **LOC:** 1370 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 14.739; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (19.8%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize_adjacently_tagged_variant` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `serialize_struct_visitor` **(Many-Argument Workhorses)** (Impact: 43.6)
  * `serialize_struct_variant` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `serialize_tuple_struct_visitor` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `serialize_struct_variant_with_flatten` **(Many-Argument Workhorses)** (Impact: 20.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 10`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 15`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.739
  * `Betweenness (structural):` 0.041982 | `Closeness (structural):` 0.343156
  * `Imports (Out-Degree: 19):` crate::bound, crate::de::field_i, crate::deprecated::allow_deprecated, crate::dummy, crate::fragment::Fragment, crate::fragment::Match, crate::fragment::Stmts, crate::internals::Ctxt...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `serde_core/src/de/value.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_0: 6.707, file_cluster_13: 11.168, file_cluster_15: 11.282
- **Magnitude:** 369.92 | **LOC:** 1896 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 14.908; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.7%), Guard Balance (formerly Safety Score) (46.6%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next_element_seed` **(Generic / Templated Code)** (Impact: 9.3)
  * `size_hint` **(Compute Cores)** (Impact: 7.5)
  * `deserialize_tuple` **(Generic / Templated Code)** (Impact: 6.6)
  * `deserialize_seq` **(Generic / Templated Code)** (Impact: 5.9)
  * `fmt` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 33`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 524`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.908
  * `Betweenness (structural):` 0.00821 | `Closeness (structural):` 0.287428
  * `Imports (Out-Degree: 4):` crate::de, crate::de::DeserializeSeed, crate::de::Deserializer, crate::de::Expected, crate::de::IntoDeserializer, crate::de::MapAccess, crate::de::SeqAccess, crate::de::Unexpected...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `serde/src/private/ser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_0: 7.692, file_cluster_13: 11.875, file_cluster_15: 12.06
- **Magnitude:** 355.34 | **LOC:** 1383 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 1.791; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.1%), Guard Balance (formerly Safety Score) (49.8%), Debt Markers (formerly Tech Debt) (40.3%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `fmt` **(Compute Cores)** (Impact: 4.3)
  * `serialize_tagged_newtype` **(Generic / Templated Code)** (Impact: 3.6)
    * *Intent:* /// Not public API.
  * `serialize_tuple_variant` **(Generic / Templated Code)** (Impact: 3.3)
  * `serialize_struct_variant` **(Generic / Templated Code)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 69`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.791
  * `Betweenness (structural):` 0.000142 | `Closeness (structural):` 0.234753
  * `Imports (Out-Degree: 4):` crate::lib::*, crate::ser, crate::ser::Impossible, crate::ser::Serialize, crate::ser::SerializeMap, crate::ser::SerializeStruct, crate::ser::SerializeStructVariant, crate::ser::SerializeTuple...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `serde_derive/src/de.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.887)
- **Top Global Matches:** file_cluster_0: 6.887, file_cluster_15: 7.864, file_cluster_12: 8.432
- **Magnitude:** 323.2 | **LOC:** 977 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **42**; blast radius 19.656; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.6%), Connectivity (formerly Api Exposure) (36.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_seq` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `deserialize_seq_in_place` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `deserialize_body` **(Defensive Guards)** (Impact: 20.3)
  * `deserialize_in_place_body` **(Compute Cores)** (Impact: 16.1)
  * `deserialize_transparent` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* /// Generates `Deserialize::deserialize` body for a type with `#[serde(transparent)]` attribute
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 30`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.656
  * `Betweenness (structural):` 0.04893 | `Closeness (structural):` 0.353981
  * `Imports (Out-Degree: 23):` enum_, enum_adjacently, enum_externally, enum_internally, enum_untagged, identifier, struct_, tuple...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `test_suite/tests/test_annotations.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.165)
- **Top Global Matches:** file_cluster_0: 7.165, file_cluster_13: 7.429, file_cluster_2: 8.965
- **Magnitude:** 290.74 | **LOC:** 3577 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 1.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (2.6%), Connectivity (formerly Api Exposure) (1.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_string_as_variant` **(Generic / Templated Code)** (Impact: 8.1)
  * `flatten_any_after_flatten_struct` **(Annotated & Test Methods)** (Impact: 8.0)
  * `test_partially_untagged_enum_desugared` **(Annotated & Test Methods)** (Impact: 7.2)
  * `deserialize` **(Generic / Templated Code)** (Impact: 6.9)
  * `deserialize_with` **(Generic / Templated Code)** (Impact: 6.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 95`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` E::*, Exp::*, Test::*, desugared::Test, self::*, self::flatten::*, self::flatten::enum_::*, serde::de...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `serde_core/src/de/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_0: 6.815, file_cluster_5: 11.21, file_cluster_13: 11.514
- **Magnitude:** 283.22 | **LOC:** 2393 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **9**; blast radius 41.606; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (32.3%), Mutation Surface (formerly State Flux) (9.9%)
- **Documentation Coverage:** 17.1171% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fmt` **(Generic / Templated Code)** (Impact: 10.3)
  * `fmt` **(Compute Cores)** (Impact: 7.8)
  * `unknown_variant` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* /// Raised when a `Deserialize` enum type received a variant with an /// unrecognized name.
  * `unknown_field` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* /// Raised when a `Deserialize` struct type received a field with an /// unrecognized name.
  * `next_entry_seed` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* /// This returns `Ok(Some((key, value)))` for the next (key-value) pair in /// the map, or `Ok(None)...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 12`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1654`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.606
  * `Betweenness (structural):` 0.028464 | `Closeness (structural):` 0.305003
  * `Imports (Out-Degree: 6):` ignored_any, impls, value, core::error::Error, crate::lib::*, crate::std_error::Error, self::Unexpected::*, self::ignored_any::IgnoredAny...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `serde_derive/src/de/struct_.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.426)
- **Top Global Matches:** file_cluster_8: 9.426, file_cluster_6: 10.76, file_cluster_4: 18.315
- **Magnitude:** 268.88 | **LOC:** 698 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 2.003; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.3%), Mutation Surface (formerly State Flux) (11.4%)
- **Documentation Coverage:** 64.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_map` **(Many-Argument Workhorses)** (Impact: 104.1)
  * `deserialize_map_in_place` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `deserialize` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* /// Generates `Deserialize::deserialize` body for a `struct Struct {...}`
  * `deserialize_in_place` **(Many-Argument Workhorses)** (Impact: 14.4)
    * *Intent:* /// Generates `Deserialize::deserialize_in_place` body for a `struct Struct {...}`
  * `deserialize_field_identifier` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* /// Generates enum and its `Deserialize` implementation that represents each /// non-skipped field o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.003
  * `Betweenness (structural):` 0.00063 | `Closeness (structural):` 0.236734
  * `Imports (Out-Degree: 9):` crate::de::FieldWithAliases, crate::de::Parameters, crate::de::StructForm, crate::de::deserialize_seq, crate::de::deserialize_seq_in_place, crate::de::expr_is_missing, crate::de::field_i, crate::de::has_flatten...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `serde_derive/src/bound.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.975)
- **Top Global Matches:** file_cluster_4: 6.975, file_cluster_0: 9.223, file_cluster_15: 9.377
- **Magnitude:** 227.68 | **LOC:** 426 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 15.797; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (64.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.8%), Guard Balance (formerly Safety Score) (53.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_bound` **(Many-Argument Workhorses)** (Impact: 83.0)
    * *Intent:* // Puts the given bound on any generic type parameters that are used in fields // for which filter r...
  * `visit_type` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* // Everything below is simply traversing the syntax tree.
  * `with_where_predicates_from_variants` **(Compute Cores)** (Impact: 13.2)
  * `visit_path` **(Defensive Guards)** (Impact: 13.0)
  * `with_where_predicates_from_fields` **(Compute Cores)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 11`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.797
  * `Betweenness (structural):` 0.001176 | `Closeness (structural):` 0.347432
  * `Imports (Out-Degree: 3):` crate::internals::ast::Container, crate::internals::ast::Data, crate::internals::attr, crate::internals::ungroup, proc_macro2::Span, std::collections::HashSet, syn::Token, syn::punctuated::Pair...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test_suite/tests/test_de.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.356)
- **Top Global Matches:** file_cluster_12: 8.356, file_cluster_13: 8.367, file_cluster_2: 9.761
- **Magnitude:** 222.98 | **LOC:** 2388 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **59**; blast radius 1.247; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (36.2%), Connectivity (formerly Api Exposure) (1.8%), Complexity Load (formerly Cognitive Load) (1.6%)
- **Documentation Coverage:** 98.1132% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Generic / Templated Code)** (Impact: 5.9)
  * `test_atomics` **(Annotated & Test Methods)** (Impact: 4.7)
  * `deserialize` **(Generic / Templated Code)** (Impact: 3.2)
  * `assert_de_tokens_ignore` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test` **(Generic / Templated Code)** (Impact: 2.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 20`
* *Defense:* Documentation Blocks `doc: 72`, Test Assertions `test: 689`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.247
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.004329
  * `Imports (Out-Degree: 3):` macros, serde::de::Deserialize, serde::de::DeserializeOwned, serde::de::Deserializer, serde::de::IntoDeserializer, serde::de::value::F32Deserializer, serde::de::value::F64Deserializer, serde_derive::Deserialize...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `serde_derive/src/de/identifier.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.774)
- **Top Global Matches:** file_cluster_0: 6.774, file_cluster_4: 9.5, file_cluster_15: 9.873
- **Magnitude:** 222.9 | **LOC:** 478 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 1.941; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.3%), Connectivity (formerly Api Exposure) (48.9%), Mutation Surface (formerly State Flux) (13.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_identifier` **(Many-Argument Workhorses)** (Impact: 88.2)
  * `deserialize_custom` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* // Generates `Deserialize::deserialize` body for an enum with // `serde(field_identifier)` or `serde...
  * `deserialize_generated` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `visit_borrowed_str` **(Generic / Templated Code)** (Impact: 4.1)
  * `visit_borrowed_bytes` **(Generic / Templated Code)** (Impact: 4.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.941
  * `Betweenness (structural):` 0.000691 | `Closeness (structural):` 0.236236
  * `Imports (Out-Degree: 8):` crate::de::FieldWithAliases, crate::de::Parameters, crate::fragment::Fragment, crate::fragment::Stmts, crate::internals::ast::Style, crate::internals::ast::Variant, crate::internals::attr, crate::private...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `serde_core/src/ser/impls.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.343)
- **Top Global Matches:** file_cluster_0: 5.343, file_cluster_13: 9.746, file_cluster_5: 10.695
- **Magnitude:** 208.28 | **LOC:** 1046 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 5.232; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.1%), Guard Balance (formerly Safety Score) (43.6%), Mutation Surface (formerly State Flux) (21.5%)
- **Documentation Coverage:** 84.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize` **(Generic / Templated Code)** (Impact: 9.7)
  * `format_u8` **(Type Conversions)** (Impact: 9.7)
  * `serialize` **(Generic / Templated Code)** (Impact: 9.7)
  * `serialize` **(Generic / Templated Code)** (Impact: 7.9)
  * `serialize` **(Generic / Templated Code)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 676`, Test Assertions `test: 6`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.232
  * `Betweenness (structural):` 0.000471 | `Closeness (structural):` 0.212705
  * `Imports (Out-Degree: 3):` crate::lib::*, crate::ser::Error, crate::ser::Serialize, crate::ser::SerializeTuple, crate::ser::Serializer, std::os::unix::ffi::OsStrExt, std::os::windows::ffi::OsStrExt, super::SerializeStruct
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `serde_derive/src/internals/check.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.771)
- **Top Global Matches:** file_cluster_15: 6.771, file_cluster_9: 7.018, file_cluster_16: 8.371
- **Magnitude:** 188.24 | **LOC:** 478 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 14.066; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (14.4%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_internal_tag_field_name_conflict` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* // The tag of an internally-tagged struct variant must not be the same as either // one of its field...
  * `check_transparent` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* // Enums and unit structs cannot be transparent.
  * `check_variant_skip_attrs` **(Many-Argument Workhorses)** (Impact: 24.3)
    * *Intent:* // Skip-(de)serializing attributes are not allowed on variants marked // (de)serialize_with.
  * `check_default_on_tuple` **(Defensive Guards)** (Impact: 18.6)
    * *Intent:* // If some field of a tuple struct is marked #[serde(default)] then all fields // after it must also...
  * `check_identifier` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* // The `other` attribute must be used at most once and it must be the last // variant of an enum. //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.066
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.248843
  * `Imports (Out-Degree: 4):` crate::internals::Ctxt, crate::internals::Derive, crate::internals::ast::Container, crate::internals::ast::Data, crate::internals::ast::Field, crate::internals::ast::Style, crate::internals::attr::Default, crate::internals::attr::Identifier...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `serde_derive/src/de/enum_adjacently.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.306)
- **Top Global Matches:** file_cluster_6: 7.306, file_cluster_8: 12.381, file_cluster_4: 13.711
- **Magnitude:** 160.72 | **LOC:** 325 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 1.86; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.4%), Mutation Surface (formerly State Flux) (49.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize` **(Many-Argument Workhorses)** (Impact: 110.8)
    * *Intent:* /// Generates `Deserialize::deserialize` body for an `enum Enum {...}` with `#[serde(tag, content)]`...
  * `visit_map` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `visit_seq` **(Generic / Templated Code)** (Impact: 6.7)
  * `deserialize` **(Generic / Templated Code)** (Impact: 3.9)
  * `expecting` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.86
  * `Betweenness (structural):` 0.00061 | `Closeness (structural):` 0.23574
  * `Imports (Out-Degree: 10):` crate::de::Parameters, crate::de::enum_, crate::de::enum_untagged, crate::de::field_i, crate::fragment::Fragment, crate::fragment::Match, crate::internals::ast::Style, crate::internals::ast::Variant...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test_suite/tests/test_gen.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.288)
- **Top Global Matches:** file_cluster_0: 6.288, file_cluster_13: 9.367, file_cluster_15: 10.84
- **Magnitude:** 159.74 | **LOC:** 961 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.0%), Connectivity (formerly Api Exposure) (12.0%), Complexity Load (formerly Cognitive Load) (1.5%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_gen` **(Annotated & Test Methods)** (Impact: 40.4)
    * *Intent:* //////////////////////////////////////////////////////////////////////////
  * `serialize_some_other_variant` **(Generic / Templated Code)** (Impact: 2.3)
  * `vec_first_element` **(Generic / Templated Code)** (Impact: 2.1)
  * `ser_x` **(Generic / Templated Code)** (Impact: 1.9)
  * `serialize_with` **(Generic / Templated Code)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 105`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 6`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 96`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` self::de_x, self::ser_x, serde::de::Deserialize, serde::de::DeserializeOwned, serde::de::Deserializer, serde::ser::Serialize, serde::ser::Serializer, serde_derive::Deserialize...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `serde_derive/src/internals/receiver.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_12: 6.609, file_cluster_15: 6.955, file_cluster_0: 8.514
- **Magnitude:** 137.56 | **LOC:** 294 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 8.011; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Mutation Surface (formerly State Flux) (36.0%), Connectivity (formerly Api Exposure) (13.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_generics_mut` **(Compute Cores)** (Impact: 15.2)
  * `visit_type_mut_impl` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* // Everything below is simply traversing the syntax tree.
  * `self_to_expr_path` **(Defensive Guards)** (Impact: 11.1)
  * `visit_type_mut` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* // `Self` -> `Receiver`
  * `visit_path_arguments_mut` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.011
  * `Betweenness (structural):` 5.4e-05 | `Closeness (structural):` 0.250792
  * `Imports (Out-Degree: 1):` crate::internals::respan::respan, proc_macro2::Span, quote::ToTokens, std::mem, syn::Data, syn::DeriveInput, syn::Expr, syn::ExprPath...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test_suite/tests/test_de_error.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.391)
- **Top Global Matches:** file_cluster_13: 6.391, file_cluster_2: 7.699, file_cluster_0: 8.068
- **Magnitude:** 135.46 | **LOC:** 1569 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 1.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (40.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_u64` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_u128` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_i8` **(I/O & Config Routines)** (Impact: 2.0)
  * `test_i16` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_i32` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 281`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` serde::de::Deserialize, serde::de::IntoDeserializer, serde_derive::Deserialize, serde_test::Token, serde_test::assert_de_tokens_error, std::collections::BTreeMap, std::collections::BTreeSet, std::collections::HashMap...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `serde_core/src/ser/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_0: 6.39, file_cluster_13: 10.859, file_cluster_15: 11.71
- **Magnitude:** 130.78 | **LOC:** 2011 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **8**; blast radius 28.63; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (11.1%), Mutation Surface (formerly State Flux) (9.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iterator_len_hint` **(Generic / Templated Code)** (Impact: 4.7)
  * `serialize_newtype_variant` **(Generic / Templated Code)** (Impact: 2.9)
    * *Intent:* /// } /// /// impl Serialize for E { /// fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::E...
  * `serialize_tuple_variant` **(Generic / Templated Code)** (Impact: 2.8)
    * *Intent:* /// tv.serialize_field(b)?; /// tv.end() /// } /// E::U(ref a, ref b, ref c) => { /// let mut tv = s...
  * `serialize_struct_variant` **(Generic / Templated Code)** (Impact: 2.8)
    * *Intent:* /// ref r, /// ref g, /// ref b, /// } => { /// let mut sv = serializer.serialize_struct_variant("E"...
  * `serialize_unit_variant` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* /// } /// /// impl Serialize for E { /// fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::E...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1694`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.63
  * `Betweenness (structural):` 0.016367 | `Closeness (structural):` 0.286895
  * `Imports (Out-Degree: 5):` fmt, impls, impossible, core::error::Error, crate::lib::*, crate::std_error::Error, self::impossible::Impossible, std::error::Error
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `test_suite/tests/test_ser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.286)
- **Top Global Matches:** file_cluster_13: 6.286, file_cluster_2: 7.62, file_cluster_12: 8.022
- **Magnitude:** 106.06 | **LOC:** 920 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **40**; blast radius 1.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.2%)
- **Documentation Coverage:** 98.4127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_system_time` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_cannot_serialize_paths` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_result` **(I/O & Config Routines)** (Impact: 1.5)
  * `test_slice` **(Annotated & Test Methods)** (Impact: 1.5)
  * `test_array` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 48`, Test Assertions `test: 63`, Locks & Synchronization `sync_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` macros, serde_derive::Serialize, serde_test::Configure, serde_test::Token, serde_test::assert_ser_tokens, serde_test::assert_ser_tokens_error, std::cell::RefCell, std::collections::BTreeMap...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `serde_derive/src/de/tuple.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.532)
- **Top Global Matches:** file_cluster_0: 6.532, file_cluster_15: 7.231, file_cluster_13: 8.151
- **Magnitude:** 88.08 | **LOC:** 284 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 1.916; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (85.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.7%), Mutation Surface (formerly State Flux) (13.2%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize` **(Many-Argument Workhorses)** (Impact: 32.9)
    * *Intent:* /// Generates `Deserialize::deserialize` body for a `struct Tuple(...);` including `struct Newtype(T...
  * `deserialize_in_place` **(Many-Argument Workhorses)** (Impact: 20.9)
    * *Intent:* /// Generates `Deserialize::deserialize_in_place` body for a `struct Tuple(...);` including `struct ...
  * `deserialize_newtype_struct` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `visit_seq` **(Generic / Templated Code)** (Impact: 2.1)
  * `visit_newtype_struct` **(Generic / Templated Code)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.916
  * `Betweenness (structural):` 0.004447 | `Closeness (structural):` 0.236236
  * `Imports (Out-Degree: 8):` crate::de::Parameters, crate::de::TupleForm, crate::de::deserialize_seq, crate::de::deserialize_seq_in_place, crate::de::has_flatten, crate::de::place_lifetime, crate::fragment::Fragment, crate::fragment::Stmts...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `serde_derive/src/internals/case.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_0: 7.656, file_cluster_15: 7.981, file_cluster_13: 8.374
- **Magnitude:** 81.72 | **LOC:** 201 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 9.309; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.3%), Connectivity (formerly Api Exposure) (47.1%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fmt` **(Compute Cores)** (Impact: 14.5)
  * `apply_to_field` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* /// Apply a renaming rule to a struct field, returning the version expected in the source.
  * `apply_to_variant` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* /// Apply a renaming rule to an enum variant, returning the version expected in the source.
  * `from_str` **(Generic / Templated Code)** (Impact: 4.7)
  * `or` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* /// Returns the `RenameRule` if it is not `None`, `rule_b` otherwise.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 18`, Test Assertions `test: 19`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.309
  * `Betweenness (structural):` 0.002506 | `Closeness (structural):` 0.250792
  * `Imports (Out-Degree: 1):` self::RenameRule::*, std::fmt, std::fmt::Debug, std::fmt::Display
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `.github/workflows/ci.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.365)
- **Top Global Matches:** file_cluster_11: 6.365, file_cluster_2: 6.615, file_cluster_15: 7.09
- **Magnitude:** 80.9 | **LOC:** 180 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.18; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.6%), Mutation Surface (formerly State Flux) (33.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Interface Declarations)** (Impact: 3.2)
  * `run` **(I/O & Config Routines)** (Impact: 3.1)
  * `run` **(Interface Declarations)** (Impact: 2.1)
  * `run` **(Interface Declarations)** (Impact: 2.1)
  * `run` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 13`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v6, upload-artifact@v6, install@cargo-docs-rs, install@cargo-outdated, rust-toolchain@1.71.0, rust-toolchain@clippy, rust-toolchain@master, rust-toolchain@miri...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `serde_derive/src/internals/ast.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.061)
- **Top Global Matches:** file_cluster_0: 6.061, file_cluster_10: 9.364, file_cluster_15: 9.79
- **Magnitude:** 77.8 | **LOC:** 226 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **7**; blast radius 47.049; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.8%), Guard Balance (formerly Safety Score) (48.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.6%), Mutation Surface (formerly State Flux) (14.6%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_ast` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* /// Convert the raw Syn ast into a parsed container object, collecting errors in `cx`.
  * `enum_from_ast` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `fields_from_ast` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `struct_from_ast` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `all_fields` **(Generic / Templated Code)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.049
  * `Betweenness (structural):` 0.000947 | `Closeness (structural):` 0.256146
  * `Imports (Out-Degree: 4):` crate::internals::Ctxt, crate::internals::Derive, crate::internals::attr, crate::internals::check, proc_macro2::Ident, syn::Token, syn::punctuated::Punctuated
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test_suite/tests/test_de.rs` (RUST) | Magnitude: 222.98 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1754), Test Assertions (test: 689), Decorators, Annotations & Attributes (decorators: 137), Calls & Signatures With Arguments (args: 118)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `serde_derive/src/internals/respan.rs` (RUST) | Magnitude: 10.08 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `serde/build.rs` (RUST) | Magnitude: 14.58 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Print / Console Output (debug_prints: 15), Branches & Conditionals (branch: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `serde_derive/src/de.rs` -> **dishmaker** (100.0% isolated ownership) | Magnitude: 323.2
- `serde_derive/src/bound.rs` -> **dishmaker** (100.0% isolated ownership) | Magnitude: 227.68
- `serde_derive/src/de/enum_adjacently.rs` -> **dishmaker** (100.0% isolated ownership) | Magnitude: 160.72
- `.github/workflows/ci.yml` -> **David Tolnay** (100.0% isolated ownership) | Magnitude: 80.9
- `serde_derive/src/internals/ast.rs` -> **dishmaker** (100.0% isolated ownership) | Magnitude: 77.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `serde_derive/src/lib.rs` -> **Severity: 1.719** (Bridge: 0.141 * Flux: 12.191%)
- `serde_derive/src/de.rs` -> **Severity: 1.09** (Bridge: 0.0489 * Flux: 22.27%)
- `serde_derive/src/internals/mod.rs` -> **Severity: 0.836** (Bridge: 0.0167 * Flux: 50.0%)
- `serde_derive/src/ser.rs` -> **Severity: 0.831** (Bridge: 0.042 * Flux: 19.7948%)
- `serde_core/src/de/mod.rs` -> **Severity: 0.282** (Bridge: 0.0285 * Flux: 9.9082%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `serde_derive/src/lib.rs` -> **Severity: 31.83** (Embedded: 0.6719 * Error Risk: 47.3708%)
- `serde_derive/src/bound.rs` -> **Severity: 18.516** (Embedded: 0.3474 * Error Risk: 53.2934%)
- `serde_derive/src/internals/mod.rs` -> **Severity: 18.497** (Embedded: 0.3647 * Error Risk: 50.7142%)
- `serde_derive/src/internals/ctxt.rs` -> **Severity: 17.772** (Embedded: 0.2539 * Error Risk: 70.0%)
- `serde_derive/src/pretend.rs` -> **Severity: 17.394** (Embedded: 0.3453 * Error Risk: 50.3788%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `serde_derive/src/lib.rs` -> **Severity: 14355.1** (Blast Radius: 143.551 * Doc Risk: 100.0%)
- `serde_derive/src/internals/mod.rs` -> **Severity: 3734.5** (Blast Radius: 37.345 * Doc Risk: 100.0%)
- `serde_derive/src/internals/ast.rs` -> **Severity: 3659.368** (Blast Radius: 47.049 * Doc Risk: 77.7778%)
- `serde_derive/src/internals/attr.rs` -> **Severity: 3342.035** (Blast Radius: 36.992 * Doc Risk: 90.3448%)
- `serde_derive/src/bound.rs` -> **Severity: 1579.7** (Blast Radius: 15.797 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 39 literal sites + 2 sites through wrappers = 41

- `from_str` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test_suite/tests/ui/unimplemented/required_locally.rs`
- `to_string` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test_suite/tests/ui/unimplemented/required_locally.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6159 call pairs -- scoped 27.5%, unique 0.0%, ambiguous 18.4%, external 54.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 6159 | 27.5% | 0.0% | 18.4% | 54.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 192 source files by call graph, 0 headers by include count, 40 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `serde_derive/src/internals/attr.rs` | 21 (+1 possible) | 101 | 75 |
| `serde_core/src/de/mod.rs` | 11 (+10 possible) | 87 | 6 |
| `serde_derive/src/de.rs` | 11 | 22 | 26 |
| `serde_derive/src/internals/name.rs` | 9 | 27 | 15 |
| `serde_derive/src/internals/ctxt.rs` | 5 | 29 | 14 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| quote | 21 | 33 | 0 |
| proc_macro2 | 20 | 33 | 0 |
| syn | 19 | 62 | 0 |
| serde_test | 15 | 47 | 0 |
| E | 1 | 1 | 0 |
| Exp | 1 | 1 | 0 |
| Test | 1 | 1 | 0 |
| desugared | 1 | 1 | 0 |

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
