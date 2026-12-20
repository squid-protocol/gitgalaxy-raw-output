# ARCHITECTURAL_BRIEF: orjson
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
- **Scope:** 1534 analyzed artifact(s), 407725 LOC.
- **Load-bearing artifact:** `orjson-3.11.8/include/cargo/libc-0.2.183/src/lib.rs` -- 273 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `orjson-3.11.8/include/cargo/syn-2.0.117/src/lib.rs` -- pulls in 258 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/apple/mod.rs` at magnitude 4247.36 (structural weight, not risk).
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
| Total Artifacts | 1801 |
| Analyzed Artifacts (Scanned) | 1534 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 267 |
| Total LOC | 407725 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.2% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8292 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2402 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 48.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.0428 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 76 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1290 | 397832 | 84.1% |
| PLAINTEXT | 104 | 0 | 6.8% |
| MARKDOWN | 66 | 0 | 4.3% |
| PYTHON | 36 | 7170 | 2.3% |
| YAML | 28 | 1582 | 1.8% |
| SHELL | 6 | 39 | 0.4% |
| CSS | 2 | 692 | 0.1% |
| C | 1 | 12 | 0.1% |
| JSON | 1 | 398 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1534 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Declarative / Non-Code 18%, State Mutators Files 15%, Large Core Modules (3) 10%, Parameter Forwarders Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1364 | 88.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 170 | 11.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 267*

**Composition by Extension & Reason:**
- `.json`: 70x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 47x Excluded (Unsupported Extension: '.toml'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.orig`: 35x Excluded (Unsupported Extension: '.orig')
- `.lock`: 31x Excluded (Unsupported Extension: '.lock')
- `.txt`: 6x Excluded (Machine-Generated Source Code Signature: 8841 LOC), 4x Excluded (Machine-Generated Source Code Signature: 23945 LOC), 2x Excluded (Machine-Generated Source Code Signature: 19787 LOC)
- `.stderr`: 20x Excluded (Unsupported Extension: '.stderr')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable)
- `.rs`: 1x Excluded (Machine-Generated Source Code Signature: 114410 LOC), 1x Excluded (Machine-Generated Source Code Signature: 6157 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1630 LOC)
- `.fst`: 2x Excluded (Unsupported Extension: '.fst')
- `.0`: 1x Excluded (Unsupported Extension: '.0')
- `.apache2`: 1x Excluded (Unsupported Extension: '.Apache2')
- `.mit`: 1x Excluded (Unsupported Extension: '.MIT')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.c`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.6 | 6.5 | 4.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.1 | 24.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.2 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 34.4 | 27.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 95.6 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.5 | 74.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4459 | 451 | 7 | `orjson-3.11.8/include/cargo/zmij-1.0.21/src/lib.rs` |
| cleanup | 254 | 48 | 0 | `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/generate-encoding-data.py` |
| guards | 62805 | 965 | 35 | `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/android/mod.rs` |
| danger | 5043 | 397 | 6 | `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read/cfi.rs` |
| concurrency | 870 | 175 | 1 | `orjson-3.11.8/include/cargo/portable-atomic-util-0.2.6/src/arc.rs` |
| connectivity | 101593 | 1197 | 78 | `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/apple/mod.rs` |
| io | 367 | 72 | 0 | `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/generate-encoding-data.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 18 | 17 | 0 | `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/generate-encoding-data.py` |
| time | 230 | 39 | 0 | `orjson-3.11.8/test/test_datetime.py` |
| serialization | 826 | 43 | 0 | `orjson-3.11.8/test/test_type.py` |
| regex | 3 | 2 | 0 | `orjson-3.11.8/include/cargo/once_cell-1.21.4/examples/regex.rs` |
| events | 189 | 45 | 0 | `orjson-3.11.8/include/cargo/jiff-0.2.23/src/tz/db/zoneinfo/enabled.rs` |
| tests | 11217 | 435 | 13 | `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/tests/helper.rs` |
| docs | 88785 | 710 | 94 | `orjson-3.11.8/include/cargo/jiff-0.2.23/src/zoned.rs` |
| debt | 2299 | 390 | 3 | `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/tests/helper.rs` |
| mutation | 93121 | 1070 | 131 | `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/android/mod.rs` |
| dead_code | 8524 | 304 | 4 | `orjson-3.11.8/include/cargo/libc-0.2.183/src/fuchsia/mod.rs` |
| credential | 7 | 3 | 0 | `orjson-3.11.8/include/cargo/jiff-0.2.23/src/fmt/temporal/printer.rs` |
| threat | 65 | 15 | 0 | `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/src/utf_16.rs` |
| ml_ai | 812 | 115 | 0 | `orjson-3.11.8/include/cargo/libc-0.2.183/src/psp.rs` |
| ui | 1 | 1 | 0 | `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/rustdoc.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/generate-encoding-data.py` (Hits: 225)
- `orjson-3.11.8/include/cargo/pyo3-build-config-0.28.2/src/lib.rs` (Hits: 9)
- `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`orjson-3.11.8/include/cargo/libc-0.2.183/src/lib.rs`) — 273 inbound connections
2. **object.rs** (`orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/src/object.rs`) — 92 inbound connections
3. **lib.rs** (`orjson-3.11.8/include/cargo/proc-macro2-1.0.106/src/lib.rs`) — 87 inbound connections
4. **mod.rs** (`orjson-3.11.8/include/cargo/jiff-0.2.23/src/error/mod.rs`) — 65 inbound connections
5. **constants.rs** (`orjson-3.11.8/include/cargo/gimli-0.32.3/src/constants.rs`) — 54 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`orjson-3.11.8/include/cargo/syn-2.0.117/src/lib.rs`) — 258 outbound dependencies
2. **eq.rs** (`orjson-3.11.8/include/cargo/syn-2.0.117/tests/common/eq.rs`) — 210 outbound dependencies
3. **mod.rs** (`orjson-3.11.8/src/ffi/mod.rs`) — 205 outbound dependencies
4. **lib.rs** (`orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/src/lib.rs`) — 117 outbound dependencies
5. **expr.rs** (`orjson-3.11.8/include/cargo/syn-2.0.117/src/expr.rs`) — 100 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `write` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/gimli-0.32.3/src/write/op.rs`) -> Impact: **358.7** | LOC: 242
- `add_default_flags` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs`) -> Impact: **260.2** | LOC: 508
- `ambig_ty` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/syn-2.0.117/src/ty.rs`) -> Impact: **256.7** | LOC: 294
- `parse_rest_of_item` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/syn-2.0.117/src/item.rs`) -> Impact: **236.8** | LOC: 176
- `from_ast` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/serde_derive-1.0.228/src/internals/attr.rs`) -> Impact: **216.2** | LOC: 250
  * *Intent:* /// Extract out the `#[serde(...)]` attributes from a struct field.
