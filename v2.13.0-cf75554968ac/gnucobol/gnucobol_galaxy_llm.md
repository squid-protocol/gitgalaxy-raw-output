# ARCHITECTURAL_BRIEF: gnucobol
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/paulsmith/gnucobol.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 217 analyzed artifact(s), 213388 LOC.
- **Load-bearing artifact:** `build_windows/config.h.in` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `libcob/common.c` -- pulls in 48 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `cobc/typeck.c` at magnitude 12388.6 (structural weight, not risk).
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
| Total Artifacts | 382 |
| Analyzed Artifacts (Scanned) | 217 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 165 |
| Total LOC | 213388 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 56.8% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.511 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3943 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2133 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| M4 | 80 | 83966 | 36.9% |
| C | 49 | 101307 | 22.6% |
| PLAINTEXT | 38 | 0 | 17.5% |
| SHELL | 12 | 1317 | 5.5% |
| MAKEFILE | 10 | 1654 | 4.6% |
| COBOL | 8 | 1309 | 3.7% |
| BATCH | 6 | 1091 | 2.8% |
| YACC | 4 | 20590 | 1.8% |
| MARKDOWN | 3 | 0 | 1.4% |
| PERL | 3 | 547 | 1.4% |
| POWERSHELL | 1 | 5 | 0.5% |
| CPP | 1 | 217 | 0.5% |
| PHP | 1 | 44 | 0.5% |
| LIVECODE | 1 | 1341 | 0.5% |

## 4.1 SOURCE ENCODINGS
> 3 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 214 |
| cp1252 | cp1252-fallback | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 31%, Data / Markup / Trivial 22%, Large Core Modules 21%, Large Core Modules (3) 10%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 176 | 81.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 41 | 18.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 165*

