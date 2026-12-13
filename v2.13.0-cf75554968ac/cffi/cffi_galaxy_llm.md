# ARCHITECTURAL_BRIEF: cffi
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
- **Scope:** 178 analyzed artifact(s), 41386 LOC.
- **Load-bearing artifact:** `cffi-2.0.0/src/cffi/api.py` -- 60 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `cffi-2.0.0/src/c/_cffi_backend.c` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `cffi-2.0.0/src/c/_cffi_backend.c` at magnitude 5912.56 (structural weight, not risk).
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
| Total Artifacts | 200 |
| Analyzed Artifacts (Scanned) | 178 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 41386 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4822 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2787 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4307 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 22 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 122 | 25832 | 68.5% |
| C | 45 | 15272 | 25.3% |
| PLAINTEXT | 7 | 0 | 3.9% |
| MARKDOWN | 1 | 0 | 0.6% |
| MAKEFILE | 1 | 70 | 0.6% |
| BATCH | 1 | 96 | 0.6% |
| ASSEMBLY | 1 | 116 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 178 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 27%, Large Core Modules (2) 20%, Data / Markup / Trivial 15%, Encapsulated Accessors Files 13%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 170 | 95.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 4.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.rst`: 12x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cleanup`: 1x Excluded (Unsupported Extension: '.cleanup')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 195 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.lib`: 1x Excluded (Explicitly Denied Extension: '.lib')
- `.obj`: 1x Excluded (Explicitly Denied Extension: '.obj')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.2 | 28.1 | 13.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.2 | 48.7 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 90.1 | 13.0 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1989 | 66 | 17 | `cffi-2.0.0/src/c/test_c.py` |
| cleanup | 444 | 48 | 3 | `cffi-2.0.0/src/c/test_c.py` |
| guards | 6417 | 103 | 66 | `cffi-2.0.0/src/c/test_c.py` |
| danger | 1326 | 91 | 11 | `cffi-2.0.0/src/c/test_c.py` |
| concurrency | 52 | 22 | 1 | `cffi-2.0.0/src/cffi/_embedding.h` |
| connectivity | 2422 | 112 | 34 | `cffi-2.0.0/src/c/test_c.py` |
| io | 180 | 34 | 4 | `cffi-2.0.0/testing/cffi1/test_zdist.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 44 | 12 | 0 | `cffi-2.0.0/src/c/ffi_obj.c` |
| time | 2 | 1 | 0 | `cffi-2.0.0/testing/embedding/perf-test.c` |
| serialization | 0 | 0 | 0 | - |
| regex | 37 | 7 | 0 | `cffi-2.0.0/src/cffi/cparser.py` |
| events | 34 | 2 | 0 | `cffi-2.0.0/demo/cffi-cocoa.py` |
| tests | 2428 | 37 | 14 | `cffi-2.0.0/src/c/test_c.py` |
| docs | 51 | 16 | 0 | `cffi-2.0.0/src/cffi/api.py` |
| debt | 243 | 77 | 5 | `cffi-2.0.0/doc/Makefile` |
| mutation | 18074 | 155 | 238 | `cffi-2.0.0/src/c/test_c.py` |
| dead_code | 1074 | 60 | 10 | `cffi-2.0.0/src/c/test_c.py` |
| credential | 0 | 0 | 0 | - |
| threat | 27 | 5 | 0 | `cffi-2.0.0/demo/manual2.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.75**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `cffi-2.0.0/testing/cffi1/test_zdist.py` (Hits: 21)
- `cffi-2.0.0/src/cffi/recompiler.py` (Hits: 12)
- `cffi-2.0.0/testing/cffi1/test_dlopen.py` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **api.py** (`cffi-2.0.0/src/cffi/api.py`) — 60 inbound connections
2. **__init__.py** (`cffi-2.0.0/src/cffi/__init__.py`) — 57 inbound connections
3. **udir.py** (`cffi-2.0.0/testing/udir.py`) — 14 inbound connections
4. **error.py** (`cffi-2.0.0/src/cffi/error.py`) — 13 inbound connections
5. **support.py** (`cffi-2.0.0/testing/support.py`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_cffi_backend.c** (`cffi-2.0.0/src/c/_cffi_backend.c`) — 21 outbound dependencies
2. **test_c.py** (`cffi-2.0.0/src/c/test_c.py`) — 20 outbound dependencies
3. **test_verify.py** (`cffi-2.0.0/testing/cffi0/test_verify.py`) — 18 outbound dependencies
4. **api.py** (`cffi-2.0.0/src/cffi/api.py`) — 17 outbound dependencies
5. **test_function.py** (`cffi-2.0.0/testing/cffi0/test_function.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `b_complete_struct_or_union_lock_held` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/_cffi_backend.c`) -> Impact: **232.8** | LOC: 370
- `search_standard_typename` **(Compute Cores)** (@ `cffi-2.0.0/src/c/parse_c_type.c`) -> Impact: **186.0** | LOC: 117
- `b_unpack` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/_cffi_backend.c`) -> Impact: **129.2** | LOC: 145
- `convert_from_object` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/_cffi_backend.c`) -> Impact: **120.8** | LOC: 177
  * *Intent:* primitive type anyway). */
- `parse_complete` **(Compute Cores)** (@ `cffi-2.0.0/src/c/parse_c_type.c`) -> Impact: **117.8** | LOC: 207
- `parse_sequel` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/parse_c_type.c`) -> Impact: **108.0** | LOC: 220
- `realize_c_type_or_func_now` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/realize_c_type.c`) -> Impact: **105.4** | LOC: 230
- `cdata_call` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/_cffi_backend.c`) -> Impact: **104.4** | LOC: 208
- `lib_build_and_cache_attr` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/c/lib_obj.c`) -> Impact: **103.7** | LOC: 234
- `recompile` **(Many-Argument Workhorses)** (@ `cffi-2.0.0/src/cffi/recompiler.py`) -> Impact: **100.7** | LOC: 68

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cffi-2.0.0/src/c` | 19 | 14062.66 | 64.27% | 9.05% |
| `cffi-2.0.0/src/cffi` | 22 | 9633.54 | 53.26% | 14.19% |
| `cffi-2.0.0/testing/cffi1` | 16 | 5648.68 | 26.96% | 0.0% |
| `cffi-2.0.0/testing/cffi0` | 19 | 5099.24 | 20.7% | 0.0% |
| `cffi-2.0.0/demo` | 35 | 1885.18 | 23.39% | 9.68% |
| `cffi-2.0.0/testing/embedding` | 25 | 874.78 | 16.18% | 0.0% |
| `cffi-2.0.0/src/c/libffi_x86_x64` | 9 | 732.62 | 18.11% | 27.74% |
| `cffi-2.0.0/testing` | 4 | 299.66 | 24.49% | 0.0% |
| `cffi-2.0.0` | 5 | 197.24 | 14.53% | 3.67% |
| `cffi-2.0.0/src/c/libffi_arm64/include` | 3 | 98.48 | 0.0% | 20.75% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cffi-2.0.0/demo/_curses.py` -> **99.9998%** Exposure
- `cffi-2.0.0/demo/pyobj.py` -> **99.9968%** Exposure
- `cffi-2.0.0/src/c/libffi_x86_x64/win32.c` -> **99.9596%** Exposure
- `cffi-2.0.0/src/c/test_c.py` -> **99.9019%** Exposure
- `cffi-2.0.0/src/c/libffi_x86_x64/prep_cif.c` -> **83.4916%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cffi-2.0.0/demo/_curses.py` -> **100.0%** Exposure
- `cffi-2.0.0/demo/api.py` -> **100.0%** Exposure
- `cffi-2.0.0/demo/bsdopendirtype.py` -> **100.0%** Exposure
- `cffi-2.0.0/demo/cffi-cocoa.py` -> **100.0%** Exposure
- `cffi-2.0.0/demo/fastcsv.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cffi-2.0.0/src/c/test_c.py` -> **231** Orphaned Functions | **6** Duplicates
- `cffi-2.0.0/testing/cffi1/test_verify1.py` -> **157** Orphaned Functions | **0** Duplicates
- `cffi-2.0.0/testing/cffi1/test_new_ffi_1.py` -> **125** Orphaned Functions | **5** Duplicates
- `cffi-2.0.0/demo/_curses.py` -> **69** Orphaned Functions | **0** Duplicates
- `cffi-2.0.0/testing/cffi0/test_parsing.py` -> **49** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `611` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `cffi-2.0.0/src/c/_cffi_backend.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.553)
- **Top Global Matches:** file_cluster_4: 8.553, file_cluster_6: 9.578, file_cluster_12: 14.103
- **Magnitude:** 5912.56 | **LOC:** 8322 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 2.524; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `b_complete_struct_or_union_lock_held` **(Many-Argument Workhorses)** (Impact: 232.8)
  * `b_unpack` **(Many-Argument Workhorses)** (Impact: 129.2)
  * `convert_from_object` **(Many-Argument Workhorses)** (Impact: 120.8)
    * *Intent:* primitive type anyway). */
  * `cdata_call` **(Many-Argument Workhorses)** (Impact: 104.4)
  * `do_cast` **(Many-Argument Workhorses)** (Impact: 92.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 742 instances
* *State Mutation (weighted view):* 2349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1266`, Structural Keywords (return/def/void/export) `structural_boundaries: 951`, Calls & Signatures With Arguments `args: 543`, Function Declarations `func_start: 230`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 221`, State Mutation `state_mutation: 865`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` _cffi_errors.h, Python.h, alloca.h, cffi1_module.c, dlfcn.h, errno.h, ffi.h, file_emulator.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/src/c/test_c.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.649)
- **Top Global Matches:** file_cluster_7: 9.649, file_cluster_12: 10.213, file_cluster_5: 10.98
- **Magnitude:** 3143.48 | **LOC:** 4543 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 2.524; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (82.6%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 99.2661% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_bitfield_details` **(Defensive Guards)** (Impact: 33.6)
  * `_test_wchar_variant` **(Defensive Guards)** (Impact: 30.7)
  * `test_buffer` **(Defensive Guards)** (Impact: 21.4)
  * `find_and_load_library` **(Defensive Guards)** (Impact: 16.3)
  * `_assert_unraisable` **(Stateful Encapsulated Methods)** (Impact: 15.3)
    * *Intent:* """Assert that a given sys.unraisablehook interaction occurred (or did not occur, if error_type is N...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 265 instances
* *State Mutation (weighted view):* 1985
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 1744`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 275`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 417`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1455`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 231`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 268`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1181`, Documentation Blocks `doc: 2`, Test Assertions `test: 543`, Resource Cleanup (close/free/dispose) `cleanup: 139`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __builtin__, __future__, _cffi_backend, _weakref, array, builtins, contextlib, ctypes.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/src/cffi/recompiler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.744)
- **Top Global Matches:** file_cluster_4: 6.744, file_cluster_12: 8.176, file_cluster_16: 8.398
- **Magnitude:** 1974.14 | **LOC:** 1599 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 17.555; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recompile` **(Many-Argument Workhorses)** (Impact: 100.7)
  * `_struct_ctx` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `_generate_cpy_function_decl` **(Many-Argument Workhorses)** (Impact: 78.0)
  * `write_c_source_to_f` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `_convert_expr_from_c` **(Stateful Encapsulated Methods)** (Impact: 35.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 288 instances
* *State Mutation (weighted view):* 954
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 378`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 58`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.555
  * `Betweenness (structural):` 0.004299 | `Closeness (structural):` 0.214625
  * `Imports (Out-Degree: 5):` .cffi_opcode, .error, .ffiplatform, .model, cffi._shimmed_dist_utils, io, os, sys...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi0/test_verify.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.454)
- **Top Global Matches:** file_cluster_11: 8.454, file_cluster_12: 8.508, file_cluster_15: 8.569
- **Magnitude:** 1646.38 | **LOC:** 2589 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 14.89; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (78.4%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_all_integer_and_float_types` **(Defensive Guards)** (Impact: 16.7)
  * `_check_field_match` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `_test_various_calls` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `test_longdouble_precision` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* # Test that we don't loose any precision of 'long double' when # passing through Python and CFFI. ff...
  * `test_global_const_int_size` **(Type Conversions)** (Impact: 8.0)
    * *Intent:* # integer constants: ignore the declared type, always just use the value for value in [-2**63, -2**3...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 188 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 937
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 587`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 561`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 183`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 330`, Test Assertions `test: 271`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.89
  * `Betweenness (structural):` 0.004269 | `Closeness (structural):` 0.078444
  * `Imports (Out-Degree: 8):` _thread, cffi, cffi.backend_ctypes, cffi.verifier, distutils.ccompiler, gc, math, os...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/cffi/backend_ctypes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.164)