- `write` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/gimli-0.32.3/src/write/line.rs`) -> Impact: **215.7** | LOC: 198
  * *Intent:* /// Write the line number program to the given section. /// /// # Panics /// /// Panics if `self.is_none()`.
- `write` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/gimli-0.32.3/src/write/unit.rs`) -> Impact: **212.8** | LOC: 237
  * *Intent:* /// Write the attribute value to the given sections.
- `scan_right` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/syn-2.0.117/src/fixup.rs`) -> Impact: **210.1** | LOC: 282
- `evaluate_one_operation` **(Compute Cores)** (@ `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read/op.rs`) -> Impact: **191.0** | LOC: 370
- `from_ast` **(Many-Argument Workhorses)** (@ `orjson-3.11.8/include/cargo/serde_derive-1.0.228/src/internals/attr.rs`) -> Impact: **180.0** | LOC: 309
  * *Intent:* /// Extract out the `#[serde(...)]` attributes from an item.

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `orjson-3.11.8/include/cargo/syn-2.0.117/src` | 48 | 10692.16 | 11.75% | 14.02% |
| `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read` | 24 | 9426.3 | 6.96% | 23.75% |
| `orjson-3.11.8/include/cargo/syn-2.0.117/src/gen` | 8 | 6721.32 | 7.26% | 19.1% |
| `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/src` | 19 | 4550.58 | 18.2% | 52.88% |
| `orjson-3.11.8/test` | 34 | 4521.14 | 8.87% | 0.0% |
| `orjson-3.11.8/include/cargo/gimli-0.32.3/src/write` | 14 | 4367.34 | 6.97% | 15.62% |
| `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/hurd` | 3 | 4271.24 | 1.82% | 33.33% |
| `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/apple` | 1 | 4247.36 | 4.0% | 99.86% |
| `orjson-3.11.8/include/cargo/libc-0.2.183/src` | 10 | 4179.74 | 2.41% | 12.95% |
| `orjson-3.11.8/include/cargo/libc-0.2.183/src/fuchsia` | 4 | 4074.52 | 1.31% | 25.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `orjson-3.11.8/include/cargo/cfg-if-1.0.4/src/lib.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/fuchsia/mod.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/qurt/mod.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/solid/mod.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/teeos/mod.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `orjson-3.11.8/include/cargo/bytecount-0.6.9/src/simd/generic.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/gimli-0.32.3/src/arch.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/shared/crc32/mod.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/util/escape.rs` -> **100.0%** Exposure
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/util/libm.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/fuchsia/mod.rs` -> **515** Orphaned Functions | **0** Duplicates
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/vxworks/mod.rs` -> **376** Orphaned Functions | **0** Duplicates
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/hurd/mod.rs` -> **373** Orphaned Functions | **0** Duplicates
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/mod.rs` -> **347** Orphaned Functions | **0** Duplicates
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/aix/mod.rs` -> **345** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `10351` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/apple/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 11.257)
- **Top Global Matches:** file_cluster_15: 11.257, file_cluster_16: 12.329, file_cluster_11: 12.342
- **Magnitude:** 4247.36 | **LOC:** 5187 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 96.9858% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eq` **(Compute Cores)** (Impact: 28.9)
  * `eq` **(Compute Cores)** (Impact: 14.7)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.6)
  * `eq` **(Parameter Forwarders)** (Impact: 4.2)
  * `mach_vm_map` **(Many-Argument Workhorses)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 653`, Calls & Signatures With Arguments `args: 306`, Function Declarations `func_start: 294`, Class / Struct Declarations `class_start: 131`
