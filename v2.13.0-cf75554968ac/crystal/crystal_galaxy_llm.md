# ARCHITECTURAL_BRIEF: crystal
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/crystal-lang/crystal.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2532 analyzed artifact(s), 364415 LOC.
- **Load-bearing artifact:** `src/string.cr` -- 205 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/prelude.cr` -- pulls in 71 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/compiler/crystal/syntax/parser.cr` at magnitude 6760.02 (structural weight, not risk).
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
| Total Artifacts | 2732 |
| Analyzed Artifacts (Scanned) | 2532 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 200 |
| Total LOC | 364415 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.7% |
| Dominant Lang | CRYSTAL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6023 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2103 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 22.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.9514 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 148 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CRYSTAL | 2351 | 355719 | 92.9% |
| MARKDOWN | 49 | 0 | 1.9% |
| YAML | 28 | 2106 | 1.1% |
| PLAINTEXT | 24 | 2 | 0.9% |
| SHELL | 22 | 1226 | 0.9% |
| HTML | 14 | 368 | 0.6% |
| POWERSHELL | 12 | 611 | 0.5% |
| JAVASCRIPT | 8 | 1708 | 0.3% |
| MAKEFILE | 6 | 737 | 0.2% |
| C | 6 | 121 | 0.2% |
| XML | 3 | 2 | 0.1% |
| NIX | 2 | 132 | 0.1% |
| PYTHON | 2 | 547 | 0.1% |
| CSS | 2 | 1016 | 0.1% |
| JSON | 1 | 41 | 0.0% |
| BATCH | 1 | 2 | 0.0% |
| CPP | 1 | 77 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2531 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 41%, Data / Markup / Trivial 17%, Large Core Modules (3) 14%, Parameter Forwarders Files 8%, Encapsulated Accessors Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2458 | 97.1% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 71 | 2.8% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 200*

**Composition by Extension & Reason:**
- `.cr`: 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 10x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 1657 LOC)
- `no_extension`: 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 8x Unsupported Format (.undeterminable), 2x Excluded (Binary Format Detected)
- `.ecr`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Excluded (Unsupported Extension: '.ecr'), 6x Unsupported Format (.ecr)
- `.txt`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: LICENSES)
- `.hrx`: 10x Excluded (Unsupported Extension: '.hrx')
- `.yml`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 6x Excluded (ignored directory: vendor)
- `.toml`: 3x Excluded (Unsupported Extension: '.toml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: vendor)
- `.md`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 4121 LOC)
- `.css`: 5x Excluded (ignored directory: vendor)
- `.conf`: 3x Excluded (Unsupported Extension: '.conf')
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.bmp`: 2x Excluded (Explicitly Denied Extension: '.bmp')
- `.gz`: 2x Excluded (Explicitly Denied Extension: '.gz')
- `.zip`: 2x Excluded (Explicitly Denied Extension: '.zip')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 24.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.1 | 30.2 | 37.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 88.0 | 6.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.7 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7307 | 811 | 7 | `spec/std/string_spec.cr` |
| cleanup | 559 | 182 | 0 | `spec/std/channel_spec.cr` |
| guards | 7789 | 907 | 8 | `spec/std/path_spec.cr` |
| danger | 5065 | 732 | 4 | `src/compiler/crystal/syntax/parser.cr` |
| concurrency | 2112 | 216 | 0 | `spec/std/channel_spec.cr` |
| connectivity | 3831 | 585 | 4 | `src/compiler/crystal/macros.cr` |
| io | 6567 | 569 | 4 | `spec/std/file_spec.cr` |
| crypto | 0 | 0 | 0 | - |
| ipc | 564 | 148 | 0 | `spec/std/process_spec.cr` |
| time | 1547 | 161 | 0 | `spec/std/time/time_spec.cr` |
| serialization | 1847 | 100 | 0 | `spec/std/json/serializable_spec.cr` |
| regex | 945 | 136 | 0 | `spec/std/string_spec.cr` |
| events | 528 | 76 | 0 | `spec/std/option_parser_spec.cr` |
| tests | 44237 | 609 | 39 | `spec/std/string_spec.cr` |
| docs | 276 | 66 | 0 | `Makefile` |
| debt | 2970 | 474 | 2 | `src/compiler/crystal/syntax/ast.cr` |
| mutation | 95233 | 2044 | 95 | `src/compiler/crystal/syntax/parser.cr` |
| dead_code | 1701 | 440 | 2 | `src/object.cr` |
| credential | 47 | 23 | 0 | `spec/std/oauth/signature_spec.cr` |
| threat | 39 | 12 | 0 | `spec/std/string/grapheme_spec.cr` |
| ml_ai | 2409 | 127 | 0 | `spec/std/big/big_decimal_spec.cr` |
| ui | 75 | 18 | 0 | `src/compiler/crystal/tools/doc/html/css/style.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `spec/std/file_spec.cr` (Hits: 605)
- `spec/std/file_utils_spec.cr` (Hits: 447)
- `spec/std/socket/address_spec.cr` (Hits: 377)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **string.cr** (`src/string.cr`) — 205 inbound connections
2. **spec_helper.cr** (`spec/spec_helper.cr`) — 201 inbound connections
3. **exception.cr** (`src/exception.cr`) — 157 inbound connections
4. **file.cr** (`src/file.cr`) — 109 inbound connections
5. **annotations.cr** (`src/annotations.cr`) — 106 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **prelude.cr** (`src/prelude.cr`) — 71 outbound dependencies
2. **README.md** (`doc/changelogs/README.md`) — 23 outbound dependencies
3. **docs_main.cr** (`src/docs_main.cr`) — 21 outbound dependencies
4. **serializable_spec.cr** (`spec/std/json/serializable_spec.cr`) — 13 outbound dependencies
5. **log.cr** (`src/log.cr`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `virtual_type` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/types.cr`) -> Impact: **714.8** | LOC: 2000
- `emit_loc_pragma` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/syntax/to_s.cr`) -> Impact: **599.6** | LOC: 1566
- `primitive_convert` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/interpreter/primitives.cr`) -> Impact: **517.3** | LOC: 150
- `next_token` **(Compute Cores)** (@ `src/compiler/crystal/syntax/lexer.cr`) -> Impact: **515.6** | LOC: 932
- `class?` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/types.cr`) -> Impact: **495.9** | LOC: 1717
- `module?` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/types.cr`) -> Impact: **493.2** | LOC: 2000
- `class?` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/types.cr`) -> Impact: **490.3** | LOC: 2000
- `visit` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/semantic/top_level_visitor.cr`) -> Impact: **478.1** | LOC: 1331
- `struct?` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/types.cr`) -> Impact: **470.5** | LOC: 2000
  * *Intent:* # Returns `true` if this type is a struct.