**Composition by Extension & Reason:**
- `.vcxproj`: 24x Excluded (Unsupported Extension: '.vcxproj')
- `.filters`: 24x Excluded (Unsupported Extension: '.filters')
- `.conf`: 19x Excluded (Unsupported Extension: '.conf')
- `.user`: 14x Excluded (Unsupported Extension: '.user')
- `.am`: 10x Excluded (Unsupported Extension: '.am')
- `.words`: 10x Excluded (Unsupported Extension: '.words')
- `no_extension`: 6x Unsupported Format (.undeterminable), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sln`: 8x Excluded (Unsupported Extension: '.sln')
- `.po`: 8x Excluded (Unsupported Extension: '.po')
- `.vcproj`: 6x Excluded (Unsupported Extension: '.vcproj')
- `.cpj`: 4x Excluded (Unsupported Extension: '.cpj')
- `.rc`: 4x Excluded (Unsupported Extension: '.rc')
- `.in`: 2x Unsupported Format (.undeterminable), 1x Zero-Density Threshold (LOC: 126, Signals: 0)
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.texi`: 2x Excluded (Unsupported Extension: '.texi')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.2 | 20.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.0 | 28.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 23.3 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1832 | 45 | 19 | `libcob/fileio.c` |
| cleanup | 1265 | 57 | 12 | `tests/testsuite.src/run_misc.at` |
| guards | 6112 | 56 | 82 | `cobc/cobc.c` |
| danger | 1726 | 67 | 20 | `cobc/cobc.c` |
| concurrency | 21 | 10 | 0 | `build_aux/mkinstalldirs` |
| connectivity | 2653 | 82 | 16 | `libcob/common.h` |
| io | 417 | 49 | 4 | `libcob/fileio.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 127 | 7 | 0 | `tests/testsuite.src/numeric-dump.cob` |
| time | 55 | 13 | 0 | `libcob/common.c` |
| serialization | 4 | 1 | 0 | `po/Makefile.in.in` |
| regex | 42 | 10 | 0 | `build_aux/create_mingw_bindist.sh` |
| events | 328 | 17 | 0 | `configure.ac` |
| tests | 6506 | 38 | 48 | `tests/testsuite.src/run_misc.at` |
| docs | 24 | 10 | 0 | `bin/cobcrun.c` |
| debt | 1444 | 85 | 17 | `libcob/common.c` |
| mutation | 35559 | 129 | 500 | `cobc/parser.y` |
| dead_code | 877 | 77 | 6 | `cobc/typeck.c` |
| credential | 33 | 9 | 0 | `build_windows/set_env_vs_dist.bat` |
| threat | 4 | 1 | 0 | `libcob/fileio.c` |
| ml_ai | 108 | 15 | 0 | `m4/libtool.m4` |
| ui | 5 | 4 | 0 | `ABOUT-NLS` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `libcob/fileio.c` (Hits: 67)
- `cobc/cobc.c` (Hits: 50)
- `doc/cobcinfo.sh` (Hits: 43)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.h.in** (`build_windows/config.h.in`) — 33 inbound connections
2. **common.c** (`libcob/common.c`) — 24 inbound connections
3. **cobc.h** (`cobc/cobc.h`) — 16 inbound connections
4. **tree.h** (`cobc/tree.h`) — 15 inbound connections
5. **libcob.h** (`libcob.h`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **common.c** (`libcob/common.c`) — 48 outbound dependencies
2. **cobc.c** (`cobc/cobc.c`) — 34 outbound dependencies
3. **testsuite.at** (`tests/testsuite.at`) — 34 outbound dependencies
4. **screenio.c** (`libcob/screenio.c`) — 21 outbound dependencies
5. **call.c** (`libcob/call.c`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `output_long_integer` **(Many-Argument Workhorses)** (@ `cobc/codegen.c`) -> Impact: **1056.2** | LOC: 2429
- `cob_gettmpdir` **(Compute Cores)** (@ `libcob/common.c`) -> Impact: **731.0** | LOC: 2399
- `cob_set_file_format` **(Many-Argument Workhorses)** (@ `libcob/fileio.c`) -> Impact: **631.1** | LOC: 592
  * *Intent:* /* * Set file format based on IO_filename options */
- `field_accept` **(Many-Argument Workhorses)** (@ `libcob/screenio.c`) -> Impact: **617.9** | LOC: 684
- `cob_decimal_set_display` **(Many-Argument Workhorses)** (@ `libcob/numeric.c`) -> Impact: **520.4** | LOC: 1470
  * *Intent:* /* DISPLAY */
- `cb_build_intrinsic` **(Many-Argument Workhorses)** (@ `cobc/tree.c`) -> Impact: **507.2** | LOC: 485
- `output_internal_function` **(Many-Argument Workhorses)** (@ `cobc/codegen.c`) -> Impact: **503.4** | LOC: 1200
- `cb_build_binary_op` **(Many-Argument Workhorses)** (@ `cobc/tree.c`) -> Impact: **442.4** | LOC: 487
  * *Intent:* /* Expression */
- `process_command_line` **(Many-Argument Workhorses)** (@ `cobc/cobc.c`) -> Impact: **408.9** | LOC: 973
  * *Intent:* /* process command line options */
- `output_call` **(Compute Cores)** (@ `cobc/codegen.c`) -> Impact: **368.9** | LOC: 703

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cobc` | 24 | 65014.52 | 41.05% | 14.53% |
| `libcob` | 31 | 56152.92 | 52.52% | 12.46% |
| `tests/testsuite.src` | 38 | 2185.66 | 0.73% | 0.0% |
| `m4` | 40 | 1706.14 | 2.07% | 46.24% |
| `bin` | 4 | 1058.78 | 32.65% | 10.56% |
| `build_aux` | 8 | 724.52 | 47.02% | 3.97% |
| `__monolith__` | 15 | 623.8 | 4.62% | 1.36% |
| `tests/cobol85` | 21 | 599.12 | 5.67% | 0.0% |
| `doc` | 2 | 182.4 | 19.41% | 5.89% |
| `po` | 5 | 178.4 | 4.77% | 19.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `m4/ltsugar.m4` -> **100.0%** Exposure
- `m4/extern-inline.m4` -> **99.9999%** Exposure
- `m4/longlong.m4` -> **99.9985%** Exposure
- `m4/wint_t.m4` -> **99.9925%** Exposure
- `m4/ltoptions.m4` -> **99.6986%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `build_aux/compile` -> **100.0%** Exposure
- `build_aux/ylwrap` -> **100.0%** Exposure
- `bin/gcdiff.c` -> **100.0%** Exposure
- `cobc/cobc.c` -> **100.0%** Exposure
- `cobc/config.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cobc/typeck.c` -> **146** Orphaned Functions | **0** Duplicates
- `libcob/common.c` -> **115** Orphaned Functions | **0** Duplicates
- `libcob/intrinsic.c` -> **112** Orphaned Functions | **0** Duplicates
- `libcob/fileio.c` -> **47** Orphaned Functions | **0** Duplicates
- `libcob/call.c` -> **34** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `524` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `cobc/typeck.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.155)
- **Top Global Matches:** file_cluster_6: 5.155, file_cluster_4: 11.126, file_cluster_8: 13.627
- **Magnitude:** 12388.6 | **LOC:** 13270 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 5.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.0%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 98.622% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cb_emit_call` **(Many-Argument Workhorses)** (Impact: 305.9)
  * `validate_move_from_num_lit` **(Many-Argument Workhorses)** (Impact: 250.9)
  * `cb_build_identifier` **(Many-Argument Workhorses)** (Impact: 206.3)
  * `cb_build_move_literal` **(Many-Argument Workhorses)** (Impact: 166.8)
  * `cb_validate_program_environment` **(Compute Cores)** (Impact: 158.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1592 instances
* *State Mutation (weighted view):* 4904
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2628`, Structural Keywords (return/def/void/export) `structural_boundaries: 1678`, Calls & Signatures With Arguments `args: 777`, Function Declarations `func_start: 327`, Class / Struct Declarations `class_start: 177`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 1720`, TODO / Stub Markers `planned_debt: 50`, FIXME / HACK Markers `fragile_debt: 19`, Unreferenced Definitions `unreferenced_by_name: 146`
* *Architecture:* Public / Exported Surface `api: 167`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 181`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.501
  * `Betweenness (structural):` 0.000975 | `Closeness (structural):` 0.036916
  * `Imports (Out-Degree: 13):` cobc.h, config.h, ctype.h, system.def, limits.h, locale.h, stddef.h, stdio.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `cobc/parser.y` (YACC | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.608)
- **Top Global Matches:** file_cluster_15: 9.608, file_cluster_4: 9.867, file_cluster_16: 10.038
- **Magnitude:** 11927.04 | **LOC:** 18380 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.2%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `usage` **(Many-Argument Workhorses)** (Impact: 91.3)
  * `screen_option` **(Compute Cores)** (Impact: 88.8)
  * `statement` **(I/O & Config Routines)** (Impact: 71.4)
  * `accp_attr` **(I/O & Config Routines)** (Impact: 67.0)
  * `accept_body` **(Compute Cores)** (Impact: 57.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1818 instances
* *State Mutation (weighted view):* 5818
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3457`, Structural Keywords (return/def/void/export) `structural_boundaries: 1166`, Calls & Signatures With Arguments `args: 2397`, Function Declarations `func_start: 1148`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2182`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 41`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Immutability (const/readonly/final) `immutability_locks: 115`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` cobc.h, config.h, stdlib.h, string.h, tree.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cobc/codegen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.543)
- **Top Global Matches:** file_cluster_6: 9.543, file_cluster_8: 10.65, file_cluster_4: 16.873
- **Magnitude:** 11807.86 | **LOC:** 12938 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 4.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 99.0521% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output_long_integer` **(Many-Argument Workhorses)** (Impact: 1056.2)
  * `output_internal_function` **(Many-Argument Workhorses)** (Impact: 503.4)
  * `output_call` **(Compute Cores)** (Impact: 368.9)
  * `output_stmt` **(Compute Cores)** (Impact: 330.9)
  * `output_param` **(Many-Argument Workhorses)** (Impact: 231.3)
    * *Intent:* /* Parameter */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1454 instances
* *State Mutation (weighted view):* 4476
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2739`, Structural Keywords (return/def/void/export) `structural_boundaries: 1233`, Calls & Signatures With Arguments `args: 446`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 210`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 1568`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 17`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 162`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.22
  * `Betweenness (structural):` 0.000615 | `Closeness (structural):` 0.033706
  * `Imports (Out-Degree: 12):` cobc.h, config.h, ctype.h, system.def, limits.h, stdarg.h, stddef.h, stdio.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `libcob/fileio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_8: 7.869, file_cluster_6: 12.733, file_cluster_4: 21.064
- **Magnitude:** 9228.24 | **LOC:** 7364 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 6.936; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_set_file_format` **(Many-Argument Workhorses)** (Impact: 631.1)
    * *Intent:* /* * Set file format based on IO_filename options */
  * `cob_file_open` **(Many-Argument Workhorses)** (Impact: 201.7)
  * `cob_fd_file_open` **(Many-Argument Workhorses)** (Impact: 180.8)
    * *Intent:* /* * Open (record) Sequential and Relative files * with just an 'fd' (No FILE *) */
  * `cob_file_save_status` **(Many-Argument Workhorses)** (Impact: 150.3)
  * `lineseq_write` **(Many-Argument Workhorses)** (Impact: 122.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 1528 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *State Mutation (weighted view):* 4676
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1619`, Structural Keywords (return/def/void/export) `structural_boundaries: 783`, Calls & Signatures With Arguments `args: 209`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 127`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 1620`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* File & Network I/O `io: 67`, Public / Exported Surface `api: 70`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 121`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.936
  * `Betweenness (structural):` 0.00698 | `Closeness (structural):` 0.077928
  * `Imports (Out-Degree: 15):` defaults.h, dlfcn.h, fileio.h, signal.h, wait.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `libcob/common.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.079)