* *Risk/State:* State Mutation `state_mutation: 15`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 266`
* *Architecture:* Public / Exported Surface `api: 3506`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 148`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 2011`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.000795 | `Closeness (structural):` 0.063443
  * `Imports (Out-Degree: 3):` b32, b64, crate::cmsghdr, crate::off_t, crate::prelude::*, self::b32::*, self::b64::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/hurd/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 11.881)
- **Top Global Matches:** file_cluster_15: 11.881, file_cluster_11: 12.861, file_cluster_16: 12.889
- **Magnitude:** 4087.96 | **LOC:** 4565 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.9861% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 9.4)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `CPU_COUNT_S` **(Parameter Forwarders)** (Impact: 3.9)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `CPU_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 757`, Calls & Signatures With Arguments `args: 396`, Function Declarations `func_start: 395`, Class / Struct Declarations `class_start: 95`
* *Risk/State:* State Mutation `state_mutation: 7`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 373`
* *Architecture:* Public / Exported Surface `api: 3241`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 2099`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.579
  * `Betweenness (structural):` 0.000398 | `Closeness (structural):` 0.079817
  * `Imports (Out-Degree: 3):` b32, b64, crate::c_schar, crate::prelude::*, self::b32::*, self::b64::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/fuchsia/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 13.189)
- **Top Global Matches:** file_cluster_15: 13.189, file_cluster_16: 14.081, file_cluster_11: 14.139
- **Magnitude:** 3864.46 | **LOC:** 4027 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 5.23; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Compute Cores)** (Impact: 9.1)
  * `CMSG_FIRSTHDR` **(Compute Cores)** (Impact: 4.6)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `FD_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
  * `CPU_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 631`, Calls & Signatures With Arguments `args: 532`, Function Declarations `func_start: 532`, Class / Struct Declarations `class_start: 104`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 515`
* *Architecture:* Public / Exported Surface `api: 2818`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 25`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 1651`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.23
  * `Betweenness (structural):` 0.000597 | `Closeness (structural):` 0.108073
  * `Imports (Out-Degree: 4):` aarch64, riscv64, x86_64, crate::prelude::*, self::aarch64::*, self::riscv64::*, self::x86_64::*
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/freebsdlike/freebsd/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 11.46)
- **Top Global Matches:** file_cluster_15: 11.46, file_cluster_16: 12.519, file_cluster_13: 12.567
- **Magnitude:** 3678.64 | **LOC:** 5190 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eq` **(Compute Cores)** (Impact: 26.9)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.5)
  * `eq` **(State Mutators)** (Impact: 7.2)
  * `devstat_selectdevs` **(Many-Argument Workhorses)** (Impact: 4.7)
  * `SOCKCREDSIZE` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 626`, Calls & Signatures With Arguments `args: 314`, Function Declarations `func_start: 299`, Class / Struct Declarations `class_start: 165`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 9`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 268`
* *Architecture:* Public / Exported Surface `api: 2949`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 416`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 1665`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.292
  * `Betweenness (structural):` 0.003577 | `Closeness (structural):` 0.052604
  * `Imports (Out-Degree: 13):` aarch64, arm, freebsd11, freebsd12, freebsd13, freebsd14, freebsd15, powerpc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/psp.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.562)
- **Top Global Matches:** file_cluster_15: 6.562, file_cluster_13: 7.267, file_cluster_11: 7.626
- **Magnitude:** 3354.34 | **LOC:** 4132 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 5.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sceGuCopyImage` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `sceNetAdhocMatchingCreate` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `sceNetAdhocPtpOpen` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `sceMpegCreate` **(Parameter Forwarders)** (Impact: 3.3)
  * `sceGuDrawSpline` **(State Mutators)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 804`, Calls & Signatures With Arguments `args: 818`, Function Declarations `func_start: 818`, Class / Struct Declarations `class_start: 218`
* *Risk/State:* TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* Public / Exported Surface `api: 1855`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 166`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.10791
  * `Imports (Out-Degree: 1):` crate::prelude::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/linux/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.631)
- **Top Global Matches:** file_cluster_15: 8.631, file_cluster_13: 9.206, file_cluster_17: 9.451
- **Magnitude:** 3299.9 | **LOC:** 4419 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.323; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mq_timedreceive` **(Parameter Forwarders)** (Impact: 3.0)
  * `mq_timedsend` **(State Mutators)** (Impact: 3.0)
  * `splice` **(Parameter Forwarders)** (Impact: 3.0)
  * `posix_spawn` **(Parameter Forwarders)** (Impact: 3.0)
  * `posix_spawnp` **(Parameter Forwarders)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 272`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 143`
* *Risk/State:* State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 143`
* *Architecture:* Public / Exported Surface `api: 2910`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 1989`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 0.0105 | `Closeness (structural):` 0.063527
  * `Imports (Out-Degree: 5):` arch, gnu, musl, uclibc, crate::_IO, crate::_IOR, crate::_IOW, crate::_IOWR...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/android/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.132)
- **Top Global Matches:** file_cluster_15: 10.132, file_cluster_11: 11.139, file_cluster_16: 11.319
- **Magnitude:** 3284.6 | **LOC:** 3823 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.323; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.1098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 5.6)
  * `CPU_COUNT_S` **(Parameter Forwarders)** (Impact: 3.9)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `CPU_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
  * `process_vm_readv` **(State Mutators)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 72`
* *Risk/State:* State Mutation `state_mutation: 7`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 165`
* *Architecture:* Public / Exported Surface `api: 2868`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 2290`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 0.00139 | `Closeness (structural):` 0.063471
  * `Imports (Out-Degree: 4):` b32, b64, crate::cmsghdr, crate::msghdr, crate::prelude::*, self::b32::*, self::b64::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/aix/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.36)
- **Top Global Matches:** file_cluster_15: 10.36, file_cluster_11: 11.399, file_cluster_16: 11.544
- **Magnitude:** 3218.32 | **LOC:** 3364 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 9.4)
  * `eq` **(State Mutators)** (Impact: 5.5)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `WSTOPSIG` **(State Mutators)** (Impact: 4.6)
  * `WEXITSTATUS` **(State Mutators)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 485`, Calls & Signatures With Arguments `args: 363`, Function Declarations `func_start: 360`, Class / Struct Declarations `class_start: 55`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 345`
* *Architecture:* Public / Exported Surface `api: 2466`, Imports & Includes `import: 3`
* *Defense:* Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 1699`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.579
  * `Betweenness (structural):` 0.000199 | `Closeness (structural):` 0.079817
  * `Imports (Out-Degree: 2):` powerpc64, crate::in_addr_t, crate::in_port_t, crate::prelude::*, self::powerpc64::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/nto/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.478)
- **Top Global Matches:** file_cluster_15: 9.478, file_cluster_11: 10.613, file_cluster_16: 10.842
- **Magnitude:** 2750.86 | **LOC:** 3217 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_DEXTRA_VALID` **(Type Conversions)** (Impact: 7.4)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 5.6)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `SOCKCREDSIZE` **(Compute Cores)** (Impact: 4.4)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 449`, Calls & Signatures With Arguments `args: 241`, Function Declarations `func_start: 241`, Class / Struct Declarations `class_start: 84`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 229`
* *Architecture:* Public / Exported Surface `api: 2225`, Imports & Includes `import: 4`
* *Defense:* Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 1429`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.579
  * `Betweenness (structural):` 0.000597 | `Closeness (structural):` 0.079817
  * `Imports (Out-Degree: 4):` aarch64, neutrino, x86_64, crate::prelude::*, self::aarch64::*, self::neutrino::*, self::x86_64::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/solarish/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.122)