- `visit_primitive` **(Many-Argument Workhorses)** (@ `src/compiler/crystal/interpreter/primitives.cr`) -> Impact: **315.3** | LOC: 677

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 106 | 24265.12 | 62.76% | 10.64% |
| `src/compiler/crystal/semantic` | 43 | 22417.04 | 72.8% | 27.59% |
| `src/compiler/crystal/syntax` | 10 | 13949.04 | 56.58% | 19.01% |
| `src/compiler/crystal/codegen` | 29 | 10191.16 | 74.21% | 31.25% |
| `spec/std` | 81 | 10125.64 | 13.6% | 0.0% |
| `src/compiler/crystal` | 18 | 9988.72 | 50.1% | 25.98% |
| `src/compiler/crystal/interpreter` | 29 | 7902.52 | 43.21% | 41.9% |
| `spec/std/data/openssl` | 1 | 5000.0 | 0.0% | 0.0% |
| `src/compiler/crystal/macros` | 4 | 4784.4 | 64.38% | 9.69% |
| `src/crystal/system/win32` | 31 | 3765.16 | 62.73% | 4.59% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/big/json.cr` -> **100.0%** Exposure
- `src/channel.cr` -> **100.0%** Exposure
- `src/compiler/crystal/macros.cr` -> **100.0%** Exposure
- `src/compiler/crystal/semantic/match.cr` -> **100.0%** Exposure
- `src/docs_pseudo_methods.cr` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `etc/win-ci/cygwin-build-ffi.sh` -> **100.0%** Exposure
- `bin/crystal.ps1` -> **100.0%** Exposure
- `etc/gdb/crystal_formatters.py` -> **100.0%** Exposure
- `etc/lldb/crystal_formatters.py` -> **100.0%** Exposure
- `lib/sanitize/src/policy/html_sanitizer.cr` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/compiler/crystal/macros.cr` -> **0** Orphaned Functions | **216** Duplicates
- `src/compiler/crystal/types.cr` -> **0** Orphaned Functions | **81** Duplicates
- `src/compiler/crystal/syntax/ast.cr` -> **0** Orphaned Functions | **61** Duplicates
- `src/int.cr` -> **0** Orphaned Functions | **56** Duplicates
- `src/yaml/any.cr` -> **23** Orphaned Functions | **5** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `spec/std/oauth/signature_spec.cr` -> **100.0%** Exposure
- `src/oauth2/client.cr` -> **96.6735%** Exposure
- `spec/std/oauth2/access_token_spec.cr` -> **90.3401%** Exposure
- `.circleci/config.yml` -> **86.3258%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `25` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1587` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/compiler/crystal/syntax/parser.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.191)
- **Top Global Matches:** file_cluster_4: 7.191, file_cluster_6: 7.469, file_cluster_15: 15.042
- **Magnitude:** 6760.02 | **LOC:** 6721 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **4**; blast radius 1.773; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_param` **(Many-Argument Workhorses)** (Impact: 152.3)
  * `parse_var_or_call` **(Many-Argument Workhorses)** (Impact: 127.0)
  * `parse_call_args_space_consumed` **(Many-Argument Workhorses)** (Impact: 123.8)
  * `parse_atomic_without_location` **(I/O & Config Routines)** (Impact: 105.0)
  * `parse_def_helper` **(Compute Cores)** (Impact: 93.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1114 instances
* *State Mutation (weighted view):* 3650
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1344`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 242`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 1422`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.773
  * `Betweenness (structural):` 0.00081 | `Closeness (structural):` 0.066066
  * `Imports (Out-Degree: 8):` ast, lexer, Lexer::HeredocItem, set
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/types.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.706)
- **Top Global Matches:** file_cluster_15: 8.706, file_cluster_12: 9.319, file_cluster_16: 9.563
- **Magnitude:** 6295.66 | **LOC:** 3634 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **10**; blast radius 1.921; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (88.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `virtual_type` **(Many-Argument Workhorses)** (Impact: 714.8)
  * `class?` **(Many-Argument Workhorses)** (Impact: 495.9)
  * `module?` **(Many-Argument Workhorses)** (Impact: 493.2)
  * `class?` **(Many-Argument Workhorses)** (Impact: 490.3)
  * `struct?` **(Many-Argument Workhorses)** (Impact: 470.5)
    * *Intent:* # Returns `true` if this type is a struct.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 348`, Structural Keywords (return/def/void/export) `structural_boundaries: 683`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 414`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 81`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 46`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.921
  * `Betweenness (structural):` 0.002789 | `Closeness (structural):` 0.059112
  * `Imports (Out-Degree: 19):` ast, Annotatable, ClassVarContainer, DefInstanceContainer, GenericType, InstanceVarContainer, InstanceVarInitializerContainer, MultiType...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `spec/std/data/openssl/openssl.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/compiler/crystal/macros/methods.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.791)
