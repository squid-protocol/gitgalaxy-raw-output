# ARCHITECTURAL_BRIEF: nasm
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/netwide-assembler/nasm.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 959 analyzed artifact(s), 78593 LOC.
- **Load-bearing artifact:** `include/compiler.h` -- 88 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `include/compiler.h` -- pulls in 24 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `asm/preproc.c` at magnitude 8334.78 (structural weight, not risk).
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
| Total Artifacts | 1337 |
| Analyzed Artifacts (Scanned) | 959 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 378 |
| Total LOC | 78593 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 71.7% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2995 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.336 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1135 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ASSEMBLY | 446 | 19726 | 46.5% |
| JSON | 192 | 3143 | 20.0% |
| C | 135 | 41742 | 14.1% |
| PERL | 91 | 8707 | 9.5% |
| M4 | 40 | 770 | 4.2% |
| SHELL | 17 | 622 | 1.8% |
| PLAINTEXT | 11 | 0 | 1.1% |
| MAKEFILE | 7 | 1392 | 0.7% |
| EASYTRIEVE | 7 | 1554 | 0.7% |
| MARKDOWN | 5 | 0 | 0.5% |
| YAML | 2 | 39 | 0.2% |
| CSS | 2 | 239 | 0.2% |
| PYTHON | 2 | 583 | 0.2% |
| BATCH | 1 | 5 | 0.1% |
| LIVECODE | 1 | 71 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 28 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 931 |
| cp1252 | cp1252-fallback | 22 |
| latin-1 | latin-1-fallback | 6 |

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / big5 / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `travis/test/br3174983.bin.t`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 34%, Interface Declarations Files 4%, Parameter Forwarders Files 4%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 928 | 96.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 30 | 3.1% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 378*