- **Top Global Matches:** file_cluster_12: 8.164, file_cluster_4: 8.24, file_cluster_16: 8.308
- **Magnitude:** 1615.16 | **LOC:** 1122 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 6.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `complete_struct_or_union` **(Many-Argument Workhorses)** (Impact: 89.5)
  * `new_primitive_type` **(Stateful Encapsulated Methods)** (Impact: 83.9)
  * `new_array_type` **(Stateful Encapsulated Methods)** (Impact: 78.0)
  * `new_pointer_type` **(Stateful Encapsulated Methods)** (Impact: 61.9)
  * `new_function_type` **(Stateful Encapsulated Methods)** (Impact: 58.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 604
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 140`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 256`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.061
  * `Betweenness (structural):` 9.1e-05 | `Closeness (structural):` 0.060994
  * `Imports (Out-Degree: 1):` .model, ctypes, ctypes.util, operator, sys, traceback, weakref
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi1/test_verify1.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_12: 8.103, file_cluster_11: 8.436, file_cluster_15: 8.565
- **Magnitude:** 1583.44 | **LOC:** 2388 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 2.953; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.8%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 99.446% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_all_integer_and_float_types` **(Defensive Guards)** (Impact: 16.7)
  * `_check_field_match` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `_test_various_calls` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `test_longdouble_precision` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* # Test that we don't loose any precision of 'long double' when # passing through Python and CFFI. ff...
  * `test_global_const_int_size` **(Type Conversions)** (Impact: 8.0)
    * *Intent:* # integer constants: ignore the declared type, always just use the value for value in [-2**63, -2**3...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 187 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 917
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 543`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 157`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 171`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 313`, Documentation Blocks `doc: 1`, Test Assertions `test: 256`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.953
  * `Betweenness (structural):` 0.000123 | `Closeness (structural):` 0.00565
  * `Imports (Out-Degree: 7):` _cffi_backend, _thread, cffi, distutils.ccompiler, gc, math, os, platform...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi0/backend_tests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.052)
- **Top Global Matches:** file_cluster_12: 8.052, file_cluster_15: 8.996, file_cluster_11: 9.676
- **Magnitude:** 1341.66 | **LOC:** 2037 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 4.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.2%), Guard Balance (formerly Safety Score) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wchar_t` **(Defensive Guards)** (Impact: 16.8)
  * `_test_int_type` **(Type Conversions)** (Impact: 13.9)
  * `test_integer_ranges` **(Compute Cores)** (Impact: 8.0)
  * `test_wchar_cast` **(Type Conversions)** (Impact: 7.8)
  * `test_init_once_multithread` **(Defensive Guards)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 731
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 909`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 603`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 162`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 663`, Test Assertions `test: 253`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.734
  * `Betweenness (structural):` 0.000615 | `Closeness (structural):` 0.022599
  * `Imports (Out-Degree: 3):` _thread, array, cffi, ctypes, ctypes.util, gc, io, os...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/cffi/cparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.609)