- **Top Global Matches:** file_cluster_4: 7.791, file_cluster_16: 12.389, file_cluster_0: 12.416
- **Magnitude:** 3887.54 | **LOC:** 3599 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **4**; blast radius 0.677; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.4%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `interpret` **(Many-Argument Workhorses)** (Impact: 287.2)
  * `interpret` **(Many-Argument Workhorses)** (Impact: 218.7)
  * `interpret` **(Many-Argument Workhorses)** (Impact: 164.6)
  * `interpret` **(Many-Argument Workhorses)** (Impact: 142.2)
  * `interpret_array_or_tuple_method` **(Many-Argument Workhorses)** (Impact: 136.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 226 instances
* *State Mutation (weighted view):* 723
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1040`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 167`, Class / Struct Declarations `class_start: 83`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 271`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.000962 | `Closeness (structural):` 0.04686
  * `Imports (Out-Degree: 15):` ast, macros, Comparable, semantic_version
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/string.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.997)
- **Top Global Matches:** file_cluster_12: 7.997, file_cluster_4: 8.602, file_cluster_15: 9.303
- **Magnitude:** 3652.6 | **LOC:** 5954 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **205** in-repo importer(s); it depends on **7**; blast radius 41.082; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_unsigned_info` **(Many-Argument Workhorses)** (Impact: 107.5)
  * `split` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* # ary = [] of String # long_river_name = "Mississippi" # # long_river_name.split(/s+/) { |s| ary << ...
  * `split` **(Many-Argument Workhorses)** (Impact: 38.1)
    * *Intent:* # ary # => ["Mi", "i", "ippi"] # ary.clear # # long_river_name.split("i") { |s| ary << s } # ary # =...
  * `underscore` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* # Writes an underscored version of `self` to the given *io*. # # ``` # io = IO::Memory.new # "DoesWh...
  * `compare` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* # ``` # "abcdef".compare("abcde") # => 1 # "abcdef".compare("abcdef") # => 0 # "abcdef".compare("abc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 542 instances
* *State Mutation (weighted view):* 1698
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 584`, Structural Keywords (return/def/void/export) `structural_boundaries: 586`, Calls & Signatures With Arguments `args: 269`, Function Declarations `func_start: 316`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 614`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 33`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.082
  * `Betweenness (structural):` 0.042111 | `Closeness (structural):` 0.24291
  * `Imports (Out-Degree: 28):` *, Comparable, Iterator, string, iconv, small_deque, fast_float
  * `Imported By (In-Degree: 205):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/main_visitor.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.31)
- **Top Global Matches:** file_cluster_4: 5.31, file_cluster_15: 9.836, file_cluster_12: 10.424
- **Magnitude:** 3174.86 | **LOC:** 3686 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **1**; blast radius 0.61; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge_if_var` **(Many-Argument Workhorses)** (Impact: 101.5)
  * `merge_while_vars` **(Many-Argument Workhorses)** (Impact: 61.6)
    * *Intent:* # Here we assign the types of variables after a while.
  * `type_assign` **(Many-Argument Workhorses)** (Impact: 53.7)
  * `visit` **(I/O & Config Routines)** (Impact: 43.0)
  * `check_slice_literal_call` **(Compute Cores)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 451 instances
* *State Mutation (weighted view):* 1592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 527`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 690`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.61
  * `Betweenness (structural):` 0.000671 | `Closeness (structural):` 0.050195
  * `Imports (Out-Degree: 13):` semantic_visitor
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/interpreter/compiler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.101)
- **Top Global Matches:** file_cluster_4: 6.101, file_cluster_12: 10.376, file_cluster_6: 10.916
- **Magnitude:** 2844.58 | **LOC:** 3553 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **2**; blast radius 1.645; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter_type` **(Many-Argument Workhorses)** (Impact: 55.1)
  * `compile_lib_call` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `visit` **(I/O & Config Routines)** (Impact: 42.7)
  * `visit` **(Compute Cores)** (Impact: 42.1)
  * `visit` **(Compute Cores)** (Impact: 41.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 353 instances
* *State Mutation (weighted view):* 1146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 489`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 440`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 29`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.00336 | `Closeness (structural):` 0.048139
  * `Imports (Out-Degree: 19):` instructions, repl
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/syntax/lexer.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.339)
- **Top Global Matches:** file_cluster_4: 7.339, file_cluster_6: 9.348, file_cluster_15: 14.022
- **Magnitude:** 2600.36 | **LOC:** 2917 | **CtrlFlow:** 45.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 0.731; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next_token` **(Compute Cores)** (Impact: 515.6)
  * `next_macro_token` **(Many-Argument Workhorses)** (Impact: 243.0)
  * `scan_number` **(Many-Argument Workhorses)** (Impact: 167.7)
  * `macro_starts_with_keyword?` **(Compute Cores)** (Impact: 125.4)
  * `next_string_token` **(Compute Cores)** (Impact: 108.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 822
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1060`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 310`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.731
  * `Betweenness (structural):` 0.000379 | `Closeness (structural):` 0.052233
  * `Imports (Out-Degree: 10):` exception, warnings, token, string_pool
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/syntax/to_s.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.044)
- **Top Global Matches:** file_cluster_4: 8.044, file_cluster_15: 9.512, file_cluster_16: 10.71
- **Magnitude:** 2587.94 | **LOC:** 1893 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.232; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_loc_pragma` **(Many-Argument Workhorses)** (Impact: 599.6)
  * `visit_call` **(Many-Argument Workhorses)** (Impact: 109.8)
  * `visit` **(Defensive Guards)** (Impact: 35.3)
  * `need_parens` **(Stateful Encapsulated Methods)** (Impact: 27.3)
  * `visit` **(Defensive Guards)** (Impact: 26.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 340 instances
* *State Mutation (weighted view):* 1131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 451`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.232
  * `Betweenness (structural):` 0.000204 | `Closeness (structural):` 0.05341
  * `Imports (Out-Degree: 5):` ast, visitor
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/codegen/codegen.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.0)
- **Top Global Matches:** file_cluster_15: 7.0, file_cluster_12: 7.245, file_cluster_4: 8.019
- **Magnitude:** 2481.2 | **LOC:** 2768 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **9**; blast radius 1.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alloca_non_closured_vars` **(Many-Argument Workhorses)** (Impact: 44.8)
  * `codegen_assign` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `visit` **(I/O & Config Routines)** (Impact: 36.8)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `codegen_return` **(Compute Cores)** (Impact: 31.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 371 instances
* *State Mutation (weighted view):* 1324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 182`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 582`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.042
  * `Betweenness (structural):` 0.003599 | `Closeness (structural):` 0.044014
  * `Imports (Out-Degree: 56):` program, semantic, parser, visitor, *, *, llvm_builder_helper, LLVMBuilderHelper...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/top_level_visitor.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.667)
- **Top Global Matches:** file_cluster_4: 6.667, file_cluster_6: 9.734, file_cluster_15: 13.188
- **Magnitude:** 2181.46 | **LOC:** 1380 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 0.133; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit` **(Many-Argument Workhorses)** (Impact: 478.1)
  * `visit_enum_member` **(Many-Argument Workhorses)** (Impact: 74.9)
  * `visit` **(Defensive Guards)** (Impact: 41.3)
  * `visit` **(Stateful Encapsulated Methods)** (Impact: 33.8)
  * `process_def_annotations` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 186 instances