- **Top Global Matches:** file_cluster_15: 10.122, file_cluster_11: 11.162, file_cluster_16: 11.352
- **Magnitude:** 2593.38 | **LOC:** 3050 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.638; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 99.8308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eq` **(Compute Cores)** (Impact: 9.5)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.6)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `data_field_count` **(State Mutators)** (Impact: 3.9)
    * *Intent:* /// The siginfo_t will have differing contents based on the delivered signal. Based on /// `si_signo...
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 460`, Calls & Signatures With Arguments `args: 314`, Function Declarations `func_start: 304`, Class / Struct Declarations `class_start: 66`
* *Risk/State:* State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 286`
* *Architecture:* Public / Exported Surface `api: 1952`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1297`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.638
  * `Betweenness (structural):` 0.001193 | `Closeness (structural):` 0.079906
  * `Imports (Out-Degree: 7):` compat, illumos, solaris, x86, x86_64, x86_common, crate::prelude::*, self::compat::*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/cygwin/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.825)
- **Top Global Matches:** file_cluster_15: 8.825, file_cluster_11: 9.966, file_cluster_16: 10.285
- **Magnitude:** 2244.08 | **LOC:** 2389 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CPU_ISSET` **(Compute Cores)** (Impact: 5.6)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 5.6)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `CPU_COUNT_S` **(Parameter Forwarders)** (Impact: 3.9)
  * `CPU_SET` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 273`, Class / Struct Declarations `class_start: 53`
* *Risk/State:* State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 265`
* *Architecture:* Public / Exported Surface `api: 1672`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 1023`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.579
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.079817
  * `Imports (Out-Degree: 1):` crate::*, crate::prelude::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/vxworks/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.805)
- **Top Global Matches:** file_cluster_15: 10.805, file_cluster_16: 11.917, file_cluster_11: 11.933
- **Magnitude:** 2126.64 | **LOC:** 2467 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 5.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `posix_memalign` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `eq` **(Type Conversions)** (Impact: 5.8)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 5.7)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `hash` **(Type Conversions)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 487`, Calls & Signatures With Arguments `args: 395`, Function Declarations `func_start: 395`, Class / Struct Declarations `class_start: 57`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 376`
* *Architecture:* Public / Exported Surface `api: 1371`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 593`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.19
  * `Betweenness (structural):` 0.001594 | `Closeness (structural):` 0.10791
  * `Imports (Out-Degree: 9):` aarch64, arm, powerpc, powerpc64, riscv32, riscv64, x86, x86_64...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/syn-2.0.117/src/expr.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.001)
- **Top Global Matches:** file_cluster_4: 8.001, file_cluster_6: 11.529, file_cluster_0: 12.677
- **Magnitude:** 2066.46 | **LOC:** 4180 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **100**; blast radius 1.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.8%), Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 96.5116% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `atom_expr` **(Compute Cores)** (Impact: 149.3)
    * *Intent:* // Parse all atomic expressions which don't have to worry about precedence // interactions, as they ...
  * `parse_expr` **(Many-Argument Workhorses)** (Impact: 84.5)
  * `parse_with_earlier_boundary_rule` **(Compute Cores)** (Impact: 76.5)
  * `trailer_helper` **(Many-Argument Workhorses)** (Impact: 70.4)
  * `parse_range_end` **(Compute Cores)** (Impact: 55.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 718`, Structural Keywords (return/def/void/export) `structural_boundaries: 691`, Calls & Signatures With Arguments `args: 270`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 237`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 68`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 382`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.533
  * `Betweenness (structural):` 0.001367 | `Closeness (structural):` 0.049527
  * `Imports (Out-Degree: 33):` alloc::boxed::Box, alloc::format, alloc::string::ToString, alloc::vec::Vec, core::fmt, core::fmt::Display, core::hash::Hash, core::hash::Hasher...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/syn-2.0.117/src/item.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.441)
- **Top Global Matches:** file_cluster_4: 8.441, file_cluster_6: 10.594, file_cluster_0: 13.868
- **Magnitude:** 1944.04 | **LOC:** 3519 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **94**; blast radius 0.729; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.1481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_rest_of_item` **(Many-Argument Workhorses)** (Impact: 236.8)
  * `parse_impl` **(Compute Cores)** (Impact: 84.4)
  * `parse` **(Compute Cores)** (Impact: 75.5)
  * `parse_use_tree` **(Compute Cores)** (Impact: 74.8)
  * `parse` **(Compute Cores)** (Impact: 66.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 725`, Structural Keywords (return/def/void/export) `structural_boundaries: 741`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 261`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 135`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.729
  * `Betweenness (structural):` 0.000754 | `Closeness (structural):` 0.0531
  * `Imports (Out-Degree: 27):` alloc::boxed::Box, alloc::vec::Vec, core::mem, crate::attr, crate::attr::Attribute, crate::attr::FilterAttrs, crate::data::Fields, crate::data::FieldsNamed...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.55)
- **Top Global Matches:** file_cluster_4: 7.55, file_cluster_0: 11.127, file_cluster_15: 11.444
- **Magnitude:** 1925.96 | **LOC:** 4464 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **33**; blast radius 4.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 22.5962% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_default_flags` **(Many-Argument Workhorses)** (Impact: 260.2)
  * `get_base_compiler` **(Compute Cores)** (Impact: 123.7)
  * `get_base_archiver_variant` **(Many-Argument Workhorses)** (Impact: 90.4)
  * `try_compile` **(Many-Argument Workhorses)** (Impact: 75.4)
    * *Intent:* /// Run the compiler, generating the file `output` /// /// This will return a result instead of pani...
  * `try_get_compiler` **(Compute Cores)** (Impact: 50.0)
    * *Intent:* /// Get the compiler that's in use for this configuration. /// /// This will return a result instead...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 126 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 523`, Structural Keywords (return/def/void/export) `structural_boundaries: 505`, Calls & Signatures With Arguments `args: 206`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 183`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 76`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 1018`, Test Assertions `test: 10`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.284
  * `Betweenness (structural):` 0.008118 | `Closeness (structural):` 0.079829
  * `Imports (Out-Degree: 12):` command_helpers, flags, parallel, target, tempfile, tool, utilities, command_helpers::*...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/netbsdlike/netbsd/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.452)
- **Top Global Matches:** file_cluster_15: 9.452, file_cluster_11: 10.679, file_cluster_13: 10.704
- **Magnitude:** 1908.68 | **LOC:** 2488 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.5)
  * `SOCKCREDSIZE` **(Compute Cores)** (Impact: 4.4)
  * `eq` **(State Mutators)** (Impact: 3.6)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `kevent` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 195`, Class / Struct Declarations `class_start: 62`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 187`
* *Architecture:* Public / Exported Surface `api: 1450`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 752`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.292
  * `Betweenness (structural):` 0.001591 | `Closeness (structural):` 0.052585
  * `Imports (Out-Degree: 9):` aarch64, arm, mips, powerpc, riscv64, sparc64, x86, x86_64...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read/cfi.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.082)