- **Top Global Matches:** file_cluster_6: 8.609, file_cluster_4: 8.637, file_cluster_12: 14.447
- **Magnitude:** 1322.74 | **LOC:** 1016 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 10.88; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_struct_union_enum_type` **(Many-Argument Workhorses)** (Impact: 89.1)
    * *Intent:* # First, a level of caching on the exact 'type' node of the AST. # This is obscure, but needed becau...
  * `_get_type_and_quals` **(Many-Argument Workhorses)** (Impact: 81.1)
  * `_parse_constant` **(Stateful Encapsulated Methods)** (Impact: 71.6)
    * *Intent:* # for now, limited to expressions that are an immediate number # or positive/negative number if isin...
  * `_parse_decl` **(Stateful Encapsulated Methods)** (Impact: 45.8)
  * `_internal_parse` **(Stateful Encapsulated Methods)** (Impact: 36.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 200 instances
* *State Mutation (weighted view):* 657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 257`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.88
  * `Betweenness (structural):` 0.002536 | `Closeness (structural):` 0.198089
  * `Imports (Out-Degree: 5):` ._pycparser, .commontypes, .error, .model, _thread, pycparser, pycparser.lextab, pycparser.yacctab...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi1/test_recompiler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 9.312)
- **Top Global Matches:** file_cluster_11: 9.312, file_cluster_15: 9.497, file_cluster_12: 9.529
- **Magnitude:** 1288.4 | **LOC:** 2582 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 4.837; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (76.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.3%), Guard Balance (formerly Safety Score) (36.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `test_macro_check_value` **(I/O & Config Routines)** (Impact: 13.9)
    * *Intent:* # the value '-0x80000000' in C sources does not have a clear meaning # to me; it appears to have a d...
  * `test_win32_calling_convention_0` **(Annotated & Test Methods)** (Impact: 6.3)
  * `test_win32_calling_convention_3` **(I/O & Config Routines)** (Impact: 6.0)
  * `test_macro_var_callback` **(Annotated & Test Methods)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 744`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 198`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 513`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 198`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 465`, Test Assertions `test: 271`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.837
  * `Betweenness (structural):` 0.00168 | `Closeness (structural):` 0.138274
  * `Imports (Out-Degree: 5):` _CFFI_test_import_from_lib.lib, cffi, distutils.ccompiler, importlib, math, os, pytest, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi1/test_new_ffi_1.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.129)
- **Top Global Matches:** file_cluster_12: 8.129, file_cluster_15: 9.015, file_cluster_11: 9.716
- **Magnitude:** 1086.94 | **LOC:** 1843 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.524; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.6%), Guard Balance (formerly Safety Score) (23.7%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wchar_t` **(Defensive Guards)** (Impact: 16.7)
  * `_test_int_type` **(Type Conversions)** (Impact: 13.9)
  * `test_import_from_lib` **(Defensive Guards)** (Impact: 8.3)
  * `test_integer_ranges` **(Compute Cores)** (Impact: 8.0)
  * `test_wchar_cast` **(Type Conversions)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 538
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 862`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 444`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 125`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 145`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 636`, Test Assertions `test: 232`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` _test_import_from_lib.lib, array, cffi, cffi.cffi_opcode, cffi.recompiler, ctypes, gc, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/src/c/parse_c_type.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.631)
- **Top Global Matches:** file_cluster_6: 8.631, file_cluster_8: 9.115, file_cluster_4: 16.648
- **Magnitude:** 985.76 | **LOC:** 850 | **CtrlFlow:** 45.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search_standard_typename` **(Compute Cores)** (Impact: 186.0)
  * `parse_complete` **(Compute Cores)** (Impact: 117.8)
  * `parse_sequel` **(Many-Argument Workhorses)** (Impact: 108.0)
  * `next_token` **(Compute Cores)** (Impact: 94.8)
  * `search_sorted` **(Stateful Encapsulated Methods)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 373
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 133`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.809
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.007533
  * `Imports (Out-Degree: 1):` parse_c_type.h, assert.h, errno.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/demo/_curses.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.34)