* *State Mutation (weighted view):* 597
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 225`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.133
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.038116
  * `Imports (Out-Degree: 8):` semantic_visitor
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/interpreter/primitives.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.469)
- **Top Global Matches:** file_cluster_6: 6.469, file_cluster_8: 12.198, file_cluster_4: 13.279
- **Magnitude:** 1905.1 | **LOC:** 1554 | **CtrlFlow:** 54.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.195; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `primitive_convert` **(Many-Argument Workhorses)** (Impact: 517.3)
  * `visit_primitive` **(Many-Argument Workhorses)** (Impact: 315.3)
  * `primitive_binary_op_math` **(Many-Argument Workhorses)** (Impact: 228.6)
  * `primitive_binary_op_math` **(Many-Argument Workhorses)** (Impact: 199.6)
  * `extend_int` **(Many-Argument Workhorses)** (Impact: 61.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 685`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.195
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036236
  * `Imports (Out-Degree: 2):` compiler
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/restrictions.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.192)
- **Top Global Matches:** file_cluster_4: 6.192, file_cluster_15: 10.463, file_cluster_16: 11.209
- **Magnitude:** 1682.3 | **LOC:** 1833 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 0.248; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `old_restriction_of?` **(Many-Argument Workhorses)** (Impact: 89.8)
  * `compare_strictness` **(Defensive Guards)** (Impact: 68.8)
    * *Intent:* # Compares two defs based on overload order. Has a return value similar to # `Comparable`; that is, ...
  * `compare_specific_named` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* # Compares two defs based on whether one def's given named parameter is more # specific than the oth...
  * `restrict` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `each_corresponding_param` **(Defensive Guards)** (Impact: 38.2)
    * *Intent:* # Yields each pair of corresponding parameters between `self` and *other*.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 191 instances
* *State Mutation (weighted view):* 586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 340`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* State Mutation `state_mutation: 204`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000163 | `Closeness (structural):` 0.043832
  * `Imports (Out-Degree: 5):` ast, types
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `spec/std/channel_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 10.224)
- **Top Global Matches:** file_cluster_10: 10.224, file_cluster_0: 10.453, file_cluster_2: 11.94
- **Magnitude:** 1677.5 | **LOC:** 966 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parallel` **(Stateful Encapsulated Methods)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 217 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 1306
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 143`
* *Architecture:* Async & Concurrency `concurrency: 221`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 257`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000527
  * `Imports (Out-Degree: 11):` spec_helper, spec
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/call.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.949)
- **Top Global Matches:** file_cluster_6: 5.949, file_cluster_4: 10.498, file_cluster_8: 14.976
- **Magnitude:** 1594.22 | **LOC:** 1282 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 0.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_block_arg` **(Compute Cores)** (Impact: 146.7)
    * *Intent:* # Match the given block with the given block argument specification (&block : A, B, C -> D)
  * `lookup_matches_in_type` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `prepare_typed_def_with_args` **(Many-Argument Workhorses)** (Impact: 76.8)
  * `tuple_indexer_helper_index` **(Many-Argument Workhorses)** (Impact: 59.0)
  * `instantiate` **(Many-Argument Workhorses)** (Impact: 53.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 249 instances
* *State Mutation (weighted view):* 791
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 258`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 293`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.246
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.040447
  * `Imports (Out-Degree: 10):` ast, types, type_lookup
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/codegen/primitives.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.192)
- **Top Global Matches:** file_cluster_4: 7.192, file_cluster_15: 7.368, file_cluster_16: 8.119
- **Magnitude:** 1534.44 | **LOC:** 1580 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 0.244; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `codegen_primitive` **(Many-Argument Workhorses)** (Impact: 82.0)
  * `codegen_binary_op` **(Many-Argument Workhorses)** (Impact: 65.3)
  * `codegen_binary_op` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `codegen_binary_op_lt` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* # (SGE, UGE, signed/unsigned greater than or equal) # when we have one signed integer and one unsign...
  * `codegen_binary_op_lte` **(Many-Argument Workhorses)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 147 instances