- **Top Global Matches:** file_cluster_6: 8.079, file_cluster_4: 11.973, file_cluster_8: 15.921
- **Magnitude:** 8737.0 | **LOC:** 8748 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **48**; blast radius 23.098; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 99.4413% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_gettmpdir` **(Compute Cores)** (Impact: 731.0)
  * `cob_correct_numeric` **(Compute Cores)** (Impact: 156.6)
  * `get_config_val` **(Many-Argument Workhorses)** (Impact: 151.7)
    * *Intent:* /* Return setting value as a 'string' */
  * `check_current_date` **(I/O & Config Routines)** (Impact: 150.0)
  * `cb_config_entry` **(Many-Argument Workhorses)** (Impact: 145.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1304 instances
* *State Mutation (weighted view):* 4076
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1544`, Structural Keywords (return/def/void/export) `structural_boundaries: 962`, Calls & Signatures With Arguments `args: 512`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 58`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 95`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 1468`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 115`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 156`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 224`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.098
  * `Betweenness (structural):` 0.015359 | `Closeness (structural):` 0.127382
  * `Imports (Out-Degree: 19):` cJSON.h, cJSON.h, coblocal.h, config.h, ctype.h, curses.h, db.h, defaults.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `cobc/tree.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.163)
- **Top Global Matches:** file_cluster_6: 6.163, file_cluster_4: 7.625, file_cluster_16: 15.962
- **Magnitude:** 7348.1 | **LOC:** 6804 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **10**; blast radius 8.207; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cb_build_intrinsic` **(Many-Argument Workhorses)** (Impact: 507.2)
  * `cb_build_binary_op` **(Many-Argument Workhorses)** (Impact: 442.4)
    * *Intent:* /* Expression */
  * `compare_field_literal` **(Many-Argument Workhorses)** (Impact: 321.5)
    * *Intent:* /* Check if comparing field to literal is always TRUE or FALSE */
  * `cb_build_picture` **(Compute Cores)** (Impact: 196.7)
  * `finalize_report` **(Many-Argument Workhorses)** (Impact: 156.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1003 instances
* *State Mutation (weighted view):* 3248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1423`, Structural Keywords (return/def/void/export) `structural_boundaries: 898`, Calls & Signatures With Arguments `args: 301`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 157`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 1242`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 172`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Immutability (const/readonly/final) `immutability_locks: 236`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.207
  * `Betweenness (structural):` 0.000584 | `Closeness (structural):` 0.045602
  * `Imports (Out-Degree: 9):` cobc.h, config.h, ctype.h, limits.h, parser.h, stddef.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `cobc/cobc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.579)
- **Top Global Matches:** file_cluster_6: 8.579, file_cluster_4: 12.258, file_cluster_8: 16.477
- **Magnitude:** 7256.08 | **LOC:** 8434 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **34**; blast radius 10.623; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 99.5215% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_command_line` **(Many-Argument Workhorses)** (Impact: 408.9)
    * *Intent:* /* process command line options */
  * `print_replace_text` **(Many-Argument Workhorses)** (Impact: 156.4)
    * *Intent:* /* TODO: Modularise! */
  * `main` **(Many-Argument Workhorses)** (Impact: 109.1)
    * *Intent:* /* Main function */
  * `process_filename` **(Compute Cores)** (Impact: 105.3)
    * *Intent:* is to be processed, otherwise NULL */
  * `process` **(Compute Cores)** (Impact: 94.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 1224 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 3806
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1365`, Structural Keywords (return/def/void/export) `structural_boundaries: 734`, Calls & Signatures With Arguments `args: 350`, Function Declarations `func_start: 155`, Class / Struct Declarations `class_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 244`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 1358`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 46`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 184`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.623
  * `Betweenness (structural):` 0.006225 | `Closeness (structural):` 0.059633
  * `Imports (Out-Degree: 20):` cobc.h, config.def, config.h, ctype.h, db.h, defaults.h, direct.h, fcntl.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `libcob/intrinsic.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.64)
- **Top Global Matches:** file_cluster_4: 7.64, file_cluster_16: 8.758, file_cluster_15: 9.733
- **Magnitude:** 4882.76 | **LOC:** 6809 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 7.491; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 98.9899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_check_numval` **(Many-Argument Workhorses)** (Impact: 230.2)
    * *Intent:* /* TEST-NUMVAL implementation */ /* Validate NUMVAL / NUMVAL-C item */ /* [spaces][+|-][spaces]{digi...
  * `cob_check_numval_f` **(Compute Cores)** (Impact: 93.1)
    * *Intent:* /* Validate NUMVAL-F item */ /* sp = spaces */ /* [sp][+|-][sp]{digits[.[digits]]|.digits}[sp][E[sp]...
  * `cob_intr_locale_date` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `numval` **(Many-Argument Workhorses)** (Impact: 52.4)
  * `cob_intr_numval_f` **(Compute Cores)** (Impact: 51.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 771 instances
* *State Mutation (weighted view):* 2392
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 770`, Structural Keywords (return/def/void/export) `structural_boundaries: 577`, Calls & Signatures With Arguments `args: 354`, Function Declarations `func_start: 233`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 850`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 112`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 124`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 281`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.491
  * `Betweenness (structural):` 0.000454 | `Closeness (structural):` 0.083846
  * `Imports (Out-Degree: 7):` coblocal.h, config.h, ctype.h, errno.h, gmp.h, langinfo.h, libcob.h, locale.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `libcob/fsqlxfd.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.79)
- **Top Global Matches:** file_cluster_8: 12.79, file_cluster_3: 15.708, file_cluster_6: 24.017
- **Magnitude:** 4354.5 | **LOC:** 2449 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 6.647; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.0%), Complexity Load (formerly Cognitive Load) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_sql_stmt` **(Many-Argument Workhorses)** (Impact: 323.1)
    * *Intent:* /* * Build SQL Statement and return as malloced string */
  * `cob_load_xfd` **(Many-Argument Workhorses)** (Impact: 222.0)
    * *Intent:* /* * Read the 'file.xd' and create table of fields, etc * 'indsize' is the size of the SQL Indicator...
  * `convert_to_date` **(Many-Argument Workhorses)** (Impact: 214.8)
    * *Intent:* */
  * `convert_from_date` **(Many-Argument Workhorses)** (Impact: 108.9)
    * *Intent:* */
  * `cob_xfd_to_ddl` **(Many-Argument Workhorses)** (Impact: 95.8)
    * *Intent:* /* * Create DDL from XFD */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 767 instances
* *State Mutation (weighted view):* 2336
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 673`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 115`, State Mutation `state_mutation: 802`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 20`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.647
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.044455
  * `Imports (Out-Degree: 4):` defaults.h, fileio.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cobc/field.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.534)
- **Top Global Matches:** file_cluster_8: 8.534, file_cluster_6: 9.044, file_cluster_4: 17.275
- **Magnitude:** 3483.98 | **LOC:** 3249 | **CtrlFlow:** 37.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 5.329; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_size` **(Compute Cores)** (Impact: 249.6)
  * `cb_build_field_tree` **(Many-Argument Workhorses)** (Impact: 196.9)
  * `compute_binary_size` **(Compute Cores)** (Impact: 171.5)
  * `validate_pic` **(Compute Cores)** (Impact: 142.1)
  * `cb_evaluate_expr` **(Many-Argument Workhorses)** (Impact: 87.7)
    * *Intent:* /* Evaluate expression and store as new Numeric Literal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 495 instances
* *State Mutation (weighted view):* 1504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 809`, Structural Keywords (return/def/void/export) `structural_boundaries: 422`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 514`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 94`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.329
  * `Betweenness (structural):` 0.000166 | `Closeness (structural):` 0.036916
  * `Imports (Out-Degree: 8):` cobc.h, config.h, ctype.h, limits.h, stddef.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `libcob/screenio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.262)
- **Top Global Matches:** file_cluster_4: 5.262, file_cluster_6: 10.201, file_cluster_16: 11.137
- **Magnitude:** 3412.4 | **LOC:** 3613 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 4.73; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `field_accept` **(Many-Argument Workhorses)** (Impact: 617.9)
  * `cob_screen_get_all` **(Many-Argument Workhorses)** (Impact: 223.9)
  * `cob_convert_key` **(Many-Argument Workhorses)** (Impact: 77.3)
  * `mouse_to_exception_code` **(Compute Cores)** (Impact: 74.8)
  * `field_display` **(Many-Argument Workhorses)** (Impact: 64.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 489 instances
* *State Mutation (weighted view):* 1514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 656`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 536`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 33`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.73
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.075271
  * `Imports (Out-Degree: 8):` coblocal.h, config.h, ctype.h, curses.h, errno.h, io.h, libcob.h, limits.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `libcob/move.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.136)
- **Top Global Matches:** file_cluster_6: 5.136, file_cluster_4: 10.257, file_cluster_8: 14.733
- **Magnitude:** 3152.7 | **LOC:** 2540 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 14.384; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_move_display_to_edited` **(Many-Argument Workhorses)** (Impact: 279.7)
    * *Intent:* /* Edited */
  * `cob_move` **(Many-Argument Workhorses)** (Impact: 269.6)
  * `cob_get_s64_pic9` **(Compute Cores)** (Impact: 65.0)
  * `cob_alloc_move` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* /* * Allocate storage as required and move data to dst field * The storage for these LINKAGE fields ...
  * `cob_move_edited_to_display` **(Many-Argument Workhorses)** (Impact: 61.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 519 instances
* *State Mutation (weighted view):* 1579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 665`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 541`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.384
  * `Betweenness (structural):` 0.000356 | `Closeness (structural):` 0.090738
  * `Imports (Out-Degree: 6):` coblocal.h, config.h, ctype.h, errno.h, libcob.h, locale.h, math.h, stddef.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `libcob/numeric.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.356)
- **Top Global Matches:** file_cluster_4: 6.356, file_cluster_6: 8.252, file_cluster_16: 13.734
- **Magnitude:** 2542.78 | **LOC:** 2689 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **14**; blast radius 9.72; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%)
- **Documentation Coverage:** 96.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_decimal_set_display` **(Many-Argument Workhorses)** (Impact: 520.4)
    * *Intent:* /* DISPLAY */
  * `cob_decimal_get_binary` **(Many-Argument Workhorses)** (Impact: 75.1)
  * `cob_decimal_do_round` **(Many-Argument Workhorses)** (Impact: 73.3)
  * `cob_decimal_get_field` **(Many-Argument Workhorses)** (Impact: 62.8)
  * `cob_cmp_packed` **(Many-Argument Workhorses)** (Impact: 41.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 322 instances
* *State Mutation (weighted view):* 982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 338`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.72
  * `Betweenness (structural):` 7.7e-05 | `Closeness (structural):` 0.081776
  * `Imports (Out-Degree: 6):` coblocal.h, config.h, ctype.h, errno.h, gmp.h, ieeefp.h, libcob.h, math.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `libcob/fbdb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.643)
- **Top Global Matches:** file_cluster_8: 6.643, file_cluster_6: 11.206, file_cluster_4: 19.794
- **Magnitude:** 2268.7 | **LOC:** 2009 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%), Guard Balance (formerly Safety Score) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ix_bdb_read_next` **(Many-Argument Workhorses)** (Impact: 217.7)
    * *Intent:* /* Sequential READ of the INDEXED file */
  * `ix_bdb_open` **(Many-Argument Workhorses)** (Impact: 193.6)
    * *Intent:* /* OPEN INDEXED file */
  * `ix_bdb_start_internal` **(Many-Argument Workhorses)** (Impact: 119.8)
  * `bdb_lock_record` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* /* Impose lock on record and table it */
  * `bdb_test_record_lock` **(Many-Argument Workhorses)** (Impact: 60.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 339 instances
* *State Mutation (weighted view):* 1051
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 417`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 373`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 33`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.535
  * `Betweenness (structural):` 0.00018 | `Closeness (structural):` 0.054743
  * `Imports (Out-Degree: 3):` db.h, fileio.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cobc/sqlxfdgen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.824)