- **Top Global Matches:** file_cluster_15: 6.34, file_cluster_16: 6.615, file_cluster_11: 7.708
- **Magnitude:** 964.3 | **LOC:** 1081 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.524; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_args` **(Stateful Encapsulated Methods)** (Impact: 15.4)
  * `setupterm` **(Compute Cores)** (Impact: 15.0)
  * `getkey` **(Compute Cores)** (Impact: 14.8)
  * `_setup` **(I/O & Config Routines)** (Impact: 14.2)
  * `addnstr` **(Many-Argument Workhorses)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 406
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 184`, Commented-Out Code `dead_code: 30`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 75`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` _curses_cffi, functools, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/src/cffi/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.965)
- **Top Global Matches:** file_cluster_12: 6.965, file_cluster_4: 8.995, file_cluster_16: 9.645
- **Magnitude:** 937.28 | **LOC:** 968 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **17**; blast radius 98.315; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%), Complexity Load (formerly Cognitive Load) (50.9%)
- **Documentation Coverage:** 68.2927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_make_ffi_library` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `_apply_embedding_fix` **(Defensive Guards)** (Impact: 31.9)
    * *Intent:* # must include an argument like "-lpython2.7" for the compiler def ensure(key, value): lst = kwds.se...
  * `_load_backend_lib` **(Stateful Encapsulated Methods)** (Impact: 25.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.0)
    * *Intent:* """Create an FFI instance. The 'backend' argument is used to select a non-default backend, mostly fo...
  * `_cdef` **(Stateful Encapsulated Methods)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 393
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 54`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 25`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 98.315
  * `Betweenness (structural):` 0.039154 | `Closeness (structural):` 0.352599
  * `Imports (Out-Degree: 10):` .__version__, .cparser, .error, .lock, .model, .pkgconfig, .recompiler, .verifier...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/cffi/vengine_gen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.327)
- **Top Global Matches:** file_cluster_12: 6.327, file_cluster_16: 7.157, file_cluster_15: 8.402
- **Magnitude:** 808.0 | **LOC:** 680 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_struct_or_union_decl` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `_loaded_gen_function` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `_generate_gen_function_decl` **(Stateful Encapsulated Methods)** (Impact: 26.2)
    * *Intent:* # ---------- # function declarations
  * `_generate_gen_const` **(Many-Argument Workhorses)** (Impact: 23.0)
    * *Intent:* # ---------- # constants, likely declared with '#define'
  * `_load_constant` **(Stateful Encapsulated Methods)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 418
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 178`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.314
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.145799
  * `Imports (Out-Degree: 2):` .error, .model, os, sys, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/c/ffi_obj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_4: 6.815, file_cluster_16: 9.194, file_cluster_12: 9.588
- **Magnitude:** 801.98 | **LOC:** 1246 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ffi_type` **(Many-Argument Workhorses)** (Impact: 66.2)
  * `ffi_init_once` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `ffi_getctype` **(Stateful Encapsulated Methods)** (Impact: 32.8)
  * `ffi_fetch_int_constant` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `ffi_addressof` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* static PyObject *address_of_global_var(PyObject *args); /* forward */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 143`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.809
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.007533
  * `Imports (Out-Degree: 3):` misc_thread_common.h, misc_thread_posix.h, misc_win32.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/cffi/vengine_cpy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.312)
- **Top Global Matches:** file_cluster_16: 6.312, file_cluster_12: 7.14, file_cluster_15: 8.063
- **Magnitude:** 760.1 | **LOC:** 1088 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_cpy_function_decl` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `_generate_cpy_const` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* # ---------- # constants, likely declared with '#define'
  * `_generate_struct_or_union_decl` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_convert_expr_from_c` **(Stateful Encapsulated Methods)** (Impact: 28.1)
  * `_convert_funcarg_to_c` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* # ----------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 133`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.314
  * `Betweenness (structural):` 0.001633 | `Closeness (structural):` 0.145799
  * `Imports (Out-Degree: 3):` ._imp_emulation, .error, .model, sys, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/c/realize_c_type.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.007)