* *State Mutation (weighted view):* 563
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 291`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 269`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.244
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.04008
  * `Imports (Out-Degree: 11):` codegen
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/call_error.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.432)
- **Top Global Matches:** file_cluster_6: 7.432, file_cluster_4: 8.604, file_cluster_9: 15.953
- **Magnitude:** 1424.88 | **LOC:** 1069 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 0.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raise_matches_not_found` **(Many-Argument Workhorses)** (Impact: 122.8)
  * `append_def_full_name` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `raise_undefined_method` **(Compute Cores)** (Impact: 41.6)
  * `compute_call_error_reason` **(Defensive Guards)** (Impact: 38.8)
  * `check_macro_wrong_number_of_arguments` **(Defensive Guards)** (Impact: 32.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 251 instances
* *State Mutation (weighted view):* 767
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 265`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 6.5e-05 | `Closeness (structural):` 0.039541
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/type_guess_visitor.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_15: 6.566, file_cluster_12: 7.767, file_cluster_4: 7.861
- **Magnitude:** 1313.86 | **LOC:** 1387 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 0.174; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.2%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `guess_type` **(Compute Cores)** (Impact: 38.6)
  * `process_multi_assign` **(Compute Cores)** (Impact: 28.2)
  * `guess_type_from_class_method_impl` **(Many-Argument Workhorses)** (Impact: 27.3)
  * `guess_type_call_lib_out` **(Defensive Guards)** (Impact: 23.7)
  * `guess_type` **(Compute Cores)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 202 instances
* *State Mutation (weighted view):* 643
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 239`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.174
  * `Betweenness (structural):` 6.2e-05 | `Closeness (structural):` 0.038282
  * `Imports (Out-Degree: 8):` semantic_visitor
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/syntax/ast.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.861)
- **Top Global Matches:** file_cluster_10: 8.861, file_cluster_15: 8.874, file_cluster_11: 9.133
- **Magnitude:** 1312.74 | **LOC:** 3336 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **3**; blast radius 4.72; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Mutation Surface (formerly State Flux) (83.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_number` **(Compute Cores)** (Impact: 20.6)
  * `cast` **(Type Conversions)** (Impact: 20.6)
  * `cast!` **(Type Conversions)** (Impact: 20.6)
  * `concat!` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* # Concatenates two AST nodes into a single `Expressions` node, removing # `Nop`s and merging keyword...
  * `bytesize` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* # TODO: rename to `bit_width`
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 579`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 428`, Class / Struct Declarations `class_start: 105`
* *Risk/State:* State Mutation `state_mutation: 167`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 61`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 133`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.72
  * `Betweenness (structural):` 0.000754 | `Closeness (structural):` 0.078602
  * `Imports (Out-Degree: 4):` to_s, Comparable, SpecialVar
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `spec/std/concurrent/select_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.955)
- **Top Global Matches:** file_cluster_10: 7.955, file_cluster_0: 8.269, file_cluster_2: 9.689
- **Magnitude:** 1143.84 | **LOC:** 750 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 92 instances
* *Amplified Cascading Flux:* 99 instances
* *Async & Concurrency (weighted view):* 556
* *State Mutation (weighted view):* 306
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 108`
* *Architecture:* Async & Concurrency `concurrency: 96`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 108`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000527
  * `Imports (Out-Degree: 6):` spec_helper, spec
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/compiler/crystal/semantic/cleanup_transformer.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.423)
- **Top Global Matches:** file_cluster_4: 6.423, file_cluster_6: 11.02, file_cluster_15: 11.782
- **Magnitude:** 1086.3 | **LOC:** 1220 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 0.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transform` **(Defensive Guards)** (Impact: 88.4)
  * `transform` **(Compute Cores)** (Impact: 36.8)
  * `check_arg_is_not_closure` **(Defensive Guards)** (Impact: 36.4)
  * `simple_constant?` **(Compute Cores)** (Impact: 29.3)
  * `transform` **(Compute Cores)** (Impact: 28.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 154 instances
* *State Mutation (weighted view):* 492
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 184`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.000163 | `Closeness (structural):` 0.044161
  * `Imports (Out-Degree: 9):` ast, transformer, types
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/hash.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.721)
- **Top Global Matches:** file_cluster_0: 7.721, file_cluster_16: 8.137, file_cluster_10: 8.633
- **Magnitude:** 1079.24 | **LOC:** 2301 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **5**; blast radius 4.953; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upsert` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* # Inserts or updates a key-value pair. # Returns an `Entry` if it was updated, otherwise `nil`.
  * `initialize` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* # hash = Hash(String, Int32).new(proc) # # hash.size # => 0 # hash["foo"] # => 3 # hash.size # => 1 ...
  * `entry_matches?` **(Stateful Encapsulated Methods)** (Impact: 18.6)
  * `do_compaction` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* # Compacts `@entries` (only keeps non-deleted ones) and rebuilds `@indices.` # If `rehash` is `true`...
  * `entry_matches?` **(Stateful Encapsulated Methods)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 145 instances
* *State Mutation (weighted view):* 476
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 186`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 23`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.953
  * `Betweenness (structural):` 0.001607 | `Closeness (structural):` 0.174799
  * `Imports (Out-Degree: 8):` BaseIterator, Enumerable, Iterable, Iterator, hasher
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `src/enumerable.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.938)
- **Top Global Matches:** file_cluster_12: 7.938, file_cluster_5: 7.994, file_cluster_10: 9.918
- **Magnitude:** 1053.66 | **LOC:** 2351 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); blast radius 9.737; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zip` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* # :nodoc:
  * `zip?` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* # :nodoc:
  * `sample` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* # # ``` # [1, 2, 3, 4, 5].sample(2) # => [3, 5] # {1, 2, 3, 4, 5}.sample(2) # => [3, 4] # ``` # # Us...
  * `each_slice_internal` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `quickselect_internal` **(Stateful Encapsulated Methods)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 153 instances
* *State Mutation (weighted view):* 487
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 181`, Commented-Out Code `dead_code: 9`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.737
  * `Betweenness (structural):` 0.00285 | `Closeness (structural):` 0.188689
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `src/path.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.048)
- **Top Global Matches:** file_cluster_4: 6.048, file_cluster_12: 9.05, file_cluster_15: 10.322
- **Magnitude:** 970.58 | **LOC:** 1427 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **3**; blast radius 2.003; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand` **(Many-Argument Workhorses)** (Impact: 63.4)
    * *Intent:* # ``` # Path["foo"].expand # => Path["/current/path/foo"] # Path["~/foo"].expand(home: "/bar") # => ...
  * `normalize` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* # 3. Eliminate each `..` path name element (the parent directory) preceded # by a non-`..` element a...
  * `unc_share?` **(Compute Cores)** (Impact: 37.5)
  * `absolute?` **(I/O & Config Routines)** (Impact: 27.4)
    * *Intent:* # Returns `true` if this path is absolute. # # A POSIX path is absolute if it begins with a forward ...
  * `dirname` **(I/O & Config Routines)** (Impact: 22.9)
    * *Intent:* # Returns all components of this path except the last one. # # ``` # Path["/foo/bar/file.cr"].dirnam...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 154 instances
