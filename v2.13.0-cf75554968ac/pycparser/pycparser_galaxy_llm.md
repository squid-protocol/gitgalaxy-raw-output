# ARCHITECTURAL_BRIEF: pycparser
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
- **Scope:** 176 analyzed artifact(s), 8772 LOC.
- **Load-bearing artifact:** `pycparser-3.0/utils/fake_libc_include/_fake_defines.h` -- 125 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pycparser-3.0/tests/c_files/c11.c` -- pulls in 8 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pycparser-3.0/pycparser/c_parser.py` at magnitude 2151.22 (structural weight, not risk).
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
| Total Artifacts | 186 |
| Analyzed Artifacts (Scanned) | 176 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 10 |
| Total LOC | 8772 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.228 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0918 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2088 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 129 | 775 | 73.3% |
| PYTHON | 27 | 6546 | 15.3% |
| C | 16 | 1451 | 9.1% |
| PLAINTEXT | 4 | 0 | 2.3% |

## 4.1 SOURCE ENCODINGS
All 176 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 75%, Declarative / Non-Code 9%, Compute Cores Files 3%, Large Core Modules (3) 3%, Parameter Forwarders Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 172 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 2.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 10*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 1342 LOC), 1x Excluded (Machine-Generated Source Code Signature: 569 LOC)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.h`: 1x Statistical Anomaly (Z-Score: -11241.67 < -4.75)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 72.5 | 6.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.9 | 13.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 51.8 | 2.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 96.6 | 0.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 3.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 15.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 45 | 12 | 0 | `pycparser-3.0/pycparser/c_parser.py` |
| cleanup | 22 | 8 | 0 | `pycparser-3.0/examples/c_files/hash.c` |
| guards | 369 | 22 | 2 | `pycparser-3.0/pycparser/c_parser.py` |
| danger | 121 | 25 | 2 | `pycparser-3.0/pycparser/c_parser.py` |
| concurrency | 6 | 2 | 0 | `pycparser-3.0/tests/c_files/c11.c` |
| connectivity | 556 | 34 | 3 | `pycparser-3.0/tests/c_files/cppd_with_stdio_h.c` |
| io | 21 | 6 | 0 | `pycparser-3.0/tests/c_files/cppd_with_stdio_h.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 5 | 2 | 0 | `pycparser-3.0/tests/test_util.py` |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 2 | 0 | `pycparser-3.0/examples/c_json.py` |
| regex | 14 | 3 | 0 | `pycparser-3.0/pycparser/c_lexer.py` |
| events | 0 | 0 | 0 | - |
| tests | 632 | 5 | 0 | `pycparser-3.0/tests/test_c_parser.py` |
| docs | 91 | 13 | 0 | `pycparser-3.0/pycparser/c_parser.py` |
| debt | 61 | 20 | 1 | `pycparser-3.0/tests/test_c_lexer.py` |
| mutation | 2735 | 36 | 22 | `pycparser-3.0/pycparser/c_parser.py` |
| dead_code | 169 | 25 | 1 | `pycparser-3.0/tests/test_c_parser.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 1 | 0 | `pycparser-3.0/tests/test_c_lexer.py` |
| ml_ai | 3 | 1 | 0 | `pycparser-3.0/utils/fake_libc_include/_fake_defines.h` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pycparser-3.0/tests/c_files/cppd_with_stdio_h.c` (Hits: 11)
- `pycparser-3.0/pycparser/_ast_gen.py` (Hits: 3)
- `pycparser-3.0/tests/test_c_parser.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_fake_defines.h** (`pycparser-3.0/utils/fake_libc_include/_fake_defines.h`) — 125 inbound connections
2. **_fake_typedefs.h** (`pycparser-3.0/utils/fake_libc_include/_fake_typedefs.h`) — 125 inbound connections
3. **__init__.py** (`pycparser-3.0/pycparser/__init__.py`) — 14 inbound connections
4. **c_parser.py** (`pycparser-3.0/pycparser/c_parser.py`) — 9 inbound connections
5. **c_generator.py** (`pycparser-3.0/pycparser/c_generator.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **c11.c** (`pycparser-3.0/tests/c_files/c11.c`) — 8 outbound dependencies
2. **c_json.py** (`pycparser-3.0/examples/c_json.py`) — 6 outbound dependencies
3. **c_parser.py** (`pycparser-3.0/pycparser/c_parser.py`) — 5 outbound dependencies
4. **test_c_ast.py** (`pycparser-3.0/tests/test_c_ast.py`) — 5 outbound dependencies
5. **test_c_lexer.py** (`pycparser-3.0/tests/test_c_lexer.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_generate_type` **(Many-Argument Workhorses)** (@ `pycparser-3.0/pycparser/c_generator.py`) -> Impact: **63.7** | LOC: 66
- `_parse_declaration_specifiers` **(Many-Argument Workhorses)** (@ `pycparser-3.0/pycparser/c_parser.py`) -> Impact: **51.0** | LOC: 119
  * *Intent:* # BNF: declaration_specifiers : (storage_class_specifier # | type_specifier # | type_qualifier # | function_specifier # | alignment_specifier)+...
- `expand_decl` **(Compute Cores)** (@ `pycparser-3.0/tests/test_c_parser.py`) -> Impact: **48.2** | LOC: 59
  * *Intent:* """Converts the declaration into a nested list."""
- `_build_declarations` **(Many-Argument Workhorses)** (@ `pycparser-3.0/pycparser/c_parser.py`) -> Impact: **47.6** | LOC: 102
- `_parse_specifier_qualifier_list` **(Compute Cores)** (@ `pycparser-3.0/pycparser/c_parser.py`) -> Impact: **38.8** | LOC: 97
  * *Intent:* # BNF: specifier_qualifier_list : (type_specifier # | type_qualifier # | alignment_specifier)+...
- `_expand_in_place` **(Stateful Encapsulated Methods)** (@ `pycparser-3.0/examples/cdecl.py`) -> Impact: **30.9** | LOC: 37
- `_handle_ppline` **(Stateful Encapsulated Methods)** (@ `pycparser-3.0/pycparser/c_lexer.py`) -> Impact: **28.9** | LOC: 97
  * *Intent:* # Since #line directives aren't supposed to return tokens but should # only affect the lexer's state (update line/filename for coords), this # method ...
- `_explain_type` **(Stateful Encapsulated Methods)** (@ `pycparser-3.0/examples/cdecl.py`) -> Impact: **28.5** | LOC: 33
  * *Intent:* """Recursively explains a type decl node"""
- `_parse_external_declaration` **(Compute Cores)** (@ `pycparser-3.0/pycparser/c_parser.py`) -> Impact: **25.1** | LOC: 78
  * *Intent:* # BNF: external_declaration : function_definition # | declaration # | pp_directive # | pppragma_directive # | static_assert # | ';'...
- `_match_token` **(Compute Cores)** (@ `pycparser-3.0/pycparser/c_lexer.py`) -> Impact: **25.0** | LOC: 76
  * *Intent:* """Match one token at the current position. Returns a Token on success, or None if no token could be matched and an error was reported. This method al...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pycparser-3.0/pycparser` | 6 | 3687.28 | 51.13% | 16.66% |
| `pycparser-3.0/tests` | 7 | 1146.64 | 11.53% | 0.0% |
| `pycparser-3.0/utils/fake_libc_include` | 91 | 1025.98 | 0.0% | 0.0% |
| `pycparser-3.0/tests/c_files` | 9 | 636.22 | 8.58% | 0.0% |
| `pycparser-3.0/examples` | 13 | 590.48 | 30.89% | 0.0% |
| `pycparser-3.0/examples/c_files` | 7 | 320.0 | 23.55% | 0.0% |
| `pycparser-3.0/utils/fake_libc_include/sys` | 20 | 220.8 | 0.0% | 0.0% |
| `pycparser-3.0/utils/fake_libc_include/openssl` | 5 | 55.2 | 0.0% | 0.0% |
| `pycparser-3.0/utils/fake_libc_include/X11` | 4 | 55.16 | 0.0% | 0.0% |
| `pycparser-3.0/utils/fake_libc_include/linux` | 2 | 22.08 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pycparser-3.0/pycparser/c_generator.py` -> **99.9844%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pycparser-3.0/pycparser/__init__.py` -> **100.0%** Exposure
- `pycparser-3.0/pycparser/_ast_gen.py` -> **100.0%** Exposure
- `pycparser-3.0/pycparser/ast_transforms.py` -> **100.0%** Exposure
- `pycparser-3.0/pycparser/c_generator.py` -> **100.0%** Exposure
- `pycparser-3.0/pycparser/c_lexer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pycparser-3.0/tests/test_c_parser.py` -> **63** Orphaned Functions | **0** Duplicates
- `pycparser-3.0/pycparser/c_generator.py` -> **48** Orphaned Functions | **0** Duplicates
- `pycparser-3.0/tests/test_c_lexer.py` -> **15** Orphaned Functions | **4** Duplicates
- `pycparser-3.0/tests/test_c_ast.py` -> **8** Orphaned Functions | **0** Duplicates
- `pycparser-3.0/tests/test_general.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `349` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pycparser-3.0/pycparser/c_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.38)
- **Top Global Matches:** file_cluster_12: 7.38, file_cluster_5: 8.146, file_cluster_16: 8.329
- **Magnitude:** 2151.22 | **LOC:** 2377 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **5**; blast radius 77.101; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 89.5522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_declaration_specifiers` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* # BNF: declaration_specifiers : (storage_class_specifier # | type_specifier # | type_qualifier # | f...
  * `_build_declarations` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `_parse_specifier_qualifier_list` **(Compute Cores)** (Impact: 38.8)
    * *Intent:* # BNF: specifier_qualifier_list : (type_specifier # | type_qualifier # | alignment_specifier)+...
  * `_parse_external_declaration` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* # BNF: external_declaration : function_definition # | declaration # | pp_directive # | pppragma_dire...
  * `_parse_array_decl_common` **(Many-Argument Workhorses)** (Impact: 24.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 382 instances
* *State Mutation (weighted view):* 1206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 488`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 442`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 77.101
  * `Betweenness (structural):` 0.001364 | `Closeness (structural):` 0.070729
  * `Imports (Out-Degree: 3):` .ast_transforms, .c_ast, .c_lexer, dataclasses, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pycparser-3.0/tests/test_c_parser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.265)
- **Top Global Matches:** file_cluster_15: 7.265, file_cluster_2: 8.837, file_cluster_16: 8.845
- **Magnitude:** 801.64 | **LOC:** 3748 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.7%), Connectivity (formerly Api Exposure) (10.6%), Complexity Load (formerly Cognitive Load) (9.8%)
- **Documentation Coverage:** 83.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand_decl` **(Compute Cores)** (Impact: 48.2)
    * *Intent:* """Converts the declaration into a nested list."""
  * `expand_init` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* """Converts an initialization into a nested list"""
  * `test_offsetof` **(Defensive Guards)** (Impact: 11.1)
  * `expand_ref` **(Defensive Guards)** (Impact: 9.0)
  * `assert_coord` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 270`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 85`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 16`, Test Assertions `test: 401`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` io, os, pycparser, pycparser.c_ast, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/pycparser/c_generator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_15: 6.802, file_cluster_12: 7.137, file_cluster_16: 7.271
- **Magnitude:** 714.82 | **LOC:** 574 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 6.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.5752% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_type` **(Many-Argument Workhorses)** (Impact: 63.7)
  * `_generate_stmt` **(Stateful Encapsulated Methods)** (Impact: 16.1)
    * *Intent:* """Generation from a statement node. This method exists as a wrapper for individual visit_* methods ...
  * `visit_BinaryOp` **(Defensive Guards)** (Impact: 13.9)
    * *Intent:* # Note: all binary operators are left-to-right associative # # If `n.left.op` has a stronger or equa...
  * `_generate_struct_union_enum` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `visit_UnaryOp` **(Compute Cores)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 123`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017045
  * `Imports (Out-Degree: 1):` .c_ast, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pycparser-3.0/pycparser/c_lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.221)
- **Top Global Matches:** file_cluster_4: 7.221, file_cluster_16: 10.569, file_cluster_12: 11.101
- **Magnitude:** 438.4 | **LOC:** 707 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 27.062; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%), Complexity Load (formerly Cognitive Load) (52.2%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_ppline` **(Stateful Encapsulated Methods)** (Impact: 28.9)
    * *Intent:* # Since #line directives aren't supposed to return tokens but should # only affect the lexer's state...
  * `_match_token` **(Compute Cores)** (Impact: 25.0)
    * *Intent:* """Match one token at the current position. Returns a Token on success, or None if no token could be...
  * `token` **(Stateful Encapsulated Methods)** (Impact: 23.0)
    * *Intent:* # Lexing strategy overview: # # - We maintain a current position (self._pos), line number, and the #...
  * `_handle_pppragma` **(Stateful Encapsulated Methods)** (Impact: 19.1)
    * *Intent:* # Parse a full #pragma line; returns a list of tokens with 1 or 2 # tokens - PPPRAGMA and an optiona...
  * `success` **(Encapsulated Accessors)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 139`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.062
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050114
  * `Imports (Out-Degree: 0):` dataclasses, enum, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pycparser-3.0/tests/c_files/cppd_with_stdio_h.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.249)
- **Top Global Matches:** file_cluster_11: 4.249, file_cluster_2: 5.712, file_cluster_17: 6.489
- **Magnitude:** 264.18 | **LOC:** 5039 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 248`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/pycparser/_ast_gen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.932)
- **Top Global Matches:** file_cluster_12: 6.932, file_cluster_7: 8.755, file_cluster_5: 9.676
- **Magnitude:** 237.86 | **LOC:** 356 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.821; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_cfgfile` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* """Parse the configuration file and yield pairs of (name, contents) for each node. """
  * `_gen_iter` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `_gen_init` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `_gen_children` **(Stateful Encapsulated Methods)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 58`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, string, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/tests/test_c_lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.922)
- **Top Global Matches:** file_cluster_15: 6.922, file_cluster_11: 7.589, file_cluster_13: 8.05
- **Magnitude:** 185.66 | **LOC:** 582 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.5%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_preprocessor_pragma` **(Compute Cores)** (Impact: 7.1)
  * `type_lookup_func` **(Compute Cores)** (Impact: 5.4)
  * `test_preprocessor_line` **(I/O & Config Routines)** (Impact: 5.2)
  * `token_types` **(Parameter Forwarders)** (Impact: 2.9)
  * `test_mess` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 183`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser.c_lexer, re, sys, typing, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/cdecl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.877)
- **Top Global Matches:** file_cluster_6: 7.877, file_cluster_4: 9.465, file_cluster_12: 15.736
- **Magnitude:** 163.6 | **LOC:** 202 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.4%), Connectivity (formerly Api Exposure) (1.2%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_expand_in_place` **(Stateful Encapsulated Methods)** (Impact: 30.9)
  * `_explain_type` **(Stateful Encapsulated Methods)** (Impact: 28.5)
    * *Intent:* """Recursively explains a type decl node"""
  * `_find_struct` **(Stateful Encapsulated Methods)** (Impact: 9.0)
    * *Intent:* """Receives a struct name and return declared struct object in file_ast"""
  * `explain_c_declaration` **(Defensive Guards)** (Impact: 7.7)
  * `_find_typedef` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* """Receives a type name and return typedef object in file_ast"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` copy, pycparser, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/c_json.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.15)
- **Top Global Matches:** file_cluster_5: 8.15, file_cluster_7: 10.281, file_cluster_12: 11.156
- **Magnitude:** 162.62 | **LOC:** 216 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (89.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.3%), Connectivity (formerly Api Exposure) (6.4%)
- **Documentation Coverage:** 9.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_dict` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* """Recursively convert an ast into dict representation."""
  * `_convert_to_obj` **(Stateful Encapsulated Methods)** (Impact: 9.2)
    * *Intent:* """ Convert an object in the dict representation into an object. Note: Mutually recursive with from_...
  * `from_dict` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* """Recursively build an ast from dict representation"""
  * `_parse_coord` **(Stateful Encapsulated Methods)** (Impact: 6.2)
    * *Intent:* """Parse coord string (file:line[:column]) into Coord object."""
  * `child_attrs_of` **(Type Conversions)** (Impact: 4.7)
    * *Intent:* """ Given a Node class, get a set of child attrs. Memoized to avoid highly repetitive string manipul...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` json, pycparser, pycparser.c_parser, re, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/tests/c_files/memmgr_with_h.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.788)