- **Top Global Matches:** file_cluster_3: 11.824, file_cluster_8: 15.257, file_cluster_6: 27.432
- **Magnitude:** 2248.82 | **LOC:** 1440 | **CtrlFlow:** 38.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 4.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.7%), Complexity Load (formerly Cognitive Load) (82.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_redefines` **(Many-Argument Workhorses)** (Impact: 157.2)
  * `write_postfix` **(Many-Argument Workhorses)** (Impact: 121.8)
  * `cb_parse_xfd` **(Many-Argument Workhorses)** (Impact: 114.2)
  * `output_xfd_file` **(Compute Cores)** (Impact: 108.9)
    * *Intent:* /* Write out the DDL and XFD files */
  * `write_field` **(Many-Argument Workhorses)** (Impact: 83.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 392 instances
* *State Mutation (weighted view):* 1179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 443`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 395`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025841
  * `Imports (Out-Degree: 6):` cobc.h, config.h, ctype.h, limits.h, stdarg.h, stddef.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `libcob/fodbc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.3)
- **Top Global Matches:** file_cluster_6: 9.3, file_cluster_8: 9.956, file_cluster_4: 17.129
- **Magnitude:** 2185.76 | **LOC:** 1871 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 3.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `odbc_open` **(Many-Argument Workhorses)** (Impact: 139.1)
    * *Intent:* /* OPEN INDEXED file */
  * `chkSts` **(Many-Argument Workhorses)** (Impact: 138.2)
    * *Intent:* **************************************************/
  * `join_environment` **(Compute Cores)** (Impact: 114.6)
    * *Intent:* /* INDEXED */
  * `odbc_read_next` **(Many-Argument Workhorses)** (Impact: 84.7)
    * *Intent:* /* Sequential READ of the INDEXED file */
  * `getOdbcMsg` **(Many-Argument Workhorses)** (Impact: 67.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 366 instances
* *State Mutation (weighted view):* 1121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 386`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 389`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.535
  * `Betweenness (structural):` 0.00018 | `Closeness (structural):` 0.054294
  * `Imports (Out-Degree: 4):` fileio.h, sql.h, sqlca.h, sqlcli1.h, sqlext.h, sqludf.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libcob/fisam.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.158)