- **Top Global Matches:** file_cluster_6: 9.007, file_cluster_4: 12.761, file_cluster_8: 16.632
- **Magnitude:** 697.42 | **LOC:** 903 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 2.962; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%), Complexity Load (formerly Cognitive Load) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `realize_c_type_or_func_now` **(Many-Argument Workhorses)** (Impact: 105.4)
  * `_realize_c_struct_or_union` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `do_realize_lazy_struct_lock_held` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `build_primitive_type` **(Stateful Encapsulated Methods)** (Impact: 21.5)
  * `realize_global_int` **(Type Conversions)** (Impact: 21.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 123`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.962
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.011299
  * `Imports (Out-Degree: 2):` misc_thread_posix.h, misc_win32.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/cffi/model.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.036)
- **Top Global Matches:** file_cluster_12: 6.036, file_cluster_15: 7.731, file_cluster_16: 8.955
- **Magnitude:** 692.16 | **LOC:** 619 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **5**; blast radius 31.436; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Connectivity (formerly Api Exposure) (90.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finish_backend_type` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `build_baseinttype` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `enumfields` **(Defensive Guards)** (Impact: 14.5)
  * `get_c_name` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 162`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.436
  * `Betweenness (structural):` 0.000536 | `Closeness (structural):` 0.241721
  * `Imports (Out-Degree: 2):` .error, .lock, types, warnings, weakref
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/c/lib_obj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.943)
- **Top Global Matches:** file_cluster_4: 7.943, file_cluster_12: 9.743, file_cluster_16: 10.337
- **Magnitude:** 483.04 | **LOC:** 738 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.962; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lib_build_and_cache_attr` **(Many-Argument Workhorses)** (Impact: 103.7)
  * `lib_build_cpython_func` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `lib_getattr` **(Stateful Encapsulated Methods)** (Impact: 18.1)
  * `address_of_global_var` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `_lib_dir1` **(Stateful Encapsulated Methods)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 82`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.962
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011299
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/c/cdlopen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_4: 7.309, file_cluster_6: 9.368, file_cluster_16: 12.609
- **Magnitude:** 447.82 | **LOC:** 363 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.809; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffiobj_init` **(Many-Argument Workhorses)** (Impact: 86.3)
  * `ffi_dlclose` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `cdlopen_fetch` **(Stateful Encapsulated Methods)** (Impact: 7.0)
    * *Intent:* /* ffi.dlopen() interface with dlopen()/dlsym()/dlclose() */
  * `cdlopen_close` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `ffi_dlopen` **(Stateful Encapsulated Methods)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 316
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 116`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.809
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007533
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi0/test_function.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.51)
- **Top Global Matches:** file_cluster_13: 7.51, file_cluster_11: 7.711, file_cluster_15: 7.748
- **Magnitude:** 431.1 | **LOC:** 570 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 2.831; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.6%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_explicit_cdecl_stdcall` **(Defensive Guards)** (Impact: 14.0)
  * `test_stdcall_only_on_windows` **(Defensive Guards)** (Impact: 7.6)
  * `test_vararg` **(Type Conversions)** (Impact: 7.3)
  * `test_free_callback_cycle` **(Annotated & Test Methods)** (Impact: 6.8)
  * `test_function_with_struct_argument` **(Defensive Guards)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 142`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 42`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Test Assertions `test: 72`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.831
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.00565
  * `Imports (Out-Degree: 6):` .backend_tests, StringIO, cffi, cffi.backend_ctypes, ctypes.util, distutils.ccompiler, functools, gc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/src/c/libffi_x86_x64/ffi.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.954)
