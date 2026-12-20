# ARCHITECTURAL_BRIEF: livecode
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/livecode/livecode.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2555 analyzed artifact(s), 202577 LOC.
- **Load-bearing artifact:** `tests/_testlib.livecodescript` -- 187 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `libgraphics/src/context.cpp` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ide-support/revliburl.livecodescript` at magnitude 5712.22 (structural weight, not risk).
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
| Total Artifacts | 7644 |
| Analyzed Artifacts (Scanned) | 2555 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5089 |
| Total LOC | 202577 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 33.4% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6727 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2636 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.8714 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 58 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 1593 | 0 | 62.3% |
| LIVECODE | 418 | 69552 | 16.4% |
| CPP | 324 | 102403 | 12.7% |
| PYTHON | 38 | 3940 | 1.5% |
| XML | 38 | 0 | 1.5% |
| PLAINTEXT | 30 | 0 | 1.2% |
| OBJECTIVE-C | 28 | 13344 | 1.1% |
| PERL | 26 | 1059 | 1.0% |
| C | 23 | 9057 | 0.9% |
| SHELL | 21 | 832 | 0.8% |
| MAKEFILE | 4 | 353 | 0.2% |
| BATCH | 4 | 119 | 0.2% |
| HTML | 3 | 1000 | 0.1% |
| YAML | 2 | 544 | 0.1% |
| JAVA | 2 | 325 | 0.1% |
| R | 1 | 49 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2380 |
| utf-8 | bom | 175 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 68%, Large Core Modules (3) 8%, Declarative / Non-Code 6%, Large Core Modules 5%, Interface Declarations Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 932 | 36.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1623 | 63.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5089*

**Composition by Extension & Reason:**
- `.lcdoc`: 2630x Excluded (Unsupported Extension: '.lcdoc')
- `.cpp`: 468x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 337x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.test`: 322x Excluded (Unsupported Extension: '.test')
- `.md`: 258x Excluded: Neighborhood Micro-Mass Limit Exceeded, 10x Excluded (ignored directory: docs), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 270x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 127x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 59x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Unsupported Format (.undeterminable), 8x Excluded (Unsupported Extension: '.compilertest')
- `.java`: 77x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mm`: 69x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gyp`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Zero-Density Threshold (LOC: 86, Signals: 0), 2x Zero-Density Threshold (LOC: 77, Signals: 0)
- `.lcb`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 47 exceeds 500 chars), 2x Excluded (Saturation: Line 49 exceeds 500 chars)
- `.diff`: 20x Excluded (Unsupported Extension: '.diff')
- `.gypi`: 1x Zero-Density Threshold (LOC: 119, Signals: 0), 1x Zero-Density Threshold (LOC: 60, Signals: 0), 1x Zero-Density Threshold (LOC: 67, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.8 | 24.8 | 10.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.8 | 45.6 | 55.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 25.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 21.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 84.3 | 1.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 74.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4207 | 272 | 1 | `revmobile/src/CoreSimulator.h` |
| cleanup | 618 | 141 | 0 | `lcidlc/src/Support.mm` |
| guards | 8062 | 508 | 6 | `extensions/script-libraries/drawing/drawing.livecodescript` |
| danger | 3491 | 333 | 2 | `revmobile/src/CoreSimulator.h` |
| concurrency | 333 | 91 | 0 | `ide-support/revsaveasstandalone.livecodescript` |
| connectivity | 4584 | 452 | 4 | `revmobile/src/CoreSimulator.h` |
| io | 423 | 114 | 0 | `ide-support/revliburl.livecodescript` |
| crypto | 0 | 0 | 0 | - |
| ipc | 318 | 72 | 0 | `builder/tools_builder.livecodescript` |
| time | 62 | 26 | 0 | `ide-support/revliburl.livecodescript` |
| serialization | 24 | 10 | 0 | `extensions/libraries/json/json.lcb` |
| regex | 193 | 53 | 0 | `ide-support/revdocsparser.livecodescript` |
| events | 1656 | 309 | 1 | `ide-support/revliburl.livecodescript` |
| tests | 370 | 31 | 0 | `libfoundation/test/test_typeconvert.cpp` |
| docs | 1113 | 80 | 0 | `revdb/src/revdb.cpp` |
| debt | 1534 | 267 | 1 | `util/perfect/perfect.c` |
| mutation | 48529 | 662 | 34 | `libfoundation/src/foundation-string.cpp` |
| dead_code | 5736 | 615 | 6 | `lcidlc/src/Support.mm` |
| credential | 83 | 10 | 0 | `prebuilt/libcef.gyp` |
| threat | 2 | 1 | 0 | `libfoundation/test/test_hash.cpp` |
| ml_ai | 366 | 66 | 0 | `tests/lcs/core/math/math.livecodescript` |
| ui | 2618 | 209 | 0 | `ide-support/revsaveasstandalone.livecodescript` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ide-support/revliburl.livecodescript` (Hits: 33)
- `ide-support/revsaveasiosstandalone.livecodescript` (Hits: 18)
- `ide-support/revsaveasandroidstandalone.livecodescript` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_testlib.livecodescript** (`tests/_testlib.livecodescript`) — 187 inbound connections
2. **foundation.h** (`libfoundation/include/foundation.h`) — 123 inbound connections
3. **foundation-auto.h** (`libfoundation/include/foundation-auto.h`) — 88 inbound connections
4. **foundation-string.cpp** (`libfoundation/src/foundation-string.cpp`) — 81 inbound connections
5. **foundation-value.cpp** (`libfoundation/src/foundation-value.cpp`) — 58 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **context.cpp** (`libgraphics/src/context.cpp`) — 18 outbound dependencies
2. **revzip.cpp** (`revzip/src/revzip.cpp`) — 15 outbound dependencies
3. **emit.cpp** (`toolchain/lc-compile/src/emit.cpp`) — 15 outbound dependencies
4. **harfbuzztext.cpp** (`libgraphics/src/harfbuzztext.cpp`) — 14 outbound dependencies
5. **revandroid.cpp** (`revmobile/src/revandroid.cpp`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `LCValueArrayFromObjcDictionary` **(Many-Argument Workhorses)** (@ `lcidlc/src/Support.mm`) -> Impact: **650.3** | LOC: 2059
- `revSaveAsMobileStandaloneMain` **(Many-Argument Workhorses)** (@ `ide-support/revsaveasandroidstandalone.livecodescript`) -> Impact: **527.3** | LOC: 1021
- `REVVideoGrabber` **(Many-Argument Workhorses)** (@ `revvideograbber/src/revvideograbber.cpp`) -> Impact: **472.7** | LOC: 564
- `JsonImport` **(Many-Argument Workhorses)** (@ `extensions/libraries/json/json.lcb`) -> Impact: **435.6** | LOC: 484
  * *Intent:* */
- `revSaveAsMobileStandaloneMain` **(Many-Argument Workhorses)** (@ `ide-support/revsaveasiosstandalone.livecodescript`) -> Impact: **332.4** | LOC: 745
- `compilerParse` **(Many-Argument Workhorses)** (@ `builder/package_compiler.livecodescript`) -> Impact: **241.2** | LOC: 425
  * *Intent:* ################################################################################ -- Parsing builds a tree of components, and flattens compound command...
- `MCGDrawingContext::Execute` **(Many-Argument Workhorses)** (@ `libgraphics/src/drawing.cpp`) -> Impact: **237.7** | LOC: 394
  * *Intent:* /* The (template based) implementation of the Execute method. */
- `hexfour` **(Many-Argument Workhorses)** (@ `util/perfect/perfect.c`) -> Impact: **228.0** | LOC: 541
  * *Intent:* /* * Find a perfect hash when there are only four keys. Max 10 instructions. * Note that a perfect hash for 4 keys will automatically be minimal. */
- `MCStringFormatV` **(Many-Argument Workhorses)** (@ `libfoundation/src/foundation-string.cpp`) -> Impact: **227.2** | LOC: 384
  * *Intent:* ////////////////////////////////////////////////////////////////////////////////
- `revDocsExtractDocBlocks` **(Many-Argument Workhorses)** (@ `ide-support/revdocsparser.livecodescript`) -> Impact: **216.3** | LOC: 301
  * *Intent:* */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `libfoundation/src` | 60 | 24616.02 | 42.1% | 62.3% |
| `ide-support` | 11 | 20648.5 | 81.85% | 64.05% |
| `libgraphics/src` | 21 | 9570.22 | 52.59% | 65.49% |
| `lcidlc/src` | 24 | 8834.26 | 29.18% | 35.45% |
| `libscript/src` | 72 | 8638.8 | 14.8% | 48.97% |
| `libbrowser/src` | 27 | 8016.11 | 29.21% | 42.7% |
| `revdb/src` | 36 | 7246.58 | 38.28% | 39.26% |
| `builder` | 16 | 6868.62 | 52.39% | 32.06% |
| `revbrowser/src` | 18 | 6334.94 | 30.94% | 44.06% |
| `revvideograbber/src` | 17 | 6294.6 | 42.29% | 32.49% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `revmobile/src/CoreSimulator.h` -> **100.0%** Exposure
- `revmobile/src/DVTiPhoneSimulatorRemoteClient.h` -> **100.0%** Exposure
- `revmobile/src/iPhoneSimulatorRemoteClient.h` -> **100.0%** Exposure
- `Makefile` -> **100.0%** Exposure
- `builder/installer/uninstalleruistackbehavior.livecodescript` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `config.py` -> **100.0%** Exposure
- `fetch.py` -> **100.0%** Exposure
- `prebuilt/archive.py` -> **100.0%** Exposure
- `prebuilt/build.py` -> **100.0%** Exposure
- `prebuilt/package.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lcidlc/src/Support.mm` -> **115** Orphaned Functions | **0** Duplicates
- `revbrowser/src/w32browser.cpp` -> **102** Orphaned Functions | **0** Duplicates
- `revbrowser/src/cefbrowser.cpp` -> **93** Orphaned Functions | **0** Duplicates
- `libfoundation/src/foundation-string.cpp` -> **88** Orphaned Functions | **0** Duplicates
- `libgraphics/src/context.cpp` -> **83** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `23` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1734` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ide-support/revliburl.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.027)
- **Top Global Matches:** file_cluster_6: 6.027, file_cluster_4: 8.118, file_cluster_15: 16.177
- **Magnitude:** 5712.22 | **LOC:** 5369 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 2.141; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ulGetFormat` **(Many-Argument Workhorses)** (Impact: 104.3)
    * *Intent:* ####################breaks down the url into components####################
  * `ulFtpGet` **(Many-Argument Workhorses)** (Impact: 90.6)
    * *Intent:* #####################FTP GET##################
  * `ulDoProcess` **(Many-Argument Workhorses)** (Impact: 73.0)
    * *Intent:* -------------------------------------------
  * `ulBuildHttpRequest` **(Compute Cores)** (Impact: 68.8)
  * `ulFtpSend` **(Compute Cores)** (Impact: 64.1)
    * *Intent:* ##############FTP PUT #########################
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 1025 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 24
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 3202
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1014`, Structural Keywords (return/def/void/export) `structural_boundaries: 2079`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 27`, State Mutation `state_mutation: 1152`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 33`, Public / Exported Surface `api: 137`, Async & Concurrency `concurrency: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.141
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.002391
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `libfoundation/src/foundation-string.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.775)
- **Top Global Matches:** file_cluster_4: 6.775, file_cluster_15: 10.544, file_cluster_16: 11.396
- **Magnitude:** 5453.86 | **LOC:** 7360 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **12**; blast radius 10.35; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCStringFormatV` **(Many-Argument Workhorses)** (Impact: 227.2)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCStringCreateWithBytes` **(Many-Argument Workhorses)** (Impact: 89.4)
    * *Intent:* // Create an immutable string from the given bytes, interpreting them using // the specified encodin...
  * `MCStringSplit` **(Many-Argument Workhorses)** (Impact: 84.7)
  * `MCStringConvertToBytes` **(Many-Argument Workhorses)** (Impact: 80.9)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCStringDelimitedOffset` **(Many-Argument Workhorses)** (Impact: 71.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 670 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 2095
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1068`, Structural Keywords (return/def/void/export) `structural_boundaries: 651`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 226`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 755`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 34`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 118`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.35
  * `Betweenness (structural):` 0.000532 | `Closeness (structural):` 0.031995
  * `Imports (Out-Degree: 17):` Windows.h, errno.h, foundation-auto.h, foundation-bidi.h, foundation-chunk.h, foundation-private.h, foundation-string-native.cpp.h, foundation-unicode.h...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `lcidlc/src/Support.mm` (OBJECTIVE-C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.32)