- **Top Global Matches:** file_cluster_8: 10.158, file_cluster_6: 19.581, file_cluster_3: 20.118
- **Magnitude:** 2042.36 | **LOC:** 1670 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 7.541; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isam_open` **(Many-Argument Workhorses)** (Impact: 239.8)
    * *Intent:* /* OPEN INDEXED file */
  * `isam_read_next` **(Many-Argument Workhorses)** (Impact: 211.2)
    * *Intent:* /* Sequential READ of the INDEXED file */
  * `isam_rewrite` **(Many-Argument Workhorses)** (Impact: 69.2)
    * *Intent:* /* REWRITE record to the INDEXED file */
  * `isam_read` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* /* Random READ of the INDEXED file */
  * `isam_start` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* /* START INDEXED file with positioning */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 344 instances
* *State Mutation (weighted view):* 1055
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 341`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 71`, State Mutation `state_mutation: 367`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.541
  * `Betweenness (structural):` 0.001839 | `Closeness (structural):` 0.059142
  * `Imports (Out-Degree: 3):` disam.h, fileio.h, isam.h, isconfig.h, vbisam.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `libcob/reportio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_6: 7.431, file_cluster_8: 8.901, file_cluster_4: 15.773
- **Magnitude:** 1944.28 | **LOC:** 1836 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 4.175; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_report_generate` **(Many-Argument Workhorses)** (Impact: 166.4)
    * *Intent:* /* * GENERATE report-line */
  * `reportDumpOneLine` **(Many-Argument Workhorses)** (Impact: 121.7)
  * `report_line` **(Many-Argument Workhorses)** (Impact: 110.8)
    * *Intent:* /* * GENERATE one report-line */
  * `dumpFlags` **(Many-Argument Workhorses)** (Impact: 78.7)
  * `cob_report_terminate` **(Many-Argument Workhorses)** (Impact: 65.7)
    * *Intent:* /* * TERMINATE report */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 297 instances
* *State Mutation (weighted view):* 910
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 375`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 316`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.175
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.074425
  * `Imports (Out-Degree: 7):` coblocal.h, config.h, ctype.h, errno.h, libcob.h, stddef.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libcob/foci.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.789)
- **Top Global Matches:** file_cluster_6: 8.789, file_cluster_8: 13.366, file_cluster_4: 14.993
- **Magnitude:** 1888.12 | **LOC:** 1664 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `oci_open` **(Many-Argument Workhorses)** (Impact: 134.1)
    * *Intent:* /* OPEN INDEXED file */
  * `chkSts` **(Many-Argument Workhorses)** (Impact: 102.2)
    * *Intent:* **************************************************/
  * `oci_read_next` **(Many-Argument Workhorses)** (Impact: 85.3)
    * *Intent:* /* Sequential READ of the INDEXED file */
  * `join_environment` **(Compute Cores)** (Impact: 74.0)
    * *Intent:* /* INDEXED */
  * `oci_setup_stmt` **(Many-Argument Workhorses)** (Impact: 55.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 323 instances
* *State Mutation (weighted view):* 991
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 345`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.535
  * `Betweenness (structural):` 0.00018 | `Closeness (structural):` 0.054294
  * `Imports (Out-Degree: 4):` fileio.h, oci.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libcob/call.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_4: 6.018, file_cluster_12: 10.118, file_cluster_16: 10.893