- **Top Global Matches:** file_cluster_3: 15.954, file_cluster_1: 33.614, file_cluster_8: 37.096
- **Magnitude:** 415.06 | **LOC:** 496 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 3.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%), Complexity Load (formerly Cognitive Load) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffi_prep_closure_loc` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `ffi_closure_SYSV` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `ffi_prep_args` **(Many-Argument Workhorses)** (Impact: 40.8)
    * *Intent:* /*@-exportheader@*/
  * `ffi_prep_cif_machdep` **(Compute Cores)** (Impact: 26.1)
    * *Intent:* /* Perform machine dependent cif processing */
  * `ffi_prep_incoming_args_SYSV` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* /*@-exportheader@*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 68`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.436
  * `Betweenness (structural):` 0.000128 | `Closeness (structural):` 0.011299
  * `Imports (Out-Degree: 3):` ffi.h, ffi_common.h, stdlib.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cffi-2.0.0/testing/cffi1/test_ffi_obj.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.05)
- **Top Global Matches:** file_cluster_12: 7.05, file_cluster_15: 9.007, file_cluster_11: 9.133
- **Magnitude:** 408.76 | **LOC:** 537 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.524; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.4%), Guard Balance (formerly Safety Score) (38.7%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_init_once_multithread_failure` **(Defensive Guards)** (Impact: 6.2)
  * `test_ffi_new_allocator_1` **(I/O & Config Routines)** (Impact: 5.9)
  * `test_init_once_multithread` **(Interface Declarations)** (Impact: 5.2)
  * `test_ffi_new_allocator_2` **(Defensive Guards)** (Impact: 4.6)
  * `test_ffi_docstrings` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* # check that all methods of the FFI class have a docstring. check_type = type(_cffi1_backend.FFI.new...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 157`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _cffi_backend, _thread, array, gc, pytest, sys, thread, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/testing/cffi0/test_ffi_backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.539)