- **Top Global Matches:** file_cluster_9: 7.788, file_cluster_12: 8.772, file_cluster_16: 9.418
- **Magnitude:** 160.78 | **LOC:** 351 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.1%), Connectivity (formerly Api Exposure) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memmgr_free` **(Compute Cores)** (Impact: 16.5)
  * `memmgr_alloc` **(Compute Cores)** (Impact: 15.8)
  * `memmgr_print_stats` **(I/O & Config Routines)** (Impact: 8.2)
  * `get_mem_from_pool` **(Stateful Encapsulated Methods)** (Impact: 6.9)
  * `memmgr_init` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/c_files/memmgr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.498)
- **Top Global Matches:** file_cluster_9: 7.498, file_cluster_16: 7.966, file_cluster_12: 8.26
- **Magnitude:** 132.84 | **LOC:** 207 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.1%), Complexity Load (formerly Cognitive Load) (67.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memmgr_free` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* // Scans the free list, starting at freep, looking the the place to insert the // free block. This i...
  * `memmgr_alloc` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* // Allocations are done in 'quantas' of header size. // The search for a free block of adequate size...
  * `get_mem_from_pool` **(Stateful Encapsulated Methods)** (Impact: 6.9)
  * `memmgr_init` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` memmgr.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/tests/c_files/memmgr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.498)
- **Top Global Matches:** file_cluster_9: 7.498, file_cluster_16: 7.966, file_cluster_12: 8.26
- **Magnitude:** 132.84 | **LOC:** 207 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.6%), Connectivity (formerly Api Exposure) (3.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memmgr_free` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* // Scans the free list, starting at freep, looking the the place to insert the // free block. This i...
  * `memmgr_alloc` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* // Allocations are done in 'quantas' of header size. // The search for a free block of adequate size...
  * `get_mem_from_pool` **(Stateful Encapsulated Methods)** (Impact: 6.9)
  * `memmgr_init` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` memmgr.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/c_files/hash.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.085)
- **Top Global Matches:** file_cluster_12: 7.085, file_cluster_15: 8.048, file_cluster_16: 8.054
- **Magnitude:** 119.18 | **LOC:** 201 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (64.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HashCreate` **(Compute Cores)** (Impact: 10.2)
  * `HashRemove` **(Compute Cores)** (Impact: 10.2)
  * `HashPrint` **(Compute Cores)** (Impact: 9.6)
  * `HashDestroy` **(Compute Cores)** (Impact: 7.2)
  * `HashFind` **(Compute Cores)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/pycparser/ast_transforms.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.899)