- **Magnitude:** 1772.72 | **LOC:** 2319 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **19**; blast radius 5.524; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Complexity Load (formerly Cognitive Load) (66.7%)
- **Documentation Coverage:** 98.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cob_resolve_internal` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `cob_init_call` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `do_cancel_module` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `cob_call_field` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `cob_encode_program_id` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 319 instances
* *State Mutation (weighted view):* 990
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 266`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 352`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 45`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 82`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.524
  * `Betweenness (structural):` 0.000734 | `Closeness (structural):` 0.080779
  * `Imports (Out-Degree: 9):` coblocal.h, config.h, ctype.h, defaults.h, dlfcn.h, errno.h, libcob.h, ltdl.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `libcob/fextfh.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.577)
- **Top Global Matches:** file_cluster_6: 6.577, file_cluster_8: 10.019, file_cluster_4: 14.652
- **Magnitude:** 1707.62 | **LOC:** 1336 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 3.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EXTFH` **(Many-Argument Workhorses)** (Impact: 225.5)
    * *Intent:* /* * EXTFH: maybe called by user own 'callfh' routine * to call normal fileio routine in fileio.c */...
  * `copy_fcd_to_file` **(Many-Argument Workhorses)** (Impact: 101.7)
    * *Intent:* /* * Copy 'FCD' to 'cob_file' based information */
  * `copy_file_to_fcd` **(Many-Argument Workhorses)** (Impact: 97.1)
    * *Intent:* /* * Copy 'cob_file' to FCD based information */
  * `update_fcd_to_file` **(Many-Argument Workhorses)** (Impact: 63.5)
    * *Intent:* /* * Update 'cob_file' from 'FCD' information */
  * `update_file_to_fcd` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* /* * Update FCD from cob_file */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 287 instances
* *State Mutation (weighted view):* 882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 308`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.535
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.054294
  * `Imports (Out-Degree: 4):` fileio.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cobc/pplex.l` (YACC | Tier 0)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_1: 6.652, file_cluster_3: 48.325, file_cluster_8: 70.108
- **Magnitude:** 1380.38 | **LOC:** 2165 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%), Complexity Load (formerly Cognitive Load) (72.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(I/O & Config Routines)** (Impact: 261.4)
  * `err_handling` **(I/O & Config Routines)** (Impact: 62.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 325 instances
* *State Mutation (weighted view):* 1022
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 394`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 372`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 38`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` cobc.h, config.h, ctype.h, ppparse.h, string.h, stat.h, types.h, tree.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `libcob/flmdb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.008)
- **Top Global Matches:** file_cluster_6: 6.008, file_cluster_4: 9.768, file_cluster_8: 15.716
- **Magnitude:** 1380.18 | **LOC:** 1563 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 3.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lmdb_open` **(Many-Argument Workhorses)** (Impact: 177.0)
  * `lmdb_read_next` **(Many-Argument Workhorses)** (Impact: 153.8)
    * *Intent:* /* Sequential READ of the INDEXED file */
  * `lmdb_start_internal` **(Many-Argument Workhorses)** (Impact: 102.1)
  * `lmdb_write_internal` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `lmdb_delete_internal` **(Many-Argument Workhorses)** (Impact: 40.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 628
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 234`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.535
  * `Betweenness (structural):` 0.00018 | `Closeness (structural):` 0.054743
  * `Imports (Out-Degree: 3):` fileio.h, libgen.h, lmdb.h, file.h, stat.h, sysmacros.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cobc/scanner.l` (YACC | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.398)
- **Top Global Matches:** file_cluster_3: 8.398, file_cluster_8: 21.537, file_cluster_6: 34.165
- **Magnitude:** 1329.14 | **LOC:** 2489 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `error` **(I/O & Config Routines)** (Impact: 87.2)
  * `freevar` **(I/O & Config Routines)** (Impact: 47.2)
  * `error` **(I/O & Config Routines)** (Impact: 21.6)
  * `error` **(I/O & Config Routines)** (Impact: 18.9)
  * `error` **(I/O & Config Routines)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 352 instances
* *State Mutation (weighted view):* 1092
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 388`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` cobc.h, config.h, ctype.h, limits.h, parser.h, tree.h, unistd.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `libcob/termio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.439)
- **Top Global Matches:** file_cluster_8: 10.439, file_cluster_3: 15.407, file_cluster_6: 22.282
- **Magnitude:** 1318.1 | **LOC:** 751 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 4.568; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `display_common` **(Many-Argument Workhorses)** (Impact: 361.9)
  * `display_alnum_dump` **(Many-Argument Workhorses)** (Impact: 147.4)
  * `cob_display` **(Many-Argument Workhorses)** (Impact: 104.8)
  * `cob_dump_field` **(Many-Argument Workhorses)** (Impact: 102.7)
    * *Intent:* /* Display field for DUMP purposes */
  * `cob_accept` **(Compute Cores)** (Impact: 31.4)
    * *Intent:* /* ACCEPT */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 455
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 153`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.568
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.075271
  * `Imports (Out-Degree: 7):` coblocal.h, config.h, ctype.h, errno.h, libcob.h, stdarg.h, stddef.h, stdio.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `po/Makefile.in.in` (MAKEFILE) | Magnitude: 132.32 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Variable Declarations (core_var_decl: 82), Branches & Conditionals (branch: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/testsuite.at` (M4) | Magnitude: 15.9 | Delta: **0.211** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Imports & Includes (import: 34), Test Assertions (test: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `cobc/ppparse.y` (YACC) | Magnitude: 1137.44 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 583), State Mutation (state_mutation: 271), Branches & Conditionals (branch: 259), Space Indentation (indent_spaces: 241)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `libcob/common.c` -> **Severity: 1.536** (Bridge: 0.0154 * Flux: 100.0%)