**Composition by Extension & Reason:**
- `.t`: 125x Excluded (Binary Format Detected), 42x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.stderr`: 86x Excluded (Unsupported Extension: '.stderr')
- `.asm`: 5x Excluded (Binary Format Detected), 4x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (Embedded Hex Payload: 8284 hex tokens in 1609 LOC)
- `.src`: 24x Excluded (Unsupported Extension: '.src')
- `.mac`: 13x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 163 LOC), 1x Zero-Density Threshold (LOC: 84, Signals: 0)
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.h`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.c`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dat`: 6x Excluded (Unsupported Extension: '.dat')
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.guess`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sub`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.readme`: 1x Excluded (Unsupported Extension: '.README')
- `.rules`: 1x Excluded (Unsupported Extension: '.rules')
- `.ps`: 1x Excluded (Unsupported Extension: '.ps')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.5 | 8.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.3 | 13.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.5 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 29.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 658 | 92 | 0 | `asm/preproc.c` |
| cleanup | 199 | 62 | 0 | `Mkfiles/openwcom.mak` |
| guards | 3210 | 154 | 3 | `asm/preproc.c` |
| danger | 631 | 94 | 0 | `x86/insns.pl` |
| concurrency | 168 | 25 | 0 | `Mkfiles/openwcom.mak` |
| connectivity | 1613 | 211 | 5 | `include/nasm.h` |
| io | 336 | 78 | 0 | `Makefile.in` |
| crypto | 0 | 0 | 0 | - |
| ipc | 27 | 14 | 0 | `output/outelf.c` |
| time | 14 | 4 | 0 | `asm/nasm.c` |
| serialization | 7 | 2 | 0 | `Makefile.in` |
| regex | 745 | 37 | 0 | `doc/rdsrc.pl` |
| events | 55 | 19 | 0 | `autoconf/m4/pa_func_attribute.m4` |
| tests | 2019 | 18 | 0 | `travis/test/apx-cfcmovcc.asm` |
| docs | 10 | 5 | 0 | `asm/error.c` |
| debt | 1348 | 101 | 1 | `asm/pptok.pl` |
| mutation | 17318 | 206 | 16 | `asm/preproc.c` |
| dead_code | 582 | 191 | 1 | `travis/test/tmap.asm` |
| credential | 0 | 0 | 0 | - |
| threat | 2 | 1 | 0 | `test/bracedquote.asm` |
| ml_ai | 255 | 25 | 0 | `test/floatx.asm` |
| ui | 9 | 1 | 0 | `doc/nasmdoc.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile.in` (Hits: 27)
- `travis/nasm-t.py` (Hits: 23)
- `asm/nasm.c` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **compiler.h** (`include/compiler.h`) — 88 inbound connections
2. **nasmlib.h** (`include/nasmlib.h`) — 60 inbound connections
3. **nasm.h** (`include/nasm.h`) — 44 inbound connections
4. **error.h** (`include/error.h`) — 35 inbound connections
5. **alloc.c** (`nasmlib/alloc.c`) — 34 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **compiler.h** (`include/compiler.h`) — 24 outbound dependencies
2. **nasm.c** (`asm/nasm.c`) — 20 outbound dependencies
3. **outelf.c** (`output/outelf.c`) — 17 outbound dependencies
4. **directiv.c** (`asm/directiv.c`) — 16 outbound dependencies
5. **outmacho.c** (`output/outmacho.c`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `do_directive` **(Many-Argument Workhorses)** (@ `asm/preproc.c`) -> Impact: **605.0** | LOC: 1101
  * *Intent:* /** * find and process preprocessor directive in passed line * Find out if a line contains a preprocessor directive, and deal * with it if so. * * If ...
- `byte_code_compile` **(Many-Argument Workhorses)** (@ `x86/insns.pl`) -> Impact: **571.1** | LOC: 599
  * *Intent:* # # The operands word lists the order of the operands: # # r = register field in the modr/m # m = modr/m # v = VEX "v" field or DFV # i = immediate # ...
- `matches` **(Many-Argument Workhorses)** (@ `disasm/disasm.c`) -> Impact: **532.5** | LOC: 811
- `process_ea` **(Many-Argument Workhorses)** (@ `asm/assemble.c`) -> Impact: **523.3** | LOC: 466
- `parse_line` **(Many-Argument Workhorses)** (@ `asm/parser.c`) -> Impact: **480.0** | LOC: 720
- `disasm` **(Many-Argument Workhorses)** (@ `disasm/disasm.c`) -> Impact: **359.1** | LOC: 401
- `process_arg` **(Many-Argument Workhorses)** (@ `asm/nasm.c`) -> Impact: **329.7** | LOC: 394
- `calcsize` **(Many-Argument Workhorses)** (@ `asm/assemble.c`) -> Impact: **324.6** | LOC: 722
  * *Intent:* /* * calcsize() is assumed to be processing a *confirmed* instruction for * the purpose of code generation: it can modify *ins, and will throw * error...
- `tokenize` **(Compute Cores)** (@ `asm/preproc.c`) -> Impact: **283.4** | LOC: 408
  * *Intent:* /* * Tokenize a line of text. This is a very simple process since we * don't need to parse the value out of e.g. numeric tokens: we * simply split one...
- `matches` **(Many-Argument Workhorses)** (@ `asm/assemble.c`) -> Impact: **250.7** | LOC: 407

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `asm` | 35 | 23383.6 | 51.46% | 18.99% |
| `output` | 22 | 14795.06 | 43.38% | 15.72% |
| `travis/test` | 413 | 6542.62 | 0.13% | 0.0% |
| `test` | 291 | 4689.66 | 0.9% | 0.0% |
| `disasm` | 7 | 3588.86 | 50.18% | 27.64% |
| `x86` | 8 | 3407.04 | 42.29% | 10.7% |
| `doc` | 14 | 2949.21 | 41.94% | 10.92% |
| `nasmlib` | 28 | 2556.98 | 47.29% | 45.98% |
| `misc` | 12 | 1576.38 | 44.21% | 16.15% |
| `include` | 25 | 1085.2 | 11.75% | 3.33% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `autoconf/m4/pa_func_attribute.m4` -> **100.0%** Exposure
- `common/errstubs.c` -> **99.9447%** Exposure
- `asm/srcfile.c` -> **99.8629%** Exposure
- `nasmlib/fileio.c` -> **99.6345%** Exposure
- `output/nullout.c` -> **99.593%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `asm/assemble.c` -> **100.0%** Exposure
- `asm/directiv.c` -> **100.0%** Exposure
- `asm/eval.c` -> **100.0%** Exposure
- `asm/exprlib.c` -> **100.0%** Exposure
- `asm/floats.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/Makefile.in` -> **22** Orphaned Functions | **0** Duplicates
- `asm/preproc.c` -> **16** Orphaned Functions | **0** Duplicates
- `nasmlib/saa.c` -> **15** Orphaned Functions | **0** Duplicates
- `Makefile.in` -> **12** Orphaned Functions | **0** Duplicates
- `asm/error.c` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `637` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `asm/preproc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.023)
- **Top Global Matches:** file_cluster_4: 7.023, file_cluster_6: 9.564, file_cluster_16: 13.039
- **Magnitude:** 8334.78 | **LOC:** 9262 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 0.959; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Guard Balance (formerly Safety Score) (81.3%)
- **Documentation Coverage:** 88.8158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_directive` **(Many-Argument Workhorses)** (Impact: 605.0)
    * *Intent:* /** * find and process preprocessor directive in passed line * Find out if a line contains a preproc...
  * `tokenize` **(Compute Cores)** (Impact: 283.4)
    * *Intent:* /* * Tokenize a line of text. This is a very simple process since we * don't need to parse the value...
  * `if_condition` **(Many-Argument Workhorses)** (Impact: 187.6)
    * *Intent:* /* * Determine whether one of the various `if' conditions is true or * not. * * We must free the tli...
  * `expand_smacro_with_params` **(Many-Argument Workhorses)** (Impact: 110.0)
    * *Intent:* /* * Expand one single-line macro instance given a specific macro and a * specific set of parameters...
  * `parse_smacro_template` **(Many-Argument Workhorses)** (Impact: 87.5)
    * *Intent:* * is set, set the nparam, varadic and params field in the template. * The varadic field is not used ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1479 instances
* *State Mutation (weighted view):* 4651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1322`, Structural Keywords (return/def/void/export) `structural_boundaries: 1166`, Calls & Signatures With Arguments `args: 353`, Function Declarations `func_start: 211`, Class / Struct Declarations `class_start: 117`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 1693`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 43`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 228`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.959
  * `Betweenness (structural):` 0.000226 | `Closeness (structural):` 0.008673
  * `Imports (Out-Degree: 41):` assemble.h, compiler.h, dbginfo.h, error.h, eval.h, hashtbl.h, listing.h, nasm.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `asm/assemble.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.42)
- **Top Global Matches:** file_cluster_8: 7.42, file_cluster_6: 10.677, file_cluster_4: 19.031
- **Magnitude:** 4317.52 | **LOC:** 4164 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.816; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_ea` **(Many-Argument Workhorses)** (Impact: 523.3)
  * `calcsize` **(Many-Argument Workhorses)** (Impact: 324.6)
    * *Intent:* /* * calcsize() is assumed to be processing a *confirmed* instruction for * the purpose of code gene...
  * `matches` **(Many-Argument Workhorses)** (Impact: 250.7)
  * `gencode` **(Many-Argument Workhorses)** (Impact: 211.2)
  * `prefix_byte` **(Compute Cores)** (Impact: 84.1)
    * *Intent:* /* * Return the byte value of a legacy prefix (possibly depending on context) * Returns one of the e...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 638 instances
* *State Mutation (weighted view):* 1980
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 944`, Structural Keywords (return/def/void/export) `structural_boundaries: 574`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* State Mutation `state_mutation: 704`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 114`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.816
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.007312
  * `Imports (Out-Degree: 25):` assemble.h, compiler.h, dbginfo.h, disp8.h, error.h, insns.h, listing.h, nasm.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `output/outelf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.864)
- **Top Global Matches:** file_cluster_6: 5.864, file_cluster_4: 12.291, file_cluster_8: 12.854
- **Magnitude:** 3085.28 | **LOC:** 3636 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elf_deflabel` **(Many-Argument Workhorses)** (Impact: 208.6)
  * `elf_section_attrib` **(Many-Argument Workhorses)** (Impact: 187.4)
    * *Intent:* /* parse section attributes */
  * `elf64_out` **(Compute Cores)** (Impact: 156.8)
  * `elfx32_out` **(Compute Cores)** (Impact: 129.4)
  * `elf32_out` **(Compute Cores)** (Impact: 100.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 516 instances
* *State Mutation (weighted view):* 1739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 560`, Structural Keywords (return/def/void/export) `structural_boundaries: 461`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 707`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 17`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 37):` compiler.h, dwarf.h, elf.h, error.h, eval.h, hashtbl.h, nasm.h, nasmlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `output/outobj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.598)
- **Top Global Matches:** file_cluster_6: 5.598, file_cluster_4: 9.689, file_cluster_8: 15.451
- **Magnitude:** 2753.14 | **LOC:** 2822 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obj_deflabel` **(Many-Argument Workhorses)** (Impact: 169.6)
  * `obj_directive` **(Many-Argument Workhorses)** (Impact: 167.9)
  * `obj_segment` **(Many-Argument Workhorses)** (Impact: 149.9)
  * `obj_write_fixup` **(Many-Argument Workhorses)** (Impact: 145.1)
  * `obj_write_file` **(I/O & Config Routines)** (Impact: 104.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 510 instances
* *State Mutation (weighted view):* 1633
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 447`, Structural Keywords (return/def/void/export) `structural_boundaries: 300`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 88`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 613`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 28):` asmutil.h, compiler.h, ctype.h, error.h, eval.h, nasm.h, nasmlib.h, nctype.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `disasm/disasm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_8: 7.267, file_cluster_6: 11.285, file_cluster_4: 19.67
- **Magnitude:** 2459.66 | **LOC:** 1801 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.837; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matches` **(Many-Argument Workhorses)** (Impact: 532.5)
  * `disasm` **(Many-Argument Workhorses)** (Impact: 359.1)
  * `do_ea` **(Many-Argument Workhorses)** (Impact: 127.8)
    * *Intent:* /* * Process an effective address (ModRM) specification. */
  * `eatbyte` **(Many-Argument Workhorses)** (Impact: 93.3)
    * *Intent:* /* * This is called when we don't have a complete instruction. If it * is a standalone *single-byte*...
  * `append_evex_reg_deco` **(Stateful Encapsulated Methods)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 395 instances
* *State Mutation (weighted view):* 1213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 433`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 423`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.837
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.001033
  * `Imports (Out-Degree: 15):` bytesex.h, compiler.h, disasm.h, disp8.h, insns.h, regdis.h, sync.h, tables.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `x86/insns.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.842)
- **Top Global Matches:** file_cluster_3: 8.842, file_cluster_8: 17.584, file_cluster_6: 30.235
- **Magnitude:** 2153.78 | **LOC:** 1672 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.797; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `byte_code_compile` **(Many-Argument Workhorses)** (Impact: 571.1)
    * *Intent:* # # The operands word lists the order of the operands: # # r = register field in the modr/m # m = mo...
  * `format_insn` **(Many-Argument Workhorses)** (Impact: 127.8)
  * `relaxed_forms` **(I/O & Config Routines)** (Impact: 44.5)
    * *Intent:* # Generate relaxed form patterns if applicable # * is used for an optional source operand, duplicati...
  * `startseq` **(Compute Cores)** (Impact: 32.0)
  * `show_bytecodes` **(Compute Cores)** (Impact: 24.7)
    * *Intent:* # # Extract byte codes in human-friendly form. Added as a comment # to insnsa.c/insnsd.c to help deb...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 404 instances
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 1214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 413`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 406`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 15`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` bytecode, of, position
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/nasm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.251)
- **Top Global Matches:** file_cluster_6: 6.251, file_cluster_8: 11.522, file_cluster_4: 13.44
- **Magnitude:** 1963.94 | **LOC:** 2170 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **20**; blast radius 1.062; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Guard Balance (formerly Safety Score) (74.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_arg` **(Many-Argument Workhorses)** (Impact: 329.7)
  * `help` **(Many-Argument Workhorses)** (Impact: 153.1)
  * `main` **(Many-Argument Workhorses)** (Impact: 94.1)
  * `assemble_file` **(Many-Argument Workhorses)** (Impact: 74.2)
  * `nasm_set_limit` **(Compute Cores)** (Impact: 48.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 289 instances
* *State Mutation (weighted view):* 882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 439`, Structural Keywords (return/def/void/export) `structural_boundaries: 294`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 304`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 14`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 58`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.062
  * `Betweenness (structural):` 0.000629 | `Closeness (structural):` 0.011301
  * `Imports (Out-Degree: 47):` assemble.h, compiler.h, error.h, eval.h, floats.h, iflag.h, insns.h, labels.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `asm/parser.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.98)
- **Top Global Matches:** file_cluster_3: 7.98, file_cluster_8: 17.122, file_cluster_6: 29.95
- **Magnitude:** 1833.22 | **LOC:** 1475 | **CtrlFlow:** 39.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.816; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_line` **(Many-Argument Workhorses)** (Impact: 480.0)
  * `parse_eops` **(Many-Argument Workhorses)** (Impact: 143.7)
    * *Intent:* /* * Parse an extended expression, used by db et al. "elem" is the element * size; initially comes f...
  * `parse_mref` **(Compute Cores)** (Impact: 55.3)
  * `process_size_override` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `mref_set_optype` **(Stateful Encapsulated Methods)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 290 instances
* *State Mutation (weighted view):* 898
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 358`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 318`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.816
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.007459
  * `Imports (Out-Degree: 22):` assemble.h, compiler.h, error.h, eval.h, floats.h, insns.h, nasm.h, nasmlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `output/outmacho.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.139)
- **Top Global Matches:** file_cluster_4: 7.139, file_cluster_6: 7.67, file_cluster_16: 13.693
- **Magnitude:** 1832.16 | **LOC:** 2530 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.4%), Complexity Load (formerly Cognitive Load) (70.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `macho_output` **(Compute Cores)** (Impact: 99.7)
  * `add_reloc` **(Many-Argument Workhorses)** (Impact: 90.5)
  * `macho_symdef` **(Many-Argument Workhorses)** (Impact: 79.9)
  * `macho_section` **(Many-Argument Workhorses)** (Impact: 68.4)
  * `macho_dbg_output` **(Many-Argument Workhorses)** (Impact: 39.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 327 instances
* *State Mutation (weighted view):* 1069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 75`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 415`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` compiler.h, dwarf.h, error.h, hashtbl.h, ilog2.h, labels.h, macho.h, nasm.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `output/outbin.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.729)
- **Top Global Matches:** file_cluster_6: 7.729, file_cluster_8: 9.697, file_cluster_4: 15.687
- **Magnitude:** 1568.06 | **LOC:** 1637 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.5%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bin_cleanup` **(I/O & Config Routines)** (Impact: 151.2)
  * `bin_assign_attributes` **(Many-Argument Workhorses)** (Impact: 114.0)
  * `bin_read_attribute` **(Many-Argument Workhorses)** (Impact: 92.2)
  * `bin_directive` **(Many-Argument Workhorses)** (Impact: 66.7)
  * `bin_out` **(Compute Cores)** (Impact: 47.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 296 instances
* *State Mutation (weighted view):* 928
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 302`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 336`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` compiler.h, error.h, eval.h, labels.h, nasm.h, nasmlib.h, nctype.h, outform.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `doc/rdsrc.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.63)
- **Top Global Matches:** file_cluster_6: 7.63, file_cluster_4: 12.806, file_cluster_8: 14.148
- **Magnitude:** 1478.1 | **LOC:** 1291 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.797; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `got_para` **(I/O & Config Routines)** (Impact: 81.5)
  * `write_html` **(Compute Cores)** (Impact: 80.3)
  * `write_txt` **(I/O & Config Routines)** (Impact: 36.0)
  * `word_html` **(Compute Cores)** (Impact: 35.1)
  * `word_txt` **(Compute Cores)** (Impact: 26.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 337 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1018
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 27`
* *Risk/State:* State Mutation `state_mutation: 344`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 27`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` File::Spec
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `output/outieee.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.034)
- **Top Global Matches:** file_cluster_6: 8.034, file_cluster_8: 9.521, file_cluster_4: 16.05
- **Magnitude:** 1437.2 | **LOC:** 1491 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ieee_write_fixup` **(Many-Argument Workhorses)** (Impact: 159.6)
    * *Intent:* /* * this routine is unalduterated bloatware. I usually don't do this * but I might as well see what...
  * `ieee_segment` **(Many-Argument Workhorses)** (Impact: 105.3)
    * *Intent:* /* * segment registry */
  * `ieee_write_file` **(I/O & Config Routines)** (Impact: 69.0)
  * `ieee_deflabel` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* /* * callback for labels */
  * `ieee_out` **(Compute Cores)** (Impact: 33.7)
    * *Intent:* /* * Put data out */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 244 instances
* *State Mutation (weighted view):* 787
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 260`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 299`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` asmutil.h, compiler.h, ctype.h, error.h, nasm.h, nasmlib.h, nctype.h, outform.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `output/outcoff.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.759)
- **Top Global Matches:** file_cluster_6: 5.759, file_cluster_4: 12.474, file_cluster_8: 12.663
- **Magnitude:** 1205.7 | **LOC:** 1406 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.834; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `coff_section_names` **(Many-Argument Workhorses)** (Impact: 156.1)
  * `coff_out` **(Compute Cores)** (Impact: 87.2)
  * `coff_deflabel` **(Many-Argument Workhorses)** (Impact: 62.6)
  * `coff_directives` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `coff_write` **(I/O & Config Routines)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 619
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 231`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.834
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.001033
  * `Imports (Out-Degree: 23):` compiler.h, error.h, eval.h, ilog2.h, nasm.h, nasmlib.h, nctype.h, outform.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `doc/genps.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_8: 7.796, file_cluster_6: 11.536, file_cluster_4: 19.661
- **Magnitude:** 1061.64 | **LOC:** 1311 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.797; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ps_flow_lines` **(Many-Argument Workhorses)** (Impact: 80.3)
  * `ps_break_pages` **(Compute Cores)** (Impact: 51.4)
    * *Intent:* # # This formats lines inside the global @pslines array into pages, # updating the page and y-coordi...
  * `mkparaarray` **(Compute Cores)** (Impact: 37.1)
    * *Intent:* # element in the array contains (font, string), # where font can be one of: # -1 end link # -2 begin...
  * `ps_break_lines` **(Compute Cores)** (Impact: 37.1)
    * *Intent:* # # Break or convert paragraphs into lines, and push them # onto the @pslines array. #
  * `ps_string` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* # Generate a PostScript string
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 37 instances
* *Amplified Cascading Flux:* 247 instances
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 767
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 273`, Commented-Out Code `dead_code: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` File::Spec, font
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/floats.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.458)
- **Top Global Matches:** file_cluster_8: 5.458, file_cluster_6: 14.725, file_cluster_3: 22.192
- **Magnitude:** 1042.04 | **LOC:** 903 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.906; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `float_const` **(Many-Argument Workhorses)** (Impact: 165.4)
  * `ieee_flconvert` **(Many-Argument Workhorses)** (Impact: 99.7)
    * *Intent:* /* * --------------------------------------------------------------------------- * convert * -------...
  * `ieee_flconvert_bin` **(Many-Argument Workhorses)** (Impact: 57.8)
    * *Intent:* /* Handle floating-point numbers with radix 2^bits and binary exponent */
  * `to_packed_bcd` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `ieee_round` **(Stateful Encapsulated Methods)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 191`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.906
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.008102
  * `Imports (Out-Degree: 7):` compiler.h, error.h, floats.h, nasm.h, nctype.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `asm/eval.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.022)