- **Top Global Matches:** file_cluster_5: 9.082, file_cluster_12: 10.095, file_cluster_0: 11.444
- **Magnitude:** 1789.12 | **LOC:** 7952 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **50**; blast radius 0.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (28.2%)
- **Documentation Coverage:** 68.7732% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 110.8)
  * `evaluate` **(Many-Argument Workhorses)** (Impact: 54.5)
    * *Intent:* /// Evaluate one call frame instruction. Return `Ok(true)` if the row is /// complete, `Ok(false)` o...
  * `parse_rest` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `parse` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `parse_encoded_pointer` **(Many-Argument Workhorses)** (Impact: 28.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 28 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 1709`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 325`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 170`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 76`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 23`
* *Architecture:* Public / Exported Surface `api: 249`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 975`, Test Assertions `test: 418`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.426
  * `Betweenness (structural):` 0.002027 | `Closeness (structural):` 0.053768
  * `Imports (Out-Degree: 11):` alloc::boxed::Box, alloc::vec::Vec, core::cmp::Ordering, core::convert::TryFrom, core::convert::TryInto, core::fmt, core::fmt::Debug, core::iter::FromIterator...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/freebsdlike/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.183)
- **Top Global Matches:** file_cluster_15: 8.183, file_cluster_17: 9.251, file_cluster_11: 9.284
- **Magnitude:** 1752.88 | **LOC:** 1986 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `sendfile` **(Parameter Forwarders)** (Impact: 3.3)
  * `kevent` **(Many-Argument Workhorses)** (Impact: 3.2)
  * `sysctl` **(Parameter Forwarders)** (Impact: 3.0)
  * `posix_spawn` **(Parameter Forwarders)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 185`, Function Declarations `func_start: 178`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 171`
* *Architecture:* Public / Exported Surface `api: 1361`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 925`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.003967 | `Closeness (structural):` 0.063443
  * `Imports (Out-Degree: 3):` dragonfly, freebsd, crate::off_t, crate::prelude::*, self::dragonfly::*, self::freebsd::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/haiku/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.737)
- **Top Global Matches:** file_cluster_15: 9.737, file_cluster_11: 10.687, file_cluster_16: 11.038
- **Magnitude:** 1695.78 | **LOC:** 1962 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.579; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.6)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `FD_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
  * `recvfrom` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* State Mutation `state_mutation: 1`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 192`
* *Architecture:* Public / Exported Surface `api: 1287`, Imports & Includes `import: 6`
* *Defense:* Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 765`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.579
  * `Betweenness (structural):` 0.000995 | `Closeness (structural):` 0.079817
  * `Imports (Out-Degree: 6):` b32, b64, bsd, native, x86_64, crate::prelude::*, self::b32::*, self::b64::*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/bsd/netbsdlike/openbsd/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.797)
- **Top Global Matches:** file_cluster_15: 8.797, file_cluster_16: 10.238, file_cluster_11: 10.386
- **Magnitude:** 1671.5 | **LOC:** 2106 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eq` **(Compute Cores)** (Impact: 16.2)
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 7.5)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `WIFSIGNALED` **(State Mutators)** (Impact: 3.0)
  * `kevent` **(Parameter Forwarders)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 53`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 1438`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 719`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.292
  * `Betweenness (structural):` 0.001802 | `Closeness (structural):` 0.052546
  * `Imports (Out-Degree: 11):` aarch64, arm, mips64, powerpc, powerpc64, riscv64, sparc64, x86...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.81)
- **Top Global Matches:** file_cluster_15: 9.81, file_cluster_13: 10.054, file_cluster_11: 10.784
- **Magnitude:** 1650.58 | **LOC:** 2206 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.818; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 92.0833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eq` **(State Mutators)** (Impact: 7.2)
  * `KERNEL_VERSION` **(State Mutators)** (Impact: 6.2)
  * `CMSG_FIRSTHDR` **(Type Conversions)** (Impact: 4.6)
  * `eq` **(State Mutators)** (Impact: 3.6)
  * `FD_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* Public / Exported Surface `api: 1350`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 30`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 1055`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.818
  * `Betweenness (structural):` 0.013651 | `Closeness (structural):` 0.080086
  * `Imports (Out-Degree: 6):` android, emscripten, l4re, linux, linux_l4re_shared, crate::prelude::*, self::android::*, self::emscripten::*...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/linux_l4re_shared.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.11)