- **Top Global Matches:** file_cluster_7: 9.899, file_cluster_5: 10.106, file_cluster_14: 10.501
- **Magnitude:** 91.82 | **LOC:** 175 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 24.665; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.4%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fix_switch_cases` **(I/O & Config Routines)** (Impact: 15.5)
    * *Intent:* """The 'case' statements in a 'switch' come out of parsing with one child node, so subsequent statem...
  * `fix_atomic_specifiers` **(Defensive Guards)** (Impact: 11.5)
  * `_fix_atomic_specifiers_once` **(Stateful Encapsulated Methods)** (Impact: 8.5)
  * `_extract_nested_case` **(Stateful Encapsulated Methods)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04459
  * `Imports (Out-Degree: 1):` .c_ast, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pycparser-3.0/tests/test_c_ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_12: 7.266, file_cluster_15: 7.373, file_cluster_13: 8.109
- **Magnitude:** 56.3 | **LOC:** 137 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.4%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_repr` **(I/O & Config Routines)** (Impact: 3.6)
  * `test_scalar_children` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_BinaryOp` **(Annotated & Test Methods)** (Impact: 2.1)
  * `tests_list_children` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_weakref_works_on_nodes` **(Defensive Guards)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser.c_ast, pycparser.c_parser, sys, unittest, weakref
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/pycparser/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.249)
- **Top Global Matches:** file_cluster_15: 7.249, file_cluster_2: 7.808, file_cluster_11: 8.319
- **Magnitude:** 53.16 | **LOC:** 100 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **3**; blast radius 69.524; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_file` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `preprocess_file` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """Preprocess a file using cpp. filename: Name of the file you want to preprocess. cpp_path: cpp_arg...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.524
  * `Betweenness (structural):` 0.000942 | `Closeness (structural):` 0.085464
  * `Imports (Out-Degree: 1):` .c_parser, io, subprocess
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pycparser-3.0/tests/test_general.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.114)
- **Top Global Matches:** file_cluster_13: 6.114, file_cluster_15: 7.476, file_cluster_16: 7.93
- **Magnitude:** 39.66 | **LOC:** 88 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Complexity Load (formerly Cognitive Load) (24.8%), Connectivity (formerly Api Exposure) (7.4%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cpp_funkydir` **(Annotated & Test Methods)** (Impact: 3.5)
    * *Intent:* # This test contains Windows specific path escapes if sys.platform != "win32": return c_files_path =...
  * `test_with_cpp` **(Annotated & Test Methods)** (Impact: 2.4)
  * `_find_file` **(Encapsulated Accessors)** (Impact: 2.1)
    * *Intent:* """Find a c file by name, taking into account the current dir can be in a couple of typical places "...
  * `test_c11_with_cpp` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_no_real_content_after_cpp` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` os, pycparser, sys, tests.test_util, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/tests/test_util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.694)
- **Top Global Matches:** file_cluster_7: 7.694, file_cluster_12: 8.482, file_cluster_5: 9.838
- **Magnitude:** 35.64 | **LOC:** 54 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 6.417; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (39.2%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_exe` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* """Runs the given executable as a subprocess, given the list of arguments. Captures its return code ...
  * `cpp_args` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """Turn args into a suitable format for passing to cpp."""
  * `cpp_path` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* """Path to cpp command."""
  * `_bytes2str` **(Encapsulated Accessors)** (Impact: 1.5)
  * `cpp_supported` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* """Is cpp (the C preprocessor) supported as a native command?"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.417
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011364
  * `Imports (Out-Degree: 0):` os, platform, subprocess, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pycparser-3.0/examples/rewrite_ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.223)
- **Top Global Matches:** file_cluster_2: 4.223, file_cluster_17: 5.6, file_cluster_13: 6.275
- **Magnitude:** 32.28 | **LOC:** 33 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/func_calls.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.068)
- **Top Global Matches:** file_cluster_15: 6.068, file_cluster_11: 7.762, file_cluster_2: 8.043
- **Magnitude:** 30.36 | **LOC:** 47 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.9%), Complexity Load (formerly Cognitive Load) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_FuncCall` **(Defensive Guards)** (Impact: 7.2)
  * `show_func_calls` **(Parameter Forwarders)** (Impact: 1.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/serialize_ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.168)
- **Top Global Matches:** file_cluster_2: 6.168, file_cluster_17: 7.123, file_cluster_13: 7.477
- **Magnitude:** 29.32 | **LOC:** 36 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pickle, pycparser, sys, tempfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/func_defs_add_param.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_14: 7.711, file_cluster_7: 7.839, file_cluster_5: 11.01
- **Magnitude:** 28.82 | **LOC:** 62 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_FuncDecl` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pycparser, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/using_gcc_E_libc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.081)
- **Top Global Matches:** file_cluster_2: 4.081, file_cluster_17: 5.405, file_cluster_13: 6.166
- **Magnitude:** 27.3 | **LOC:** 33 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/examples/using_cpp_libc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.455)
- **Top Global Matches:** file_cluster_2: 4.455, file_cluster_17: 5.647, file_cluster_13: 6.355
- **Magnitude:** 27.24 | **LOC:** 29 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pycparser, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pycparser-3.0/tests/c_files/year.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.392)
- **Top Global Matches:** file_cluster_2: 7.392, file_cluster_15: 7.517, file_cluster_16: 8.182
- **Magnitude:** 25.14 | **LOC:** 61 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.821; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.5%), Connectivity (formerly Api Exposure) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `main` **(I/O & Config Routines)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.821
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` stdbool.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pycparser-3.0/tests/test_c_ast.py` (PYTHON) | Magnitude: 56.3 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pycparser-3.0/examples/func_defs_add_param.py` (PYTHON) | Magnitude: 28.82 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pycparser-3.0/tests/c_files/year.c` (C) | Magnitude: 25.14 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Global State (globals: 7), Print / Console Output (debug_prints: 7), Variable Declarations (core_var_decl: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pycparser-3.0/pycparser/c_parser.py` -> **Severity: 0.136** (Bridge: 0.0014 * Flux: 100.0%)
- `pycparser-3.0/pycparser/__init__.py` -> **Severity: 0.094** (Bridge: 0.0009 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pycparser-3.0/utils/fake_libc_include/_fake_typedefs.h` -> **Severity: 36.9** (Embedded: 0.7102 * Error Risk: 51.9555%)
- `pycparser-3.0/pycparser/c_parser.py` -> **Severity: 5.749** (Embedded: 0.0707 * Error Risk: 81.2784%)
- `pycparser-3.0/pycparser/__init__.py` -> **Severity: 5.607** (Embedded: 0.0855 * Error Risk: 65.6044%)
- `pycparser-3.0/pycparser/c_lexer.py` -> **Severity: 3.903** (Embedded: 0.0501 * Error Risk: 77.892%)
- `pycparser-3.0/pycparser/ast_transforms.py` -> **Severity: 3.567** (Embedded: 0.0446 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pycparser-3.0/pycparser/c_parser.py` -> **Severity: 6904.564** (Blast Radius: 77.101 * Doc Risk: 89.5522%)
- `pycparser-3.0/pycparser/__init__.py` -> **Severity: 3476.2** (Blast Radius: 69.524 * Doc Risk: 50.0%)
- `pycparser-3.0/pycparser/c_lexer.py` -> **Severity: 2164.96** (Blast Radius: 27.062 * Doc Risk: 80.0%)
- `pycparser-3.0/pycparser/ast_transforms.py` -> **Severity: 1644.334** (Blast Radius: 24.665 * Doc Risk: 66.6667%)
- `pycparser-3.0/pycparser/c_generator.py` -> **Severity: 575.076** (Blast Radius: 6.017 * Doc Risk: 95.5752%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 12 literal sites + 1 sites through wrappers = 13

- `func2` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pycparser-3.0/tests/c_files/c11.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1370 call pairs -- scoped 56.0%, unique 0.0%, ambiguous 0.9%, external 43.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1331 | 56.4% | 0.0% | 0.9% | 42.7% |
| c | 39 | 41.0% | 0.0% | 0.0% | 59.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 32 source files by call graph, 132 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pycparser-3.0/pycparser/__init__.py` | 8 | 10 | 10 |
| `pycparser-3.0/pycparser/c_generator.py` | 7 | 10 | 41 |
| `pycparser-3.0/pycparser/c_parser.py` | 7 | 2 | 111 |
| `pycparser-3.0/pycparser/c_lexer.py` | 2 | 11 | 33 |
| `pycparser-3.0/pycparser/ast_transforms.py` | 1 | 2 | 9 |

| Header | Files that include it |
|---|---|
| `pycparser-3.0/utils/fake_libc_include/_fake_defines.h` | 125 |
| `pycparser-3.0/utils/fake_libc_include/_fake_typedefs.h` | 125 |
| `pycparser-3.0/utils/fake_libc_include/stdio.h` | 3 |
| `pycparser-3.0/utils/fake_libc_include/stdlib.h` | 3 |
| `pycparser-3.0/utils/fake_libc_include/X11/_X11_fake_defines.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| setuptools | 1 | 1 | 0 |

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