- **Top Global Matches:** file_cluster_12: 7.539, file_cluster_15: 8.334, file_cluster_13: 9.189
- **Magnitude:** 390.44 | **LOC:** 645 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.524; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.0%), Complexity Load (formerly Cognitive Load) (36.4%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* # NOTE: 'expected_*' is the numbers expected from GCC. # The numbers expected from MSVC are not expl...
  * `test_all_primitives` **(I/O & Config Routines)** (Impact: 5.3)
  * `test_char32_t` **(Defensive Guards)** (Impact: 5.1)
  * `test_memmove` **(Type Conversions)** (Impact: 4.9)
  * `test_ffi_new_allocator_2` **(Defensive Guards)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 133`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Test Assertions `test: 74`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` _cffi_backend, array, cffi, gc, platform, pytest, sys, testing.cffi0...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cffi-2.0.0/src/cffi/verifier.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.718)
- **Top Global Matches:** file_cluster_16: 6.718, file_cluster_12: 7.354, file_cluster_15: 7.722
- **Magnitude:** 360.34 | **LOC:** 307 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 16.405; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Complexity Load (formerly Cognitive Load) (61.1%)
- **Documentation Coverage:** 70.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.8)
  * `cleanup_tmpdir` **(Defensive Guards)** (Impact: 22.3)
    * *Intent:* """Clean up the temporary directory by removing all files in it called `_cffi_*.{c,so}` as well as t...
  * `_locate_engine_class` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `make_relative_to` **(Defensive Guards)** (Impact: 14.7)
  * `_write_source` **(Stateful Encapsulated Methods)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 71`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 13`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.405
  * `Betweenness (structural):` 0.008291 | `Closeness (structural):` 0.20988
  * `Imports (Out-Degree: 5):` .__version_verifier_modules__, .error, .ffiplatform, .vengine_cpy, .vengine_gen, _cffi_backend, binascii, imp...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `cffi-2.0.0/testing/cffi0/test_unicode_literals.py` (PYTHON) | Magnitude: 54.22 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34), State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 21)
- `cffi-2.0.0/testing/cffi0/test_verify.py` (PYTHON) | Magnitude: 1646.38 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1547), Structural Keywords (return/def/void/export) (structural_boundaries: 587), State Mutation (state_mutation: 561), Variable Declarations (core_var_decl: 531)
- `cffi-2.0.0/testing/cffi1/test_recompiler.py` (PYTHON) | Magnitude: 1288.4 | Delta: **0.185** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1633), Structural Keywords (return/def/void/export) (structural_boundaries: 744), State Mutation (state_mutation: 513), Variable Declarations (core_var_decl: 489)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `cffi-2.0.0/testing/cffi0/callback_in_thread.py` (PYTHON) | Magnitude: 18.1 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)
- `cffi-2.0.0/src/cffi/backend_ctypes.py` (PYTHON) | Magnitude: 1615.16 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 941), Structural Keywords (return/def/void/export) (structural_boundaries: 322), State Mutation (state_mutation: 256), Variable Declarations (core_var_decl: 217)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `cffi-2.0.0/demo/fastcsv.py` (PYTHON) | Magnitude: 43.58 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `cffi-2.0.0/testing/cffi0/test_zdistutils.py` (PYTHON) | Magnitude: 239.8 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), Variable Declarations (core_var_decl: 100), snake_case Names (design_snake_case: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 89)
- `cffi-2.0.0/testing/cffi0/test_platform.py` (PYTHON) | Magnitude: 12.2 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 14), Defensive Checks (assert/try/guards) (safety: 10), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `cffi-2.0.0/src/c/cglob.c` (C) | Magnitude: 62.98 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Pointers & Addressing (pointers: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 10)
- `cffi-2.0.0/testing/embedding/test_thread.py` (PYTHON) | Magnitude: 58.36 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22), State Mutation (state_mutation: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `cffi-2.0.0/testing/cffi1/test_dlopen.py` (PYTHON) | Magnitude: 73.68 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `cffi-2.0.0/src/cffi/cparser.py` (PYTHON) | Magnitude: 1322.74 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 771), State Mutation (state_mutation: 257), Structural Keywords (return/def/void/export) (structural_boundaries: 229), Branches & Conditionals (branch: 216)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `cffi-2.0.0/src/c/call_python.c` (C) | Magnitude: 151.9 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Pointers & Addressing (pointers: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 31)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cffi-2.0.0/src/cffi/api.py` -> **Severity: 3.915** (Bridge: 0.0392 * Flux: 100.0%)
- `cffi-2.0.0/src/cffi/verifier.py` -> **Severity: 0.829** (Bridge: 0.0083 * Flux: 100.0%)
- `cffi-2.0.0/src/cffi/recompiler.py` -> **Severity: 0.43** (Bridge: 0.0043 * Flux: 100.0%)
- `cffi-2.0.0/src/cffi/cparser.py` -> **Severity: 0.254** (Bridge: 0.0025 * Flux: 100.0%)
- `cffi-2.0.0/src/cffi/pkgconfig.py` -> **Severity: 0.236** (Bridge: 0.0024 * Flux: 99.9998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `cffi-2.0.0/src/cffi/api.py` -> **Severity: 25.348** (Embedded: 0.3526 * Error Risk: 71.8891%)
- `cffi-2.0.0/src/cffi/model.py` -> **Severity: 18.964** (Embedded: 0.2417 * Error Risk: 78.4527%)
- `cffi-2.0.0/src/cffi/__init__.py` -> **Severity: 18.203** (Embedded: 0.3491 * Error Risk: 52.1415%)
- `cffi-2.0.0/src/cffi/recompiler.py` -> **Severity: 16.718** (Embedded: 0.2146 * Error Risk: 77.8946%)
- `cffi-2.0.0/src/cffi/verifier.py` -> **Severity: 15.98** (Embedded: 0.2099 * Error Risk: 76.1388%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `cffi-2.0.0/src/cffi/error.py` -> **Severity: 8825.0** (Blast Radius: 88.25 * Doc Risk: 100.0%)
- `cffi-2.0.0/src/cffi/api.py` -> **Severity: 6714.197** (Blast Radius: 98.315 * Doc Risk: 68.2927%)
- `cffi-2.0.0/src/cffi/model.py` -> **Severity: 3143.6** (Blast Radius: 31.436 * Doc Risk: 100.0%)
- `cffi-2.0.0/src/cffi/recompiler.py` -> **Severity: 1755.5** (Blast Radius: 17.555 * Doc Risk: 100.0%)
- `cffi-2.0.0/testing/cffi0/test_verify.py` -> **Severity: 1489.0** (Blast Radius: 14.89 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 126 literal sites + 10 sites through wrappers = 136
- **`memory_alloc`:** 19 literal sites + 1 sites through wrappers = 20
- **`panics_and_aborts`:** 277 literal sites + 37 sites through wrappers = 314

- `error` (function, panics_and_aborts, primitive): 33 call sites in 2 files -- `cffi-2.0.0/src/cffi/setuptools_ext.py`
- `add1` (function, debug_prints, primitive): 10 call sites in 6 files -- `cffi-2.0.0/demo/api.py`
- `_posix_error` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `cffi-2.0.0/demo/bsdopendirtype.py`
- `_make_cffi_tls` (function, memory_alloc, primitive): 1 call sites in 1 files -- `cffi-2.0.0/src/c/misc_thread_posix.h`
- `_posix_error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `cffi-2.0.0/demo/recopendirtype.py`
- `otherfunc` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `cffi-2.0.0/testing/cffi0/test_ffi_backend.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 12513 call pairs -- scoped 40.6%, unique 0.0%, ambiguous 4.6%, external 54.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 10222 | 45.1% | 0.0% | 5.6% | 49.2% |
| c | 2290 | 20.3% | 0.2% | 0.1% | 79.5% |
| assembly | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 97 source files by call graph, 20 headers by include count, 61 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `cffi-2.0.0/src/cffi/api.py` | 70 (+5 possible) | 940 | 950 |
| `cffi-2.0.0/src/cffi/backend_ctypes.py` | 11 (+6 possible) | 31 | 401 |
| `cffi-2.0.0/src/cffi/model.py` | 11 | 88 | 112 |
| `cffi-2.0.0/testing/support.py` | 9 | 18 | 8 |
| `cffi-2.0.0/src/cffi/verifier.py` | 8 (+6 possible) | 22 | 23 |

| Header | Files that include it |
|---|---|
| `cffi-2.0.0/src/c/libffi_x86_x64/ffi.h` | 4 |
| `cffi-2.0.0/src/c/libffi_x86_x64/ffi_common.h` | 4 |
| `cffi-2.0.0/src/c/misc_thread_common.h` | 4 |
| `cffi-2.0.0/testing/embedding/thread-test.h` | 4 |
| `cffi-2.0.0/src/c/misc_thread_posix.h` | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 30 | 30 | 0 |
| setuptools | 12 | 14 | 0 |
| _thread | 6 | 6 | 0 |
| thread | 6 | 6 | 0 |
| coretext | 4 | 8 | 1 |
| StringIO | 3 | 3 | 0 |
| packaging | 3 | 3 | 0 |
| _extern_python_cffi | 2 | 2 | 0 |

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