- **Top Global Matches:** file_cluster_15: 10.11, file_cluster_13: 10.836, file_cluster_11: 11.018
- **Magnitude:** 1600.6 | **LOC:** 1992 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.323; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMSG_NXTHDR` **(Type Conversions)** (Impact: 12.1)
  * `CPU_COUNT_S` **(Parameter Forwarders)** (Impact: 3.9)
  * `getnameinfo` **(Parameter Forwarders)** (Impact: 3.3)
  * `CPU_ZERO` **(Parameter Forwarders)** (Impact: 3.1)
  * `copy_file_range` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* State Mutation `state_mutation: 19`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1290`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 920`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.063471
  * `Imports (Out-Degree: 2):` crate::prelude::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/jiff-0.2.23/src/span.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.076)
- **Top Global Matches:** file_cluster_5: 7.076, file_cluster_12: 9.305, file_cluster_0: 10.457
- **Magnitude:** 1576.48 | **LOC:** 7187 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **29**; blast radius 4.121; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (71.7%), Connectivity (formerly Api Exposure) (51.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 39.801% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checked_mul` **(Compute Cores)** (Impact: 55.3)
    * *Intent:* /// This method can be used via the `*` operator. Note though that a panic /// happens on overflow. ...
  * `bubble` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* /// This "bubbles" up the units in a potentially "bottom heavy" span to /// larger units. For exampl...
  * `round` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* /// Rounds the given span using the given rounding configuration.
  * `from_invariant_duration` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* /// Converts the given duration to a `Span` whose units do not /// exceed `largest`. /// /// Note th...
  * `resign` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* /// Given some new units to set on this span and the span updates with the /// new units, this deter...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 326`, Structural Keywords (return/def/void/export) `structural_boundaries: 535`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 273`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 106`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 141`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3575`, Test Assertions `test: 68`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.121
  * `Betweenness (structural):` 0.018787 | `Closeness (structural):` 0.066665
  * `Imports (Out-Degree: 21):` alloc::string::ToString, core::cmp::Ordering, core::fmt::Write, core::time::Duration, crate::RoundMode, crate::SignedDuration, crate::Timestamp, crate::Zoned...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.547)