- **Top Global Matches:** file_cluster_4: 10.32, file_cluster_12: 10.49, file_cluster_15: 12.24
- **Magnitude:** 4228.36 | **LOC:** 4484 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.487; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.4%), Complexity Load (formerly Cognitive Load) (90.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LCValueArrayFromObjcDictionary` **(Many-Argument Workhorses)** (Impact: 650.3)
  * `LCValueFetch` **(Many-Argument Workhorses)** (Impact: 136.7)
  * `LCValueStore` **(Many-Argument Workhorses)** (Impact: 87.0)
  * `LCArrayLookupKeyOnPath` **(Many-Argument Workhorses)** (Impact: 73.9)
  * `LCArrayListKeysOnPath` **(Many-Argument Workhorses)** (Impact: 70.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 559 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 1724
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 562`, Structural Keywords (return/def/void/export) `structural_boundaries: 421`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 215`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 92`, State Mutation `state_mutation: 606`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 23`, Unreferenced Definitions `unreferenced_by_name: 115`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 122`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.487
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000767
  * `Imports (Out-Degree: 3):` Foundation.h, LiveCode.h, UIKit.h, log.h, jni.h, pthread.h, stdarg.h, stdint.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `revxml/src/revxml.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.408)
- **Top Global Matches:** file_cluster_6: 6.408, file_cluster_4: 8.997, file_cluster_9: 16.519
- **Magnitude:** 3282.94 | **LOC:** 3136 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.528; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (70.7%), Debt Markers (formerly Tech Debt) (59.5%)
- **Documentation Coverage:** 84.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xpathNodeBufGetContent` **(Many-Argument Workhorses)** (Impact: 142.4)
    * *Intent:* /** * xmlNodeBufGetContent: * @buffer: a buffer * @cur: the node being read * * Read the value of a ...
  * `XML_ListOfChildText` **(Many-Argument Workhorses)** (Impact: 70.6)
    * *Intent:* */
  * `xpathNodeGetContent` **(Compute Cores)** (Impact: 62.4)
    * *Intent:* /** * xmlNodeGetContent: * @cur: the node being read * * Read the value of a node, this can be eithe...
  * `XML_SetElementContents` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* */
  * `XML_FindElementByAttributeValue` **(Many-Argument Workhorses)** (Impact: 47.7)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 14 instances
* *Amplified Cascading Flux:* 527 instances
* *Manual Memory Allocation (weighted view):* 42
* *State Mutation (weighted view):* 1599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 571`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 545`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 17`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.528
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.000767
  * `Imports (Out-Degree: 9):` cmath, cstdio, cstdlib, ctime, cxml.h, xpath.h, transform.h, xsltutils.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ide-support/revdocsparser.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.812)
- **Top Global Matches:** file_cluster_4: 5.812, file_cluster_6: 8.442, file_cluster_16: 12.917
- **Magnitude:** 3279.7 | **LOC:** 2938 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.375; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.6102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revDocsExtractDocBlocks` **(Many-Argument Workhorses)** (Impact: 216.3)
    * *Intent:* */
  * `revDocsParseDocText` **(Many-Argument Workhorses)** (Impact: 121.6)
  * `revDocsFormatInlineComments` **(Compute Cores)** (Impact: 111.4)
  * `__nameToKeyAndType` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `revDocsParseElements` **(Many-Argument Workhorses)** (Impact: 68.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 540 instances
* *State Mutation (weighted view):* 1777
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 535`, Structural Keywords (return/def/void/export) `structural_boundaries: 1160`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 697`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 71`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.375
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000384
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `util/perfect/perfect.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.352)
- **Top Global Matches:** file_cluster_8: 10.352, file_cluster_6: 15.405, file_cluster_4: 23.344
- **Magnitude:** 3059.36 | **LOC:** 3119 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.263; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hexfour` **(Many-Argument Workhorses)** (Impact: 228.0)
    * *Intent:* /* * Find a perfect hash when there are only four keys. Max 10 instructions. * Note that a perfect h...
  * `initalen` **(Many-Argument Workhorses)** (Impact: 146.0)
    * *Intent:* /* guess initial values for alen and blen */
  * `hexn` **(Many-Argument Workhorses)** (Impact: 127.8)
    * *Intent:* * * The code will probably look like this, minus some stuff: * val += CONSTANT; * val ^= (val<<16); ...
  * `hexthree` **(Many-Argument Workhorses)** (Impact: 103.2)
    * *Intent:* /* * Find a perfect hash when there are only three keys. Max 6 instructions. * * keys a,b,c. * There...
  * `findhash` **(Many-Argument Workhorses)** (Impact: 76.3)
    * *Intent:* /* ** Try to find a perfect hash function. ** Return the successful initializer for the initial hash...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 496 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 1569
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 458`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 144`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 577`, Commented-Out Code `dead_code: 29`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 36`, Imports & Includes `import: 5`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` stddef.h, stdint.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ide-support/revsblibrary.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.945)
- **Top Global Matches:** file_cluster_4: 4.945, file_cluster_16: 10.375, file_cluster_15: 10.726
- **Magnitude:** 3014.52 | **LOC:** 3194 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 4.611; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%), Guard Balance (formerly Safety Score) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__revSBCopyFile` **(Many-Argument Workhorses)** (Impact: 112.1)
    * *Intent:* #?semantics # Copy a file and it's attributes for as much as we can. # Sends a callback with the num...
  * `revCheckObject` **(Many-Argument Workhorses)** (Impact: 88.9)
  * `__UpdateSettingsFromCodeFolder` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `__revSBCopyFolder` **(Many-Argument Workhorses)** (Impact: 70.7)
    * *Intent:* --- #?semantics # Copies a folder and all it's contents, under which we understand: # - (sub)folders...
  * `revSBDefaultStandaloneSettings` **(Compute Cores)** (Impact: 69.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 377 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 1232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 617`, Structural Keywords (return/def/void/export) `structural_boundaries: 1014`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 478`, FIXME / HACK Markers `fragile_debt: 14`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 88`, Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.611
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006529
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `extensions/script-libraries/drawing/drawing.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.598)
- **Top Global Matches:** file_cluster_4: 5.598, file_cluster_16: 8.745, file_cluster_15: 10.77
- **Magnitude:** 2603.98 | **LOC:** 3358 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_svgParseFeatureValue` **(Many-Argument Workhorses)** (Impact: 122.9)
    * *Intent:* /******************************************************************************* * * SVG VALUE PARSI...
  * `_svgEncode` **(Many-Argument Workhorses)** (Impact: 71.8)
  * `_svgCompilePaintServer` **(Many-Argument Workhorses)** (Impact: 68.0)
  * `svgSpecLoad` **(I/O & Config Routines)** (Impact: 64.0)
    * *Intent:* /* svgSpecLoad loads and parses a description of attributes, and the node types * they apply to. */
  * `_svgEncodePath` **(Many-Argument Workhorses)** (Impact: 56.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 360 instances
* *State Mutation (weighted view):* 1190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 556`, Structural Keywords (return/def/void/export) `structural_boundaries: 929`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 470`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 56`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ide-support/revsaveasstandalone.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.012)
- **Top Global Matches:** file_cluster_6: 6.012, file_cluster_8: 11.941, file_cluster_4: 13.108
- **Magnitude:** 2470.92 | **LOC:** 2675 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.942; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revCopyExternals` **(Many-Argument Workhorses)** (Impact: 99.1)
  * `revSaveAsWindowsStandalone` **(Many-Argument Workhorses)** (Impact: 91.9)
  * `revCopyResources` **(Many-Argument Workhorses)** (Impact: 86.8)
    * *Intent:* ##################################################################### # Copies general resources to ...
  * `revDoSaveAsStandalone` **(Many-Argument Workhorses)** (Impact: 82.0)
  * `revCopyDatabaseDrivers` **(Many-Argument Workhorses)** (Impact: 67.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 358 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 1174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 441`, Structural Keywords (return/def/void/export) `structural_boundaries: 884`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 458`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 42`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.942
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002702
  * `Imports (Out-Degree: 1):` pStack
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `revdb/src/revdb.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.792)
- **Top Global Matches:** file_cluster_4: 6.792, file_cluster_9: 8.919, file_cluster_15: 9.673
- **Magnitude:** 2310.92 | **LOC:** 2355 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.263; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.9%), Complexity Load (formerly Cognitive Load) (34.5%), Debt Markers (formerly Tech Debt) (19.0%)
- **Documentation Coverage:** 73.0159% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `REVDB_Connect` **(Many-Argument Workhorses)** (Impact: 67.7)
    * *Intent:* /// @param username The username to log into the database with. /// @param password The password to ...
  * `BindVariables` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* //extract arguments from variable list or array
  * `REVDB_QueryList` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `REVDB_ColumnNames` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /// @brief Lists the number of columns in a table or recordset /// @param pCursorOrConnectionId This...
  * `GetColumnByNumber` **(Many-Argument Workhorses)** (Impact: 34.2)
    * *Intent:* //utility function to get column data by number
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 439 instances
* *Manual Memory Allocation (weighted view):* 48
* *State Mutation (weighted view):* 1342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 63`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 464`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 129`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` dbdriver.h, dbdrivercommon.h, iossupport.h, large_buffer.h, math.h, osxsupport.h, external.h, support.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ide-support/revsaveasandroidstandalone.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.756)
- **Top Global Matches:** file_cluster_4: 5.756, file_cluster_16: 9.987, file_cluster_15: 11.066
- **Magnitude:** 2093.08 | **LOC:** 2184 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%)
- **Documentation Coverage:** 96.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revSaveAsMobileStandaloneMain` **(Many-Argument Workhorses)** (Impact: 527.3)
  * `ConvertArrayDimensionToXML` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `addAssetsToArchive` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `mapFilePath` **(Compute Cores)** (Impact: 45.2)
    * *Intent:* ################################################################################ -- MW-2013-06-13: [...
  * `addAssetsFromFolderToArchive` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 285 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 935
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 399`, Structural Keywords (return/def/void/export) `structural_boundaries: 797`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 365`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ide-support/revsaveasiosstandalone.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.683)
- **Top Global Matches:** file_cluster_8: 8.683, file_cluster_6: 8.866, file_cluster_4: 17.003
- **Magnitude:** 1997.8 | **LOC:** 2136 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Debt Markers (formerly Tech Debt) (90.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revSaveAsMobileStandaloneMain` **(Many-Argument Workhorses)** (Impact: 332.4)
  * `revCreateMobilePlist` **(Many-Argument Workhorses)** (Impact: 188.9)
  * `revCopyMobileFiles` **(Many-Argument Workhorses)** (Impact: 144.7)
    * *Intent:* -- The files list from the standalone builder contains relative and absolute references. -- -- Relat...
  * `revDecorateImageAssets` **(Many-Argument Workhorses)** (Impact: 63.0)
    * *Intent:* ################################################################################
  * `mapFilePath` **(Compute Cores)** (Impact: 49.8)
    * *Intent:* ################################################################################ -- MW-2013-06-13: [...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 276 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 17
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 949
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 782`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 397`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 29`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `revvideograbber/src/dsvideograbber.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.994)
- **Top Global Matches:** file_cluster_4: 6.994, file_cluster_12: 10.45, file_cluster_6: 11.623
- **Magnitude:** 1996.86 | **LOC:** 3085 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.62; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CDirectXVideoGrabber::GetStreamConfigbyColorSpaceSet` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* //! GetStreamConfigbyColorSpaceSet: use the user set color space to make a stream config to be used ...
  * `CDirectXVideoGrabber::InitCaptureGraph` **(Compute Cores)** (Impact: 67.3)
    * *Intent:* //! InitCaptureGraph: Initial a filter graph For AVI capture use
  * `CDirectXVideoGrabber::InitStillGraph` **(I/O & Config Routines)** (Impact: 51.0)
    * *Intent:* //!InitStillGraph, Initial a filter graph for Snapshot and video preview
  * `CDirectXVideoGrabber::GetFormatInfo` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `CDirectXVideoGrabber::GetCurrentCodecFilter` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* //! GetCurrentCodecFilter: get current select codec filter
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 339 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 1110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 380`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 432`, Commented-Out Code `dead_code: 10`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.62
  * `Betweenness (structural):` 0.000105 | `Closeness (structural):` 0.011622
  * `Imports (Out-Degree: 6):` ficommon.h, fiint.h, Vfw.h, core.h, dsvideograbber.h, external.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `builder/package_compiler.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.659)