- **Top Global Matches:** file_cluster_6: 8.022, file_cluster_8: 10.205, file_cluster_4: 15.707
- **Magnitude:** 918.44 | **LOC:** 1041 | **CtrlFlow:** 38.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **10**; blast radius 1.067; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expr6` **(Compute Cores)** (Impact: 81.6)
  * `evaluate` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `expr5` **(Compute Cores)** (Impact: 44.5)
  * `rexp3` **(Compute Cores)** (Impact: 44.1)
  * `add_vectors` **(Stateful Encapsulated Methods)** (Impact: 35.1)
    * *Intent:* /* * Add two vector datatypes. We have some bizarre behaviour on far- * absolute segment types: we p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 436
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 150`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.067
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.011301
  * `Imports (Out-Degree: 17):` assemble.h, compiler.h, error.h, eval.h, floats.h, ilog2.h, labels.h, nasm.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `output/outaout.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.597)
- **Top Global Matches:** file_cluster_6: 5.597, file_cluster_4: 11.997, file_cluster_8: 13.059
- **Magnitude:** 798.58 | **LOC:** 896 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aout_deflabel` **(Many-Argument Workhorses)** (Impact: 157.6)
  * `aout_out` **(Compute Cores)** (Impact: 100.4)
  * `aout_add_gsym_reloc` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* * RELTYPE_GOT references require the _exact_ symbol address to be * used; RELTYPE_ABSOLUTE reference...
  * `aout_add_gotoff_reloc` **(C Struct Operations)** (Impact: 17.5)
    * *Intent:* /* * This routine deals with ..gotoff relocations. These _must_ refer * to a symbol, due to a perver...
  * `aout_fixup_relocs` **(C Struct Operations)** (Impact: 15.7)
    * *Intent:* /* * a.out files have the curious property that all references to * things in the data or bss sectio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 159`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` compiler.h, error.h, eval.h, nasm.h, nasmlib.h, nctype.h, outform.h, outlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/quote.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.654)
- **Top Global Matches:** file_cluster_8: 8.654, file_cluster_3: 15.818, file_cluster_6: 20.834
- **Magnitude:** 750.76 | **LOC:** 571 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.92; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.7%), Guard Balance (formerly Safety Score) (87.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nasm_unquote_anystr` **(Many-Argument Workhorses)** (Impact: 155.1)
  * `nasm_quote` **(Many-Argument Workhorses)** (Impact: 100.5)
    * *Intent:* /* * Create a NASM quoted string in newly allocated memory. Update the * *lenp parameter with the ou...
  * `nasm_skip_string` **(Compute Cores)** (Impact: 31.7)
    * *Intent:* /* * Find the end of a quoted string; returns the pointer to the terminating * character (either the...
  * `emit_utf8` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `nasm_quote_cstr` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* /* * Same as nasm_quote, but take the length of a C string; * the lenp argument is optional. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 424
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 146`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010079
  * `Imports (Out-Degree: 7):` compiler.h, error.h, nasmlib.h, nctype.h, quote.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `x86/preinsns.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.469)
- **Top Global Matches:** file_cluster_4: 7.469, file_cluster_6: 10.776, file_cluster_9: 12.106
- **Magnitude:** 690.12 | **LOC:** 669 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.797; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func_multisize` **(Many-Argument Workhorses)** (Impact: 161.8)
  * `adjust_fl_zu` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `substitute` **(Compute Cores)** (Impact: 19.7)
    * *Intent:* # # Substitute variables in a pattern #
  * `parse_args` **(I/O & Config Routines)** (Impact: 17.4)
    * *Intent:* # # Macro helper functions for common constructs # # Parse arguments handling variable setting
  * `adjust_instruction_flags` **(Compute Cores)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 391
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 131`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` integer, macro, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/directiv.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_8: 6.786, file_cluster_6: 17.531, file_cluster_3: 19.723
- **Magnitude:** 622.7 | **LOC:** 652 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.836; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_directives` **(Compute Cores)** (Impact: 192.9)
    * *Intent:* /* * Process a line from the assembler and try to handle it if it * is a directive. Return true if t...
  * `set_cpu` **(Compute Cores)** (Impact: 39.2)
  * `parse_directive_line` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `get_bits` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `directive_valid` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* /* * Check to see if a string matches a valid directive name (sans [], * whitespace must be already ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 107`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 16`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.836
  * `Betweenness (structural):` 4.7e-05 | `Closeness (structural):` 0.007769
  * `Imports (Out-Degree: 29):` assemble.h, compiler.h, error.h, eval.h, floats.h, iflag.h, ilog2.h, labels.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `travis/nasm-t.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.035)
- **Top Global Matches:** file_cluster_4: 8.035, file_cluster_12: 8.439, file_cluster_15: 9.999
- **Magnitude:** 620.98 | **LOC:** 599 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.797; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_run` **(Compute Cores)** (Impact: 31.4)
  * `prepare_desc` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `hexdump` **(Compute Cores)** (Impact: 16.8)
  * `exec_nasm` **(Compute Cores)** (Impact: 15.0)
  * `test_update` **(Compute Cores)** (Impact: 14.3)
    * *Intent:* # # Compile sources and generate new targets
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 150`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 22`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, difflib, filecmp, fnmatch, json, os, re, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `misc/omfdump.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_16: 6.181, file_cluster_4: 7.955, file_cluster_15: 8.839
- **Magnitude:** 585.06 | **LOC:** 819 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump_fixdat` **(Many-Argument Workhorses)** (Impact: 39.1)
    * *Intent:* /* helper routine used in fixup and modend dumps */
  * `dump_segdef` **(Stateful Encapsulated Methods)** (Impact: 33.6)
    * *Intent:* /* SEGDEF16 or SEGDEF32 */
  * `hexdump_data` **(Stateful Encapsulated Methods)** (Impact: 28.1)
  * `dump_pubdef` **(Stateful Encapsulated Methods)** (Impact: 26.7)
  * `dump_fixupp` **(Stateful Encapsulated Methods)** (Impact: 19.9)
    * *Intent:* /* FIXUPP16 or FIXUPP32 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 89`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 64`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bytesex.h, compiler.h, ctype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/labels.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.462)
- **Top Global Matches:** file_cluster_6: 6.462, file_cluster_4: 8.037, file_cluster_16: 15.221
- **Magnitude:** 583.94 | **LOC:** 720 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **6**; blast radius 1.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `define_label` **(Many-Argument Workhorses)** (Impact: 72.8)
    * *Intent:* /* * The "normal" argument decides if we should update the local segment * base name or not. */
  * `declare_label_lptr` **(Many-Argument Workhorses)** (Impact: 50.6)
  * `out_symdef` **(Compute Cores)** (Impact: 30.3)
    * *Intent:* /* * Emit a symdef to the output and the debug format backends. */
  * `set_label_mangle` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* /* * Set a prefix or suffix */
  * `mangle_label_name` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* /* * Format a label name with appropriate prefixes and suffixes */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* State Mutation `state_mutation: 98`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.246
  * `Betweenness (structural):` 0.000398 | `Closeness (structural):` 0.014917
  * `Imports (Out-Degree: 14):` compiler.h, error.h, hashtbl.h, labels.h, nasm.h, nasmlib.h
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `output/outas86.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.428)
- **Top Global Matches:** file_cluster_8: 8.428, file_cluster_3: 17.126, file_cluster_6: 20.024
- **Magnitude:** 558.36 | **LOC:** 580 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.797; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%), Complexity Load (formerly Cognitive Load) (76.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as86_deflabel` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `as86_write_section` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `as86_out` **(Compute Cores)** (Impact: 49.5)
  * `as86_add_piece` **(C Struct Operations)** (Impact: 38.5)
  * `as86_write` **(I/O & Config Routines)** (Impact: 35.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 106`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` compiler.h, error.h, nasm.h, nasmlib.h, nctype.h, outform.h, outlib.h, raa.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `asm/strfunc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 20.38)
- **Top Global Matches:** file_cluster_1: 20.38, file_cluster_3: 28.129, file_cluster_8: 49.88
- **Magnitude:** 511.52 | **LOC:** 330 | **CtrlFlow:** 37.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Complexity Load (formerly Cognitive Load) (85.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `utf8_to_16be` **(Many-Argument Workhorses)** (Impact: 57.7)
    * *Intent:* /* * Convert a string in UTF-8 format to UTF-16BE */
  * `utf8_to_16le` **(Many-Argument Workhorses)** (Impact: 57.3)
    * *Intent:* /* * Convert a string in UTF-8 format to UTF-16LE */
  * `utf8_to_32be` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* /* * Convert a string in UTF-8 format to UTF-32BE */
  * `utf8_to_32le` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* /* * Convert a string in UTF-8 format to UTF-32LE */
  * `string_transform` **(Stateful Encapsulated Methods)** (Impact: 5.7)
    * *Intent:* /* * Apply a specific string transform and return it in a nasm_malloc'd * buffer, returning the leng...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 95`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.882
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007947
  * `Imports (Out-Degree: 3):` nasm.h, nasmlib.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `nasmlib/rlimit.c` (C) | Magnitude: 15.2 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Preprocessor Directives & Macros (macros: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `travis/test/apx-shifts.bin.t` (PERL) | Magnitude: 16.06 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `travis/test/loopoffs.asm` (ASSEMBLY) | Magnitude: 14.98 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 8), Tab Indentation (indent_tabs: 5), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `test/loopoffs.asm` (ASSEMBLY) | Magnitude: 14.98 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 8), Tab Indentation (indent_tabs: 5), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `asm/exprdump.c` (C) | Magnitude: 29.24 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Pointers & Addressing (pointers: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `travis/test/xchg.asm` (ASSEMBLY) | Magnitude: 22.9 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 159), Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 5)