* *State Mutation (weighted view):* 470
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.003
  * `Betweenness (structural):` 0.002786 | `Closeness (structural):` 0.145646
  * `Imports (Out-Degree: 8):` Comparable, Iterator, path
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/crystal/event_loop/io_uring.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.127)
- **Top Global Matches:** file_cluster_12: 8.127, file_cluster_16: 8.905, file_cluster_15: 9.009
- **Magnitude:** 957.98 | **LOC:** 1071 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.22; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (97.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendfile` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `supported?` **(Compute Cores)** (Impact: 20.1)
    * *Intent:* # NOTE: when a feature or opcode isn't supported by the running kernel, we # could implement a fallb...
  * `process_timers` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `cancel` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `pread` **(Compute Cores)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 124 instances
* *Async & Concurrency (weighted view):* 107
* *State Mutation (weighted view):* 431
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 183`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 55`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Locks & Synchronization `sync_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.22
  * `Betweenness (structural):` 0.002989 | `Closeness (structural):` 0.111949
  * `Imports (Out-Degree: 24):` *, timers, poll, socket
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/lib_c/aarch64-linux-gnu/c/unistd.cr` (CRYSTAL) | Magnitude: 2.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 7), UPPER_CASE Names (design_upper_case: 7)
- `src/lib_c/aarch64-linux-musl/c/unistd.cr` (CRYSTAL) | Magnitude: 2.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 7), UPPER_CASE Names (design_upper_case: 7)
- `src/lib_c/arm-linux-gnueabihf/c/unistd.cr` (CRYSTAL) | Magnitude: 2.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 7), UPPER_CASE Names (design_upper_case: 7)
- `src/lib_c/i386-linux-musl/c/unistd.cr` (CRYSTAL) | Magnitude: 2.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 7), UPPER_CASE Names (design_upper_case: 7)
- `src/lib_c/x86_64-linux-gnu/c/unistd.cr` (CRYSTAL) | Magnitude: 2.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 7), UPPER_CASE Names (design_upper_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/compiler/crystal/tools/flags.cr` (CRYSTAL) | Magnitude: 0.07 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 12)
- `src/csv/builder.cr` (CRYSTAL) | Magnitude: 97.2 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 16)
- `spec/compiler/codegen/next_spec.cr` (CRYSTAL) | Magnitude: 6.28 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Test Assertions (test: 17), Closures & Lambdas (closures: 9), Explicit Casts & Conversions (explicit_casts: 8)
- `spec/compiler/codegen/closure_spec.cr` (CRYSTAL) | Magnitude: 19.36 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 790), Variable Declarations (core_var_decl: 119), snake_case Names (design_snake_case: 119), Test Assertions (test: 109)
- `src/reference.cr` (CRYSTAL) | Magnitude: 102.44 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 28), State Mutation (state_mutation: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/openssl/x509/extension.cr` (CRYSTAL) | Magnitude: 65.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 10)
- `spec/std/crystal/event_loop/polling/poll_descriptor_spec.cr` (CRYSTAL) | Magnitude: 43.54 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18)
- `.github/workflows/win_steps.yml` (YAML) | Magnitude: 39.68 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Calls & Signatures With Arguments (args: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Function Declarations (func_start: 22)
- `src/log/log.cr` (CRYSTAL) | Magnitude: 52.78 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 9)
- `src/llvm/instruction_collection.cr` (CRYSTAL) | Magnitude: 12.1 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Function Declarations (func_start: 3), Unreferenced Definitions (unreferenced_by_name: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/crystal/system/unix/user.cr` (CRYSTAL) | Magnitude: 48.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Function Declarations (func_start: 10), Public / Exported Surface (api: 9)
- `src/compiler/crystal/semantic/filters.cr` (CRYSTAL) | Magnitude: 279.94 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 285), Structural Keywords (return/def/void/export) (structural_boundaries: 67), State Mutation (state_mutation: 58), Function Declarations (func_start: 48)
- `etc/win-ci/build-gc.ps1` (POWERSHELL) | Magnitude: 31.74 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Branches & Conditionals (branch: 7), State Mutation (state_mutation: 6), Explicit Casts & Conversions (explicit_casts: 4)
- `src/benchmark/ips.cr` (CRYSTAL) | Magnitude: 103.1 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), State Mutation (state_mutation: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 19)
- `src/enumerable.cr` (CRYSTAL) | Magnitude: 1053.66 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 956), Structural Keywords (return/def/void/export) (structural_boundaries: 264), State Mutation (state_mutation: 181), Variable Declarations (core_var_decl: 153)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/fiber/context/i386.cr` (CRYSTAL) | Magnitude: 21.44 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 4), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/exception/lib_unwind.cr` (CRYSTAL) | Magnitude: 23.5 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Variable Declarations (core_var_decl: 53), UPPER_CASE Names (design_upper_case: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 33)
- `src/reference_storage.cr` (CRYSTAL) | Magnitude: 19.82 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 7), Calls & Signatures With Arguments (args: 4)
- `src/syscall.cr` (CRYSTAL) | Magnitude: 4.74 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `src/llvm/lib_llvm.cr` (CRYSTAL) | Magnitude: 37.5 | Delta: **0.214** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 58), Variable Declarations (core_var_decl: 39), UPPER_CASE Names (design_upper_case: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `spec/llvm-ir/test.sh` (SHELL) | Magnitude: 15.72 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9), Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `samples/sdl/tv.cr` (CRYSTAL) | Magnitude: 162.8 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), State Mutation (state_mutation: 47), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 20)
- `spec/support/tempfile.cr` (CRYSTAL) | Magnitude: 78.5 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Branches & Conditionals (branch: 17), File & Network I/O (io: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `src/yaml/parse_context.cr` (CRYSTAL) | Magnitude: 28.76 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 7), Function Declarations (func_start: 5)
- `src/log/entry.cr` (CRYSTAL) | Magnitude: 16.96 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Branches & Conditionals (branch: 9), Preprocessor Directives & Macros (macros: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `src/bit_array.cr` (CRYSTAL) | Magnitude: 441.8 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 343), State Mutation (state_mutation: 84), Branches & Conditionals (branch: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/http/server/response.cr` (CRYSTAL) | Magnitude: 191.66 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), State Mutation (state_mutation: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Function Declarations (func_start: 37)
- `src/uri/punycode.cr` (CRYSTAL) | Magnitude: 219.7 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 35)
- `src/fiber/stack_pool.cr` (CRYSTAL) | Magnitude: 78.28 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Branches & Conditionals (branch: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 11)
- `src/json/builder.cr` (CRYSTAL) | Magnitude: 258.28 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 60), State Mutation (state_mutation: 46)
- `src/crystal/digest/md5.cr` (CRYSTAL) | Magnitude: 223.34 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), State Mutation (state_mutation: 103), Variable Declarations (core_var_decl: 96), snake_case Names (design_snake_case: 79)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/crystal/system/group.cr` (CRYSTAL) | Magnitude: 5.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4)
- `src/crystal/system/path.cr` (CRYSTAL) | Magnitude: 5.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4)
- `src/crystal/system/user.cr` (CRYSTAL) | Magnitude: 5.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4)
- `src/crystal/system/thread_condition_variable.cr` (CRYSTAL) | Magnitude: 6.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4)
- `src/crystal/system/thread_mutex.cr` (CRYSTAL) | Magnitude: 7.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/crypto/blowfish.cr` (CRYSTAL) | Magnitude: 0.49 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 431), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 19), Pointers & Addressing (pointers: 16)
- `spec/compiler/semantic/generic_class_spec.cr` (CRYSTAL) | Magnitude: 29.36 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1090), Closures & Lambdas (closures: 91), Test Assertions (test: 90), Variable Declarations (core_var_decl: 22)
- `spec/compiler/semantic/restrictions_augmenter_spec.cr` (CRYSTAL) | Magnitude: 47.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 30), State Mutation (state_mutation: 28)
- `spec/compiler/semantic/is_a_spec.cr` (CRYSTAL) | Magnitude: 15.0 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29), Test Assertions (test: 21)
- `src/crystal/system/fiber.cr` (CRYSTAL) | Magnitude: 6.72 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/compiler/crystal/macros/interpreter.cr` (CRYSTAL) | Magnitude: 625.86 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 596), Branches & Conditionals (branch: 122), State Mutation (state_mutation: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 77)
- `src/http/web_socket.cr` (CRYSTAL) | Magnitude: 119.12 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 24), Function Declarations (func_start: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/docs_main.cr` (CRYSTAL) | Magnitude: 2.72 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 21)
- `spec/compiler_spec.cr` (CRYSTAL) | Magnitude: 1.12 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1)
- `spec/std_spec.cr` (CRYSTAL) | Magnitude: 1.14 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/crystal/compiler_rt/divmod128.cr` (CRYSTAL) | Magnitude: 158.86 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 54), State Mutation (state_mutation: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/va_list.cr` (CRYSTAL) | Magnitude: 11.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `bin/crystal.ps1` (POWERSHELL) | Magnitude: 180.62 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 35), Decorators, Annotations & Attributes (decorators: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/crystal/iconv.cr` (CRYSTAL) | Magnitude: 89.04 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Branches & Conditionals (branch: 25), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `src/oauth/request_token.cr` (CRYSTAL) | Magnitude: 31.1 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 7), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/compiler/crystal/syntax/parser.cr` -> **Quinton Miller** (100.0% isolated ownership) | Magnitude: 6760.02
- `src/compiler/crystal/types.cr` -> **Quinton Miller** (100.0% isolated ownership) | Magnitude: 6295.66
- `src/compiler/crystal/macros/methods.cr` -> **Quinton Miller** (100.0% isolated ownership) | Magnitude: 3887.54
- `src/compiler/crystal/semantic/main_visitor.cr` -> **Quinton Miller** (100.0% isolated ownership) | Magnitude: 3174.86
- `src/compiler/crystal/interpreter/compiler.cr` -> **Quinton Miller** (100.0% isolated ownership) | Magnitude: 2844.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/string.cr` -> **Severity: 4.211** (Bridge: 0.0421 * Flux: 100.0%)
- `scripts/github-changelog.cr` -> **Severity: 2.393** (Bridge: 0.0239 * Flux: 100.0%)
- `src/process.cr` -> **Severity: 2.043** (Bridge: 0.0205 * Flux: 99.8512%)
- `src/openssl/ssl/socket.cr` -> **Severity: 1.667** (Bridge: 0.0167 * Flux: 99.9993%)
- `src/openssl/ssl/hostname_validation.cr` -> **Severity: 1.641** (Bridge: 0.0164 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/string.cr` -> **Severity: 18.763** (Embedded: 0.2429 * Error Risk: 77.2434%)
- `src/string/formatter.cr` -> **Severity: 14.91** (Embedded: 0.1776 * Error Risk: 83.9734%)
- `src/string/utf16.cr` -> **Severity: 14.851** (Embedded: 0.1791 * Error Risk: 82.9055%)
- `src/slice.cr` -> **Severity: 14.563** (Embedded: 0.2107 * Error Risk: 69.115%)
- `src/array.cr` -> **Severity: 14.408** (Embedded: 0.2024 * Error Risk: 71.1937%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/exception.cr` -> **Severity: 4258.3** (Blast Radius: 42.583 * Doc Risk: 100.0%)
- `src/string.cr` -> **Severity: 4108.2** (Blast Radius: 41.082 * Doc Risk: 100.0%)
- `src/system_error.cr` -> **Severity: 2095.5** (Blast Radius: 20.955 * Doc Risk: 100.0%)
- `src/slice.cr` -> **Severity: 1755.5** (Blast Radius: 17.555 * Doc Risk: 100.0%)
- `spec/spec_helper.cr` -> **Severity: 1748.6** (Blast Radius: 17.486 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1829 literal sites + 14 sites through wrappers = 1843
- **`panics_and_aborts`:** 3313 literal sites + 28 sites through wrappers = 3341

- `report_error` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/compiler/crystal/semantic/abstract_def_checker.cr`
- `gradient` (function, debug_prints, primitive): 4 call sites in 1 files -- `samples/noise.cr`
- `evented_wait_readable` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/crystal/event_loop/wasi.cr`
- `evented_wait_writable` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/crystal/event_loop/wasi.cr`
- `gather_sources` (function, panics_and_aborts, primitive): 3 call sites in 3 files -- `src/compiler/crystal/command.cr`
- `fatal_resume_error` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/crystal/scheduler.cr`
- `parse_eight_digits` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/float/fast_float/digit_comparison.cr`
- `parse_one_digit` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/float/fast_float/digit_comparison.cr`
- `pretty_print` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/crystal/datum.cr`
- `raise_cant_declare_instance_var` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/compiler/crystal/semantic/type_declaration_processor.cr`
- `raise_capture_group_was_not_matched` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/regex/match_data.cr`
- `raise_invalid_host` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/http/client.cr`
*(+10 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 78346 call pairs -- scoped 30.1%, unique 2.9%, ambiguous 42.5%, external 24.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| crystal | 77344 | 30.3% | 3.0% | 43.0% | 23.7% |
| javascript | 521 | 8.6% | 0.0% | 0.8% | 90.6% |
| python | 244 | 32.0% | 0.0% | 0.0% | 68.0% |
| shell | 141 | 14.2% | 0.7% | 0.0% | 85.1% |
| powershell | 36 | 11.1% | 0.0% | 0.0% | 88.9% |
| cpp | 25 | 28.0% | 0.0% | 0.0% | 72.0% |
| makefile | 25 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 10 | 10.0% | 0.0% | 0.0% | 90.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1135 source files by call graph, 1 headers by include count, 1396 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/spec/expectations.cr` | 499 | 184 | 26 |
| `src/compiler/crystal/macros.cr` | 140 (+184 possible) | 615 | 656 |
| `src/exception.cr` | 140 (+13 possible) | 546 | 323 |
| `src/object.cr` | 127 (+15 possible) | 248 | 239 |
| `src/string.cr` | 125 (+324 possible) | 204 | 364 |

| Header | Files that include it |
|---|---|
| `spec/compiler/data/visibility.h` | 5 |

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