- **Top Global Matches:** file_cluster_4: 5.659, file_cluster_16: 8.821, file_cluster_15: 10.087
- **Magnitude:** 1894.26 | **LOC:** 1836 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.375; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compilerParse` **(Many-Argument Workhorses)** (Impact: 241.2)
    * *Intent:* ################################################################################ -- Parsing builds a...
  * `compilerExecuteCopy` **(Many-Argument Workhorses)** (Impact: 101.4)
  * `packageCompilerBuild` **(Many-Argument Workhorses)** (Impact: 57.5)
    * *Intent:* -- Build the given installer component
  * `compilerExecute` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `createManifest` **(Stateful Encapsulated Methods)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 303 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 992
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 684`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 386`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.375
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000384
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `revzip/src/revzip.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.883)
- **Top Global Matches:** file_cluster_6: 5.883, file_cluster_8: 12.195, file_cluster_4: 12.868
- **Magnitude:** 1855.14 | **LOC:** 1544 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.263; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Complexity Load (formerly Cognitive Load) (70.9%), Debt Markers (formerly Tech Debt) (38.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revZipDescribeItem` **(Many-Argument Workhorses)** (Impact: 91.0)
  * `revZipExtractItemToVariable` **(Many-Argument Workhorses)** (Impact: 78.4)
  * `revZipExtractItemToFile` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `revZipEnumerateItems` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `revZipAddItemWithDataAndCompression` **(Many-Argument Workhorses)** (Impact: 43.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 351 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1055
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 353`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 16`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` CoreServices.h, cstdlib, cstring, errno.h, fcntl.h, iostream, list, map...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `revbrowser/src/revbrowser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.634)
- **Top Global Matches:** file_cluster_15: 6.634, file_cluster_4: 7.409, file_cluster_16: 8.329
- **Magnitude:** 1701.06 | **LOC:** 1970 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **7**; blast radius 1.65; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Debt Markers (formerly Tech Debt) (86.1%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revBrowserGetProp` **(Many-Argument Workhorses)** (Impact: 150.6)
    * *Intent:* // Description: // - "busy" : Returns true if the browser is in the middle of an operation // - "rec...
  * `revBrowserSetProp` **(Many-Argument Workhorses)** (Impact: 128.3)
  * `revBrowserCreateCallbackScript` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `BrowserInstances::Callback` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `XBrowserGetProp` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* // Returns the version of the browser external. // // Property: // XBrowser_Get("htmltext", [ pInsta...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 251 instances
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 787
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 285`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 37`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.000138 | `Closeness (structural):` 0.01287
  * `Imports (Out-Degree: 6):` cmath, core.h, cstdio, cstdlib, cstring, revbrowser.h, external.h
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `libfoundation/src/foundation-unicode.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.518)
- **Top Global Matches:** file_cluster_4: 5.518, file_cluster_12: 9.939, file_cluster_15: 9.995
- **Magnitude:** 1670.8 | **LOC:** 2463 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **13**; blast radius 2.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (92.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCUnicodeWildcardMatch` **(Many-Argument Workhorses)** (Impact: 167.8)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCUnicodeGetProperty` **(Many-Argument Workhorses)** (Impact: 97.5)
  * `MCUnicodeCanBreakWordBetween` **(Many-Argument Workhorses)** (Impact: 94.6)
    * *Intent:* // a__b being selected as a single word.
  * `MCUnicodeGetStringProperty` **(Many-Argument Workhorses)** (Impact: 43.7)
  * `MCUnicodeFirstIndexOf` **(Many-Argument Workhorses)** (Impact: 42.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 562
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 330`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 75`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 198`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.12
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.02499
  * `Imports (Out-Degree: 8):` foundation-auto.h, foundation-string-hash.h, foundation-text.h, foundation-unicode-private.h, foundation-unicode.h, limits, brkiter.h, coll.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `libgraphics/src/context.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.119)
- **Top Global Matches:** file_cluster_15: 6.119, file_cluster_16: 8.247, file_cluster_4: 8.771
- **Magnitude:** 1605.82 | **LOC:** 2543 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **18**; blast radius 0.638; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCGContextRenderEffect` **(Many-Argument Workhorses)** (Impact: 125.1)
  * `MCGContextDrawSkBitmap` **(Many-Argument Workhorses)** (Impact: 74.2)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCGContextMeasurePlatformText` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* // The transform is used when we are measuring text with the intention of drawing it scaled. The wid...
  * `MCGContextRenderEffects` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `MCGContextBeginWithEffects` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* // The 'shape' parameter is the rectangle in user-space of the area to which the effect // is to be ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 201 instances
* *State Mutation (weighted view):* 632
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 230`, Commented-Out Code `dead_code: 14`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 20`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.638
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.003454
  * `Imports (Out-Degree: 10):` SkBitmap.h, SkBlurImageFilter.h, SkBlurMaskFilter.h, SkCanvas.h, SkColorFilter.h, SkColorPriv.h, SkDevice.h, SkImageFilter.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `libbrowser/src/libbrowser_cef.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.877)