- `libcob/fileio.c` -> **Severity: 0.698** (Bridge: 0.007 * Flux: 100.0%)
- `cobc/cobc.c` -> **Severity: 0.622** (Bridge: 0.0062 * Flux: 100.0%)
- `libcob/fisam.c` -> **Severity: 0.184** (Bridge: 0.0018 * Flux: 100.0%)
- `cobc/typeck.c` -> **Severity: 0.097** (Bridge: 0.001 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `libcob/common.c` -> **Severity: 9.655** (Embedded: 0.1274 * Error Risk: 75.7977%)
- `libcob/move.c` -> **Severity: 7.318** (Embedded: 0.0907 * Error Risk: 80.6541%)
- `libcob/cobgetopt.c` -> **Severity: 7.059** (Embedded: 0.0883 * Error Risk: 79.923%)
- `libcob/fileio.c` -> **Severity: 6.428** (Embedded: 0.0779 * Error Risk: 82.4858%)
- `libcob/termio.c` -> **Severity: 6.153** (Embedded: 0.0753 * Error Risk: 81.7464%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `libcob/exception.def` -> **Severity: 2407.8** (Blast Radius: 24.078 * Doc Risk: 100.0%)
- `libcob/common.c` -> **Severity: 2296.895** (Blast Radius: 23.098 * Doc Risk: 99.4413%)
- `lib/gettext.h` -> **Severity: 2055.3** (Blast Radius: 20.553 * Doc Risk: 100.0%)
- `libcob/coblocal.h` -> **Severity: 1445.8** (Blast Radius: 14.458 * Doc Risk: 100.0%)
- `libcob/move.c` -> **Severity: 1438.4** (Blast Radius: 14.384 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `7` files carry mainframe facts -- `111` call sites, `0` dataset bindings, `540` record items.

### `tests/testsuite.src/numeric-dump.cob` (COBOL)
- **Calls:** `CALL dump`
- **Record layouts (108 items):** `G-1 (3)`, `G-2 (3)`, `G-3 (3)`, `G-4 (3)`, `G-5 (3)`, `G-6 (3)`, `G-7 (3)`, `G-8 (3)`, `G-9 (3)`, `G-10 (3)`, `G-11 (3)`, `G-12 (3)` … (+24 more)
- **Data moves:** 72 (INITIALIZE 36, MOVE 36)

### `copy/xfhfcd3.cpy` (COBOL)
- **Record layouts (221 items):** `FCD-FILE-FORMAT (22)`, `FCD-DEVICE-FLAG (15)`, `FCD-STATUS-TYPE (10)`, `FCD-OTHER-FLAGS (10)`, `FCD-CONFIG-FLAGS2 (10)`, `FCD-LOCK-MODE (10)`, `FCD-FLAGS-1 (9)`, `FCD-TRANS-LOG (9)`, `FCD-MISC-FLAGS (9)`, `FCD-LOCKTYPES (8)`, `FCD-OPEN-MODE (7)`, `FCD-MVS-FLAGS (7)` … (+62 more)

### `tests/testsuite.src/tutorial.cob` (COBOL)
- **Calls:** `CALL EXTFH`
- **Record layouts (58 items):** `EX-KEYDEF (41)`, `OPCODE (11)`, `EX-RECORD (3)`, `FCD (1)`, `EX-FILENAME (1)`, `EX-INDEX-NAME (1)`
- **Data moves:** 48 (ACCEPT 2, ADD 3, MOVE 43); most-fed items `OPCODE`, `FCD-OPEN-MODE`, `FCD-ORGANIZATION`, `FCD-VERSION`, `FCD-ACCESS-MODE`, `FCD-FILE-FORMAT`

### `copy/sqlda.cpy` (COBOL)
- **Record layouts (54 items):** `SQLDA (54)`

### `extras/CBL_OC_DUMP.cob` (COBOL)
- **Calls:** `CALL C$PARAMSIZE`, `CALL CBL_GC_PRINTABLE`
- **Record layouts (39 items):** `DISP-LINE (10)`, `CHAR-SET (4)`, `ARCHITECTURE (3)`, `ENDIAN-ORDER (3)`, `EXTENDED-INFOS (3)`, `WAS-CALLED-BEFORE (2)`, `HEX-TAB-RED (2)`, `ADDR (1)`, `COUNTER (1)`, `BYLINE (1)`, `LEN (1)`, `DOTS (1)` … (+7 more)
- **Data moves:** 13 (ACCEPT 2, MOVE 11); most-fed items `BYTE`, `DOTS`, `HEX-DISP-VAL`, `LEN`, `LEN-DISPLAY`, `OFFSET`

### `tests/testsuite.src/numeric-display.cob` (COBOL)
- **Record layouts (36 items):** `X-P1 (1)`, `X-P2 (1)`, `X-P3 (1)`, `X-P4 (1)`, `X-P5 (1)`, `X-P6 (1)`, `X-P7 (1)`, `X-P8 (1)`, `X-P9 (1)`, `X-P10 (1)`, `X-P11 (1)`, `X-P12 (1)` … (+24 more)

### `copy/sqlca.cpy` (COBOL)
- **Record layouts (24 items):** `SQLCA (24)`

- **Mainframe skeleton completeness:** 45% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: application programs (source or load-module list) (111 gaps); JCL and PROC libraries (4 gaps).

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 19 literal sites + 1 sites through wrappers = 20

- `pretty_print` (function, memory_alloc, primitive): 1 call sites in 1 files -- `cobc/debug.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 16715 call pairs -- scoped 33.8%, unique 9.6%, ambiguous 0.1%, external 56.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 12808 | 42.4% | 6.3% | 0.2% | 51.1% |
| yacc | 1936 | 0.0% | 39.9% | 0.0% | 60.1% |
| m4 | 1066 | 17.3% | 2.0% | 0.0% | 80.8% |
| livecode | 738 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 106 | 17.0% | 0.0% | 0.0% | 83.0% |
| perl | 20 | 0.0% | 0.0% | 0.0% | 100.0% |
| batch | 17 | 100.0% | 0.0% | 0.0% | 0.0% |
| cobol | 12 | 66.7% | 0.0% | 0.0% | 33.3% |
| cpp | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 103 source files by call graph, 10 headers by include count, 104 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libcob/common.c` | 24 | 282 | 475 |
| `cobc/cobc.c` | 13 | 172 | 830 |
| `libcob/move.c` | 13 | 107 | 234 |
| `cobc/error.c` | 12 | 425 | 700 |
| `cobc/tree.c` | 9 | 551 | 773 |

| Header | Files that include it |
|---|---|
| `libcob.h` | 15 |
| `cobc/cobc.h` | 12 |
| `cobc/tree.h` | 11 |
| `libcob/coblocal.h` | 11 |
| `libcob/fileio.h` | 9 |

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