- `test/xchg.asm` (ASSEMBLY) | Magnitude: 22.9 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 159), Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 5)
- `travis/test/avx512-vp2intersect.asm` (ASSEMBLY) | Magnitude: 15.5 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Test Assertions (test: 17), Pointers & Addressing (pointers: 10), Calls & Signatures With Arguments (args: 8), Preprocessor Directives & Macros (macros: 2)
- `test/br3392472.asm` (ASSEMBLY) | Magnitude: 1.32 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Preprocessor Directives & Macros (macros: 2), Function Declarations (func_start: 1)
- `nasmlib/zerobuf.c` (C) | Magnitude: 11.56 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 2), Global State (globals: 1), Immutability (const/readonly/final) (immutability_locks: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `travis/test/avx512cd.asm` (ASSEMBLY) | Magnitude: 16.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Test Assertions (test: 85), Pointers & Addressing (pointers: 66), Calls & Signatures With Arguments (args: 60), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6)
- `test/avx512cd.asm` (ASSEMBLY) | Magnitude: 16.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Test Assertions (test: 85), Pointers & Addressing (pointers: 66), Calls & Signatures With Arguments (args: 60), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6)
- `test/ccmp2.asm` (ASSEMBLY) | Magnitude: 15.2 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Calls & Signatures With Arguments (args: 6), Immutability (const/readonly/final) (immutability_locks: 2)
- `travis/test/a32offs.asm` (ASSEMBLY) | Magnitude: 10.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 4), Function Declarations (func_start: 4), Unreferenced Definitions (unreferenced_by_name: 4), Calls & Signatures With Arguments (args: 2)
- `test/a32offs.asm` (ASSEMBLY) | Magnitude: 10.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 4), Function Declarations (func_start: 4), Unreferenced Definitions (unreferenced_by_name: 4), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/gas2nasm.py` (PYTHON) | Magnitude: 105.58 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 32), State Mutation (state_mutation: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `asm/preproc.c` -> Churn: **100.0%** | Cog Load: 94.6526% | Debt: 13.4109%
- `asm/nasm.c` -> Churn: **69.86%** | Cog Load: 94.3342% | Debt: 9.3833%
- `nasmlib/file.c` -> Churn: **69.86%** | Cog Load: 80.9816% | Debt: 72.507%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `asm/preproc.c` -> **H. Peter Anvin (Intel)** (100.0% isolated ownership) | Magnitude: 8334.78
- `asm/assemble.c` -> **H. Peter Anvin (Intel)** (100.0% isolated ownership) | Magnitude: 4317.52
- `output/outelf.c` -> **bonsthie** (100.0% isolated ownership) | Magnitude: 3085.28
- `disasm/disasm.c` -> **RMarx1456** (100.0% isolated ownership) | Magnitude: 2459.66
- `x86/insns.pl` -> **H. Peter Anvin (Intel)** (100.0% isolated ownership) | Magnitude: 2153.78

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `asm/nasm.c` -> **Severity: 0.063** (Bridge: 0.0006 * Flux: 100.0%)
- `asm/labels.c` -> **Severity: 0.04** (Bridge: 0.0004 * Flux: 100.0%)
- `asm/preproc.c` -> **Severity: 0.023** (Bridge: 0.0002 * Flux: 100.0%)
- `asm/error.c` -> **Severity: 0.012** (Bridge: 0.0001 * Flux: 99.9998%)
- `nasmlib/alloc.c` -> **Severity: 0.01** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `include/compiler.h` -> **Severity: 4.693** (Embedded: 0.0947 * Error Risk: 49.5536%)
- `include/nasmlib.h` -> **Severity: 3.525** (Embedded: 0.0658 * Error Risk: 53.5654%)
- `nasmlib/alloc.c` -> **Severity: 2.638** (Embedded: 0.0347 * Error Risk: 75.9636%)
- `include/nasm.h` -> **Severity: 2.381** (Embedded: 0.0461 * Error Risk: 51.6273%)
- `include/bytesex.h` -> **Severity: 2.114** (Embedded: 0.0402 * Error Risk: 52.5813%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `include/compiler.h` -> **Severity: 6073.5** (Blast Radius: 60.735 * Doc Risk: 100.0%)
- `include/nasmlib.h` -> **Severity: 1725.5** (Blast Radius: 17.255 * Doc Risk: 100.0%)
- `include/nasm.h` -> **Severity: 963.0** (Blast Radius: 9.63 * Doc Risk: 100.0%)
- `include/bytesex.h` -> **Severity: 895.7** (Blast Radius: 8.957 * Doc Risk: 100.0%)
- `autoconf/m4/pa_add_flags.m4` -> **Severity: 611.8** (Blast Radius: 6.118 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1228 literal sites + 17 sites through wrappers = 1245
- **`memory_alloc`:** 154 literal sites + 88 sites through wrappers = 242
- **`panics_and_aborts`:** 263 literal sites + 2 sites through wrappers = 265

- `addtotemp` (function, memory_alloc, via nasm_realloc): 19 call sites in 1 files -- `asm/eval.c`
- `unknown_expr` (function, memory_alloc, via addtotemp): 19 call sites in 1 files -- `asm/eval.c`
- `scalarvect` (function, memory_alloc, via addtotemp): 18 call sites in 1 files -- `asm/eval.c`
- `nasm_realloc` (function, memory_alloc, primitive): 14 call sites in 9 files -- `nasmlib/alloc.c`
- `test_fail` (function, debug_prints, primitive): 10 call sites in 1 files -- `travis/nasm-t.py`
- `finishtemp` (function, memory_alloc, via addtotemp): 9 call sites in 1 files -- `asm/eval.c`
- `xmalloc` (function, memory_alloc, primitive): 4 call sites in 1 files -- `misc/omfdump.c`
- `copy_name` (function, memory_alloc, via xmalloc): 3 call sites in 1 files -- `misc/omfdump.c`
- `test_skip` (function, debug_prints, primitive): 3 call sites in 1 files -- `travis/nasm-t.py`
- `show_version` (function, debug_prints, primitive): 2 call sites in 1 files -- `asm/nasm.c`
- `show_version` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `asm/nasm.c`
- `xrealloc` (function, memory_alloc, primitive): 2 call sites in 1 files -- `misc/omfdump.c`
*(+2 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5911 call pairs -- scoped 36.2%, unique 19.4%, ambiguous 0.9%, external 43.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 4707 | 42.5% | 23.6% | 0.7% | 33.1% |
| perl | 628 | 14.5% | 0.0% | 3.0% | 82.5% |
| m4 | 281 | 1.4% | 13.2% | 0.0% | 85.4% |
| python | 133 | 24.8% | 0.0% | 0.0% | 75.2% |
| shell | 96 | 9.4% | 0.0% | 0.0% | 90.6% |
| livecode | 51 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 14 | 0.0% | 0.0% | 0.0% | 100.0% |
| easytrieve | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 262 source files by call graph, 53 headers by include count, 644 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `nasmlib/alloc.c` | 34 | 224 | 333 |
| `common/errstubs.c` | 30 | 132 | 169 |
| `nasmlib/string.c` | 21 | 54 | 64 |
| `asm/labels.c` | 14 | 19 | 49 |
| `asm/segalloc.c` | 11 | 23 | 38 |

| Header | Files that include it |
|---|---|
| `include/compiler.h` | 82 |
| `include/nasmlib.h` | 59 |
| `include/nasm.h` | 42 |
| `include/error.h` | 34 |
| `include/nctype.h` | 25 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| zlib | 1 | 4 | 3 |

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