- **Top Global Matches:** file_cluster_4: 6.877, file_cluster_15: 7.522, file_cluster_12: 8.079
- **Magnitude:** 1511.92 | **LOC:** 2253 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.363; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (90.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCCefDictionaryToBrowserDictionary` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `MCCefListToBrowserList` **(Many-Argument Workhorses)** (Impact: 44.9)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCCefMenuFilterItems` **(Compute Cores)** (Impact: 44.8)
  * `OnProcessMessageReceived` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `OnLoadEnd` **(Many-Argument Workhorses)** (Impact: 26.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 207 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 125`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 250`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 24`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.363
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000767
  * `Imports (Out-Degree: 11):` core.h, cef_app.h, cef_parser.h, cef_scoped_temp_dir.h, libbrowser_cef.h, list, set, signal_restore_posix.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `libfoundation/src/foundation-pickle.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.56)
- **Top Global Matches:** file_cluster_8: 13.56, file_cluster_3: 14.202, file_cluster_6: 25.23
- **Magnitude:** 1464.72 | **LOC:** 1009 | **CtrlFlow:** 45.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.28; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.1%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCPickleReadField` **(Many-Argument Workhorses)** (Impact: 175.1)
  * `MCPickleWriteField` **(Many-Argument Workhorses)** (Impact: 142.4)
  * `MCPickleReadValueRef` **(Many-Argument Workhorses)** (Impact: 137.1)
  * `MCPickleWriteValueRef` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `MCPickleReadTypeInfoRefContents` **(Many-Argument Workhorses)** (Impact: 102.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 190`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.28
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002411
  * `Imports (Out-Degree: 12):` foundation-auto.h, foundation-private.h, foundation.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `toolchain/lc-compile/src/syntax-gen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.024)
- **Top Global Matches:** file_cluster_4: 5.024, file_cluster_16: 8.63, file_cluster_15: 8.924
- **Magnitude:** 1437.64 | **LOC:** 1932 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.263; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.1%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GenerateSyntaxRule` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `IsSyntaxNodeEqualTo` **(Many-Argument Workhorses)** (Impact: 87.0)
  * `GenerateSyntaxRuleTerm` **(Many-Argument Workhorses)** (Impact: 40.8)
  * `PrintSyntaxNode` **(Compute Cores)** (Impact: 33.7)
  * `ListSyntaxNodeUnreservedKeywords` **(Stateful Encapsulated Methods)** (Impact: 31.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 516
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 323`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 192`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 59`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Immutability (const/readonly/final) `immutability_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` allocate.h, assert.h, literal.h, outputfile.h, position.h, report.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/script-libraries/extension-utils/extension-utils.livecodescript` (LIVECODE | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.77)
- **Top Global Matches:** file_cluster_4: 5.77, file_cluster_6: 7.605, file_cluster_16: 12.877
- **Magnitude:** 1434.46 | **LOC:** 1830 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.375; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%), Complexity Load (formerly Cognitive Load) (72.3%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extensionIsBuiltin` **(Compute Cores)** (Impact: 47.1)
  * `extensionFetchFolderDetails` **(Defensive Guards)** (Impact: 47.1)
    * *Intent:* */
  * `__extensionAddFilesToPackage` **(Compute Cores)** (Impact: 42.7)
  * `extensionFetchMetadata` **(Compute Cores)** (Impact: 42.6)
    * *Intent:* */
  * `__extensionBuildPackage` **(Many-Argument Workhorses)** (Impact: 35.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 223 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 702
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 284`, Structural Keywords (return/def/void/export) `structural_boundaries: 523`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 256`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.375
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000384
  * `Imports (Out-Degree: 0):` it, pDocsParser
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `revmobile/src/revmobile.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.194)
- **Top Global Matches:** file_cluster_4: 5.194, file_cluster_12: 10.398, file_cluster_15: 10.65
- **Magnitude:** 1431.46 | **LOC:** 1455 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.263; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.1%), Complexity Load (formerly Cognitive Load) (73.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ForEachEmulator` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `revMobileReadFileRapi` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `revMobileListDevices` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// // This would be th...
  * `revMobileWriteFileRapi` **(Many-Argument Workhorses)** (Impact: 36.5)
  * `revMobileLaunchRapi` **(Many-Argument Workhorses)** (Impact: 30.4)
    * *Intent:* //////////
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 231 instances
* *State Mutation (weighted view):* 703
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 225`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 241`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` comutil.h, corecon.h, devemu.h, external.h, process.h, rapi2.h, stdio.h, windows.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `revbrowser/src/w32browser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.444)
- **Top Global Matches:** file_cluster_12: 7.444, file_cluster_4: 7.876, file_cluster_15: 8.363
- **Magnitude:** 1430.22 | **LOC:** 2060 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.399; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (88.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CWebEvents::Invoke` **(Many-Argument Workhorses)** (Impact: 111.2)
  * `CWebBrowser::CallScript` **(Many-Argument Workhorses)** (Impact: 53.5)
    * *Intent:* // Calls the specified active script function, passing the supplied arguments. Returns the function'...
  * `CWebBrowser::ExecuteScript` **(Compute Cores)** (Impact: 37.5)
    * *Intent:* // Executes the specified script and returns the value of the "result" global variable, allowing use...
  * `CWebBrowser::SetSelectedText` **(Compute Cores)** (Impact: 29.9)
  * `CWebBrowser::CallWindowProcHook` **(Many-Argument Workhorses)** (Impact: 23.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 210 instances
* *State Mutation (weighted view):* 702
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 282`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 102`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.399
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.000384
  * `Imports (Out-Degree: 6):` activscp.h, core.h, support.h, w32browser.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libscript/src/script-builder.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.172)
- **Top Global Matches:** file_cluster_4: 5.172, file_cluster_6: 10.39, file_cluster_15: 10.518
- **Magnitude:** 1413.82 | **LOC:** 2093 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.272; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (66.1%), Guard Balance (formerly Safety Score) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MCScriptEmitBytecodeInModuleA` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `MCScriptMapTypeToForeignPrimitiveTypeInModule` **(Many-Argument Workhorses)** (Impact: 44.8)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////////
  * `MCScriptDescribeBytecodeParameter` **(Compute Cores)** (Impact: 42.6)
    * *Intent:* //////////
  * `MCScriptAddImportToModule` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `MCScriptEndHandlerTypeInModule` **(Compute Cores)** (Impact: 31.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 431`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 146`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.272
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000512
  * `Imports (Out-Degree: 12):` foundation-auto.h, foundation.h, script.h, script-bytecode.hpp, script-private.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `libfoundation/test/test_memory.cpp` (CPP) | Magnitude: 27.16 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Test Assertions (test: 22), Explicit Casts & Conversions (explicit_casts: 11), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `libscript/src/module-bitwise.cpp` (CPP) | Magnitude: 29.58 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 12), Calls & Signatures With Arguments (args: 10), Space Indentation (indent_spaces: 9)
- `toolchain/lc-compile-ffi-java/src/outputfile.c` (C) | Magnitude: 29.02 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 12), Pointers & Addressing (pointers: 11), Immutability (const/readonly/final) (immutability_locks: 9)
- `tests/lcb/vm/interop-objc.lcb` (LIVECODE) | Magnitude: 131.48 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Tab Indentation (indent_tabs: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Function Declarations (func_start: 43)
- `tests/lcs/core/strings/filter.livecodescript` (LIVECODE) | Magnitude: 152.94 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 51), Comprehensions & Collection Pipelines (comprehensions: 22)
- `builder/installer/installeruiinstallcardbehavior.livecodescript` (LIVECODE) | Magnitude: 89.84 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `libfoundation/test/test_system-library.cpp` (CPP) | Magnitude: 49.12 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Pointers & Addressing (pointers: 48), Immutability (const/readonly/final) (immutability_locks: 31), Test Assertions (test: 30)
- `builder/user-guide-template.html` (HTML) | Magnitude: 125.06 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Tab Indentation (indent_tabs: 85), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 29)
- `tools/update_submodules.py` (PYTHON) | Magnitude: 0.19 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 61), State Mutation (state_mutation: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/lcs/core/interface/relayer.livecodescript` (LIVECODE) | Magnitude: 89.98 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 57), State Mutation (state_mutation: 44), UI Components (ui_framework: 38)
- `engine/test/test_lextable.cpp` (CPP) | Magnitude: 20.6 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Immutability (const/readonly/final) (immutability_locks: 9), Test Assertions (test: 7), Global State (globals: 6)
- `tests/lcs/core/graphics/graphics.livecodescript` (LIVECODE) | Magnitude: 137.88 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 59), UI Components (ui_framework: 44), Function Declarations (func_start: 29)
- `extensions/script-libraries/semver/tests/semver.livecodescript` (LIVECODE) | Magnitude: 77.64 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 11), Function Declarations (func_start: 10)
- `libfoundation/include/foundation-auto.h` (CPP) | Magnitude: 530.3 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 589), Space Indentation (indent_spaces: 368), Structural Keywords (return/def/void/export) (structural_boundaries: 329), Function Declarations (func_start: 191)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `extensions/script-libraries/extension-utils/resources/extension-utils.lc` (LIVECODE) | Magnitude: 37.64 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 10), Branches & Conditionals (branch: 7)
- `tests/ide-support/standalonebuilder/extensions.livecodescript` (LIVECODE) | Magnitude: 35.34 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 16), Function Declarations (func_start: 5)
- `extensions/libraries/toast/toast.lcb` (LIVECODE) | Magnitude: 51.98 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 12), Function Declarations (func_start: 4)
- `tests/lcs/core/debugging/_log.lc` (LIVECODE) | Magnitude: 8.48 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/lcs/core/multimedia/multimedia.livecodescript` (LIVECODE) | Magnitude: 34.64 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 13), Branches & Conditionals (branch: 10), Tab Indentation (indent_tabs: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `libbrowser/src/libbrowser_osx_webview.h` (OBJECTIVE-C) | Magnitude: 82.56 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Function Declarations (func_start: 34), Calls & Signatures With Arguments (args: 27), Pointers & Addressing (pointers: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/lcs/core/multimedia/recordconfig.livecodescript` (LIVECODE) | Magnitude: 26.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), Branches & Conditionals (branch: 7), Function Declarations (func_start: 3)
- `tests/lcs/core/constants/constants.livecodescript` (LIVECODE) | Magnitude: 10.82 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Variable Declarations (core_var_decl: 9), camelCase Names (design_camel_case: 9), Function Declarations (func_start: 3)
- `libfoundation/test/test_name.cpp` (CPP) | Magnitude: 51.5 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Pointers & Addressing (pointers: 28), Test Assertions (test: 13), Variable Declarations (core_var_decl: 13)
- `tests/lcs/core/network/network.livecodescript` (LIVECODE) | Magnitude: 146.42 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 29), Branches & Conditionals (branch: 25)
- `engine/test/test_path.cpp` (CPP) | Magnitude: 21.94 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Pointers & Addressing (pointers: 42), Test Assertions (test: 17), Locks & Synchronization (sync_locks: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lcidlc/src/Support.mm` (OBJECTIVE-C) | Magnitude: 4228.36 | Delta: **0.17** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1833), Space Indentation (indent_spaces: 770), Variable Declarations (core_var_decl: 706), State Mutation (state_mutation: 606)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `extensions/script-libraries/getopt/getopt.livecodescript` (LIVECODE) | Magnitude: 232.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Branches & Conditionals (branch: 45), State Mutation (state_mutation: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `libcore/include/core.h` (CPP) | Magnitude: 204.78 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 203), Calls & Signatures With Arguments (args: 126), Pointers & Addressing (pointers: 108), Tab Indentation (indent_tabs: 106)
- `libfoundation/test/test_proper-list.cpp` (CPP) | Magnitude: 18.98 | Delta: **0.176** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Pointers & Addressing (pointers: 14), Test Assertions (test: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `libbrowser/src/libbrowser_nsvalue.mm` (OBJECTIVE-C) | Magnitude: 143.8 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 83), Branches & Conditionals (branch: 29), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `revvideograbber/src/revvideograbber.cpp` -> **Severity: 0.096** (Bridge: 0.001 * Flux: 99.9987%)
- `revvideograbber/src/qtxvideograbber.mm` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 99.9999%)
- `libfoundation/src/foundation-objc.mm` -> **Severity: 0.054** (Bridge: 0.0006 * Flux: 96.2575%)
- `libfoundation/src/foundation-string.cpp` -> **Severity: 0.053** (Bridge: 0.0005 * Flux: 99.9997%)
- `libcore/src/core.cpp` -> **Severity: 0.052** (Bridge: 0.0005 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tests/_testlib.livecodescript` -> **Severity: 4.972** (Embedded: 0.0719 * Error Risk: 69.1946%)
- `libfoundation/src/foundation-string.cpp` -> **Severity: 2.21** (Embedded: 0.032 * Error Risk: 69.0677%)
- `libfoundation/include/foundation-stdlib.h` -> **Severity: 2.186** (Embedded: 0.0273 * Error Risk: 80.0%)
- `libfoundation/src/foundation-name.cpp` -> **Severity: 2.184** (Embedded: 0.0297 * Error Risk: 73.5296%)
- `libfoundation/include/foundation.h` -> **Severity: 2.16** (Embedded: 0.0365 * Error Risk: 59.1646%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/_testlib.livecodescript` -> **Severity: 4073.1** (Blast Radius: 40.731 * Doc Risk: 100.0%)
- `libfoundation/include/foundation.h` -> **Severity: 2310.0** (Blast Radius: 23.1 * Doc Risk: 100.0%)
- `libfoundation/src/foundation-value.cpp` -> **Severity: 1811.4** (Blast Radius: 18.114 * Doc Risk: 100.0%)
- `libfoundation/src/foundation-string.cpp` -> **Severity: 1035.0** (Blast Radius: 10.35 * Doc Risk: 100.0%)
- `libfoundation/include/foundation-auto.h` -> **Severity: 1001.4** (Blast Radius: 10.014 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 433 literal sites + 92 sites through wrappers = 525
- **`memory_alloc`:** 798 literal sites + 192 sites through wrappers = 990
- **`panics_and_aborts`:** 630 literal sites + 83 sites through wrappers = 713

- `new` (macro, memory_alloc, primitive): 119 call sites in 49 files -- `revdb/src/dbdriver.h`
- `Fatal_InternalInconsistency` (function, debug_prints, primitive): 20 call sites in 5 files -- `toolchain/libcompile/src/report.c`
- `Fatal_InternalInconsistency` (function, panics_and_aborts, primitive): 20 call sites in 5 files -- `toolchain/libcompile/src/report.c`
- `Fatal_OutOfMemory` (function, debug_prints, primitive): 20 call sites in 6 files -- `toolchain/libcompile/src/report.c`
- `Fatal_OutOfMemory` (function, panics_and_aborts, primitive): 20 call sites in 6 files -- `toolchain/libcompile/src/report.c`
- `error` (function, debug_prints, primitive): 12 call sites in 1 files -- `config.py`
- `error` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `config.py`
- `MCMemoryNewArray` (function, memory_alloc, via MCMemoryAllocate): 9 call sites in 1 files -- `libcore/src/core.cpp`
- `MCMemoryAllocate` (function, memory_alloc, primitive): 8 call sites in 1 files -- `libcore/src/core.cpp`
- `AnsiToWide` (function, memory_alloc, primitive): 6 call sites in 1 files -- `revmobile/src/revmobile.cpp`
- `_memory_malloc_size` (function, memory_alloc, primitive): 6 call sites in 1 files -- `libfoundation/test/test_memory.cpp`
- `PrintError` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `tests/_testrunner.lcb`
*(+59 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 32436 call pairs -- scoped 33.5%, unique 14.7%, ambiguous 3.3%, external 48.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 17070 | 44.2% | 17.1% | 5.3% | 33.4% |
| livecode | 11221 | 16.7% | 13.5% | 0.3% | 69.5% |
| objective-c | 2614 | 34.9% | 9.4% | 4.9% | 50.8% |
| c | 666 | 37.2% | 14.7% | 0.3% | 47.7% |
| python | 588 | 39.8% | 0.0% | 0.0% | 60.2% |
| shell | 121 | 14.0% | 0.0% | 0.0% | 86.0% |
| java | 83 | 36.1% | 0.0% | 4.8% | 59.0% |
| html | 40 | 5.0% | 0.0% | 0.0% | 95.0% |
| perl | 33 | 27.3% | 0.0% | 0.0% | 72.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 652 source files by call graph, 129 headers by include count, 1774 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libfoundation/src/foundation-string.cpp` | 81 | 400 | 842 |
| `libfoundation/src/foundation-value.cpp` | 58 | 409 | 956 |
| `libfoundation/src/foundation-error.cpp` | 38 | 148 | 339 |
| `libfoundation/src/foundation-name.cpp` | 33 | 95 | 206 |
| `libfoundation/src/foundation-proper-list.cpp` | 31 | 96 | 222 |

| Header | Files that include it |
|---|---|
| `libfoundation/include/foundation.h` | 91 |
| `libfoundation/include/foundation-auto.h` | 80 |
| `libcore/include/core.h` | 34 |
| `libfoundation/src/foundation-private.h` | 29 |
| `libfoundation/src/system-private.h` | 17 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| icu | 5 | 58 | 22 |
| android.app | 2 | 2 | 0 |
| android.content | 2 | 2 | 0 |
| android.view | 2 | 2 | 0 |
| freetype | 2 | 15 | 6 |
| glib | 2 | 5 | 2 |
| android.net | 1 | 1 | 0 |
| android.util | 1 | 1 | 0 |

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