- **Top Global Matches:** file_cluster_13: 6.547, file_cluster_15: 7.529, file_cluster_11: 8.378
- **Magnitude:** 1567.54 | **LOC:** 2497 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 5.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (75.4%), Guard Balance (formerly Safety Score) (55.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pselect` **(Many-Argument Workhorses)** (Impact: 3.6)
  * `sendto` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `mmap` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `cfsetispeed` **(Annotated & Test Methods)** (Impact: 3.3)
  * `cfsetospeed` **(Annotated & Test Methods)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 377`, Function Declarations `func_start: 377`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 234`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 347`
* *Architecture:* Public / Exported Surface `api: 581`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 87`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.19
  * `Betweenness (structural):` 0.029746 | `Closeness (structural):` 0.10791
  * `Imports (Out-Degree: 12):` aix, bsd, cygwin, haiku, hurd, linux_like, newlib, nto...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/generate-encoding-data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.988)
- **Top Global Matches:** file_cluster_12: 6.988, file_cluster_7: 8.451, file_cluster_15: 9.734
- **Magnitude:** 1521.64 | **LOC:** 2008 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.196; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_variant_method` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `longest_run_for_single_byte` **(Compute Cores)** (Impact: 8.0)
  * `cmp_from_end` **(Compute Cores)** (Impact: 7.5)
  * `static_u8_pair_table` **(Compute Cores)** (Impact: 6.7)
  * `static_u16_table_from_indexable` **(Many-Argument Workhorses)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 449 instances
* *State Mutation (weighted view):* 1386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 305`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 488`
* *Architecture:* File & Network I/O `io: 225`, Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.196
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` json, os.path, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/tz/system/mod.rs` (RUST) | Magnitude: 54.82 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Documentation Blocks (doc: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 15)
- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/unwinder/arch/x86.rs` (RUST) | Magnitude: 30.24 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 10), Branches & Conditionals (branch: 6)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/tz/offset.rs` (RUST) | Magnitude: 319.84 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Documentation Blocks (doc: 1306), Space Indentation (indent_spaces: 546), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Calls & Signatures With Arguments (args: 81)
- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/unwinder/arch/x86_64.rs` (RUST) | Magnitude: 30.02 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 10), Branches & Conditionals (branch: 6)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/error/timestamp.rs` (RUST) | Magnitude: 10.88 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `orjson-3.11.8/include/cargo/bytecount-0.6.9/src/simd/generic.rs` (RUST) | Magnitude: 101.44 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 16)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/util/cache.rs` (RUST) | Magnitude: 14.52 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Documentation Blocks (doc: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `orjson-3.11.8/include/cargo/quote-1.0.45/.github/workflows/ci.yml` (YAML) | Magnitude: 22.14 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 16), Function Declarations (func_start: 11)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/qurt/dlfcn.rs` (RUST) | Magnitude: 18.5 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 12), Global State (globals: 8)
- `orjson-3.11.8/include/cargo/itoa-1.0.18/.github/workflows/ci.yml` (YAML) | Magnitude: 31.1 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 19), Function Declarations (func_start: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `orjson-3.11.8/include/cargo/syn-2.0.117/benches/file.rs` (RUST) | Magnitude: 11.96 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Decorators, Annotations & Attributes (decorators: 10), Calls & Signatures With Arguments (args: 8)
- `orjson-3.11.8/include/cargo/syn-2.0.117/tests/test_token_trees.rs` (RUST) | Magnitude: 3.74 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Decorators, Annotations & Attributes (decorators: 4), Test Assertions (test: 3)
- `orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/build.rs` (RUST) | Magnitude: 72.88 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Branches & Conditionals (branch: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 22)
- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/unwinder/arch/riscv32.rs` (RUST) | Magnitude: 32.72 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Decorators, Annotations & Attributes (decorators: 10), Public / Exported Surface (api: 8)
- `orjson-3.11.8/include/cargo/portable-atomic-util-0.2.6/tests/arc.rs` (RUST) | Magnitude: 200.68 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 586), Structural Keywords (return/def/void/export) (structural_boundaries: 220), Test Assertions (test: 196), Variable Declarations (core_var_decl: 117)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/arch.rs` (RUST) | Magnitude: 41.28 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Public / Exported Surface (api: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 17)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/qurt/errno.rs` (RUST) | Magnitude: 143.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 137), Global State (globals: 134), Immutability (const/readonly/final) (immutability_locks: 134), Variable Declarations (core_var_decl: 134)
- `orjson-3.11.8/include/cargo/syn-2.0.117/tests/test_grouping.rs` (RUST) | Magnitude: 3.06 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Decorators, Annotations & Attributes (decorators: 3), Test Assertions (test: 2)
- `orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/src/context.rs` (RUST) | Magnitude: 34.8 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Space Indentation (indent_spaces: 19), Public / Exported Surface (api: 15)
- `orjson-3.11.8/include/cargo/itoap-1.0.1/src/lib.rs` (RUST) | Magnitude: 82.78 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Documentation Blocks (doc: 85), Decorators, Annotations & Attributes (decorators: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `orjson-3.11.8/test/test_escape.py` (PYTHON) | Magnitude: 64.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 61), Space Indentation (indent_spaces: 33), Calls & Signatures With Arguments (args: 30), Function Declarations (func_start: 30)
- `orjson-3.11.8/test/test_canonical.py` (PYTHON) | Magnitude: 9.42 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `orjson-3.11.8/build.rs` (RUST) | Magnitude: 19.32 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Print / Console Output (debug_prints: 30), Branches & Conditionals (branch: 9), Decorators, Annotations & Attributes (decorators: 5)
- `orjson-3.11.8/include/cargo/syn-2.0.117/src/precedence.rs` (RUST) | Magnitude: 38.02 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Calls & Signatures With Arguments (args: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Decorators, Annotations & Attributes (decorators: 14)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/imp/atomic64/riscv32.rs` (RUST) | Magnitude: 181.68 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 441), Variable Declarations (core_var_decl: 79), Pointers & Addressing (pointers: 76), snake_case Names (design_snake_case: 74)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `orjson-3.11.8/include/cargo/memchr-2.8.0/src/memmem/searcher.rs` (RUST) | Magnitude: 277.9 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 514), Documentation Blocks (doc: 330), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Branches & Conditionals (branch: 77)
- `orjson-3.11.8/include/cargo/memchr-2.8.0/src/arch/x86_64/memchr.rs` (RUST) | Magnitude: 55.14 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Documentation Blocks (doc: 85), Pointers & Addressing (pointers: 73), Decorators, Annotations & Attributes (decorators: 14)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/imp/atomic128/macros.rs` (RUST) | Magnitude: 113.34 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 276), Decorators, Annotations & Attributes (decorators: 83), Calls & Signatures With Arguments (args: 45), Pointers & Addressing (pointers: 44)
- `orjson-3.11.8/include/cargo/serde_json-1.0.149/src/lexical/bhcomp.rs` (RUST) | Magnitude: 89.32 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 32)
- `orjson-3.11.8/include/cargo/serde_json-1.0.149/src/lexical/exponent.rs` (RUST) | Magnitude: 20.3 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Branches & Conditionals (branch: 6), Documentation Blocks (doc: 5), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/netbsd/sys/mod.rs` (RUST) | Magnitude: 20.64 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Private Scope (private/static/_name) (encapsulation: 7), Documentation Blocks (doc: 3)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/linux_like/linux/musl/b64/mod.rs` (RUST) | Magnitude: 54.52 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Public / Exported Surface (api: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 16)
- `orjson-3.11.8/src/serialize/per_type/mod.rs` (RUST) | Magnitude: 29.56 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Public / Exported Surface (api: 14), Imports & Includes (import: 14), Private Scope (private/static/_name) (encapsulation: 14)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/error/tz/mod.rs` (RUST) | Magnitude: 22.16 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Private Scope (private/static/_name) (encapsulation: 8)
- `orjson-3.11.8/src/serialize/mod.rs` (RUST) | Magnitude: 19.22 | Delta: **0.17** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 4), Private Scope (private/static/_name) (encapsulation: 4), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `orjson-3.11.8/test/test_issue331.py` (PYTHON) | Magnitude: 51.1 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 340), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 28), Time & Date Logic (time_date_logic: 20)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/imp/mod.rs` (RUST) | Magnitude: 46.54 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 474), Variable Declarations (core_var_decl: 97), snake_case Names (design_snake_case: 97), Decorators, Annotations & Attributes (decorators: 54)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/gen/utils.rs` (RUST) | Magnitude: 22.56 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 58), Decorators, Annotations & Attributes (decorators: 14)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/musl/mod.rs` (RUST) | Magnitude: 23.34 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 9), Public / Exported Surface (api: 8), Private Scope (private/static/_name) (encapsulation: 8)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/linux_uapi/linux/mod.rs` (RUST) | Magnitude: 17.6 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 5), Private Scope (private/static/_name) (encapsulation: 5), Documentation Blocks (doc: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `orjson-3.11.8/include/cargo/simdutf8-0.1.5/src/implementation/algorithm.rs` (RUST) | Magnitude: 199.28 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 498), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Bitwise Operations (bitwise_ops: 62), Decorators, Annotations & Attributes (decorators: 58)
- `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/src/single_byte.rs` (RUST) | Magnitude: 290.22 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 560), Structural Keywords (return/def/void/export) (structural_boundaries: 109), Branches & Conditionals (branch: 71), Variable Declarations (core_var_decl: 45)
- `orjson-3.11.8/include/cargo/encoding_rs-0.8.35/src/ascii.rs` (RUST) | Magnitude: 393.3 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1220), Structural Keywords (return/def/void/export) (structural_boundaries: 256), Branches & Conditionals (branch: 240), Bitwise Operations (bitwise_ops: 218)
- `orjson-3.11.8/include/cargo/libc-0.2.183/build.rs` (RUST) | Magnitude: 86.76 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Branches & Conditionals (branch: 48), Variable Declarations (core_var_decl: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `orjson-3.11.8/src/serialize/writer/json.rs` (RUST) | Magnitude: 196.0 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 447), Generics & Type Parameters (generics: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Calls & Signatures With Arguments (args: 71)
- `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read/rnglists.rs` (RUST) | Magnitude: 312.3 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 681), Structural Keywords (return/def/void/export) (structural_boundaries: 173), Documentation Blocks (doc: 147), Variable Declarations (core_var_decl: 138)
- `orjson-3.11.8/include/cargo/syn-2.0.117/tests/test_visibility.rs` (RUST) | Magnitude: 23.96 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Decorators, Annotations & Attributes (decorators: 15), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/tz/db/concatenated/enabled.rs` (RUST) | Magnitude: 168.62 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 355), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Documentation Blocks (doc: 95), Variable Declarations (core_var_decl: 59)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/tests/mod.rs` (RUST) | Magnitude: 77.62 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 340), Test Assertions (test: 89), Decorators, Annotations & Attributes (decorators: 50), Variable Declarations (core_var_decl: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `orjson-3.11.8/include/cargo/serde-1.0.228/build.rs` (RUST) | Magnitude: 14.58 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Print / Console Output (debug_prints: 15), Branches & Conditionals (branch: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/mod.rs` -> **Severity: 2.242** (Bridge: 0.0297 * Flux: 75.3875%)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/span.rs` -> **Severity: 1.347** (Bridge: 0.0188 * Flux: 71.7077%)
- `orjson-3.11.8/include/cargo/serde_json-1.0.149/src/de.rs` -> **Severity: 1.272** (Bridge: 0.0205 * Flux: 61.9426%)
- `orjson-3.11.8/include/cargo/no-panic-0.1.36/src/lib.rs` -> **Severity: 0.929** (Bridge: 0.0109 * Flux: 85.2331%)
- `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs` -> **Severity: 0.798** (Bridge: 0.0081 * Flux: 98.3414%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/utils.rs` -> **Severity: 8.06** (Embedded: 0.1467 * Error Risk: 54.947%)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/unix/mod.rs` -> **Severity: 5.977** (Embedded: 0.1079 * Error Risk: 55.3867%)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/lib.rs` -> **Severity: 5.963** (Embedded: 0.1096 * Error Risk: 54.4266%)
- `orjson-3.11.8/include/cargo/gimli-0.32.3/src/constants.rs` -> **Severity: 5.74** (Embedded: 0.1189 * Error Risk: 48.2908%)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/imp/core_atomic.rs` -> **Severity: 5.641** (Embedded: 0.1119 * Error Risk: 50.4115%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/utils.rs` -> **Severity: 1722.479** (Blast Radius: 17.963 * Doc Risk: 95.8904%)
- `orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/src/object.rs` -> **Severity: 1482.41** (Blast Radius: 15.03 * Doc Risk: 98.6301%)
- `orjson-3.11.8/include/cargo/portable-atomic-1.13.1/src/imp/core_atomic.rs` -> **Severity: 889.7** (Blast Radius: 8.897 * Doc Risk: 100.0%)
- `orjson-3.11.8/include/cargo/libc-0.2.183/src/new/qurt/mod.rs` -> **Severity: 816.8** (Blast Radius: 8.168 * Doc Risk: 100.0%)
- `orjson-3.11.8/include/cargo/jiff-0.2.23/src/error/mod.rs` -> **Severity: 605.479** (Blast Radius: 11.383 * Doc Risk: 53.1915%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 365 literal sites + 30 sites through wrappers = 395
- **`panics_and_aborts`:** 688 literal sites + 32 sites through wrappers = 720

- `panic_advance` (function, panics_and_aborts, primitive): 17 call sites in 2 files -- `orjson-3.11.8/include/cargo/bytes-1.11.1/src/lib.rs`
- `set_cfg` (function, debug_prints, primitive): 16 call sites in 1 files -- `orjson-3.11.8/include/cargo/libc-0.2.183/build.rs`
- `fail` (function, debug_prints, primitive): 6 call sites in 1 files -- `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs`
- `fail` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `orjson-3.11.8/include/cargo/cc-1.2.58/src/lib.rs`
- `panic_does_not_fit` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `orjson-3.11.8/include/cargo/bytes-1.11.1/src/lib.rs`
- `not_supported` (function, debug_prints, primitive): 3 call sites in 1 files -- `orjson-3.11.8/build.rs`
- `not_supported` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `orjson-3.11.8/build.rs`
- `foreign_exception` (function, debug_prints, primitive): 2 call sites in 1 files -- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/panic_handler.rs`
- `cargo_env_var` (function, debug_prints, primitive): 1 call sites in 1 files -- `orjson-3.11.8/include/cargo/zmij-1.0.21/build.rs`
- `cargo_env_var` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `orjson-3.11.8/include/cargo/zmij-1.0.21/build.rs`
- `drop_panic` (function, debug_prints, primitive): 1 call sites in 1 files -- `orjson-3.11.8/include/cargo/unwinding-0.2.8/src/panic_handler.rs`
- `print_config_and_exit` (function, debug_prints, primitive): 1 call sites in 1 files -- `orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/build.rs`
*(+1 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 64380 call pairs -- scoped 38.8%, unique 0.0%, ambiguous 20.5%, external 40.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 62235 | 38.8% | 0.0% | 21.2% | 40.0% |
| python | 2133 | 38.8% | 0.0% | 0.0% | 61.2% |
| shell | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 999 source files by call graph, 0 headers by include count, 535 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `orjson-3.11.8/include/cargo/gimli-0.32.3/src/read/cfi.rs` | 125 | 454 | 326 |
| `orjson-3.11.8/include/cargo/find-msvc-tools-0.1.9/src/com.rs` | 81 (+1 possible) | 244 | 376 |
| `orjson-3.11.8/include/cargo/syn-2.0.117/src/punctuated.rs` | 63 (+16 possible) | 174 | 178 |
| `orjson-3.11.8/include/cargo/jiff-0.2.23/src/fmt/mod.rs` | 46 (+6 possible) | 99 | 101 |
| `orjson-3.11.8/include/cargo/pyo3-ffi-0.28.2/src/object.rs` | 43 (+2 possible) | 94 | 106 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| proc_macro2 | 81 | 276 | 0 |
| quote | 69 | 103 | 0 |
| syn | 46 | 217 | 0 |
| pytest | 23 | 23 | 0 |
| serde_json | 17 | 37 | 0 |
| gimli | 16 | 62 | 0 |
| test_assembler | 13 | 43 | 0 |
| once_cell | 11 | 17 | 0 |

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
