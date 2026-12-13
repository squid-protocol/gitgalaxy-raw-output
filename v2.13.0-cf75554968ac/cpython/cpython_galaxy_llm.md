# ARCHITECTURAL_BRIEF: cpython
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/python/cpython` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3818 analyzed artifact(s), 1398038 LOC.
- **Load-bearing artifact:** `Lib/unittest/__init__.py` -- 936 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Modules/posixmodule.c` -- pulls in 98 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Python/Python-ast.c` at magnitude 17875.62 (structural weight, not risk).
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
| Total Artifacts | 5603 |
| Analyzed Artifacts (Scanned) | 3818 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1785 |
| Total LOC | 1398038 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 68.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5484 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2061 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9014 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 146 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 2175 | 722250 | 57.0% |
| C | 1055 | 646963 | 27.6% |
| PLAINTEXT | 171 | 0 | 4.5% |
| XML | 134 | 8 | 3.5% |
| MARKDOWN | 59 | 0 | 1.5% |
| SHELL | 48 | 1025 | 1.3% |
| YAML | 40 | 2606 | 1.0% |
| JSON | 30 | 729 | 0.8% |
| BATCH | 29 | 1649 | 0.8% |
| OBJECTIVE-C | 15 | 904 | 0.4% |
| MAKEFILE | 11 | 3496 | 0.3% |
| CPP | 10 | 3918 | 0.3% |
| JAVASCRIPT | 8 | 1905 | 0.2% |
| POWERSHELL | 6 | 249 | 0.2% |
| KOTLIN | 5 | 332 | 0.1% |
| CSS | 5 | 2550 | 0.1% |
| M4 | 5 | 6743 | 0.1% |
| HTML | 4 | 1616 | 0.1% |
| CSV | 4 | 999 | 0.1% |
| ASSEMBLY | 2 | 61 | 0.1% |
| TYPESCRIPT | 2 | 35 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 18 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3789 |
| utf-8 | bom | 11 |
| cp1252 | cp1252-fallback | 10 |
| latin-1 | latin-1-fallback | 8 |

> 2 guessed file(s) read as double-byte text that decodes strictly as gbk: if that is the estate's code page, rescan with `--source-encoding gbk` (or the right one of those). E.g. `Lib/test/cjkencodings/gb2312.txt`, `Lib/test/cjkencodings/gbk.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as big5: if that is the estate's code page, rescan with `--source-encoding big5` (or the right one of those). E.g. `Lib/test/cjkencodings/big5.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `Lib/test/cjkencodings/euc_jp.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `Lib/test/cjkencodings/euc_kr.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as shift_jis / gbk: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `Lib/test/cjkencodings/shift_jis.txt`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 21%, Parameter Forwarders Files 21%, Large Core Modules (3) 18%, Declarative / Non-Code 13%, Encapsulated Accessors Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3580 | 93.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 230 | 6.0% |
| Static: Minified & Vendor Opaque Mass | 8 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1785*

**Composition by Extension & Reason:**
- `.rst`: 548x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 232x Excluded (Unsupported Extension: '.rst'), 7x Excluded (ignored directory: Build)
- `.dectest`: 143x Excluded (Unsupported Extension: '.decTest')
- `.py`: 44x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 20x Excluded (ignored directory: build), 13x Excluded (Embedded Hex Payload: 1024 hex tokens in 699 LOC)
- `.toml`: 69x Excluded (Unsupported Extension: '.toml'), 8x Unsupported Format (.toml), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.vcxproj`: 55x Excluded (Unsupported Extension: '.vcxproj'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 54x Excluded (Explicitly Denied Extension: '.png')
- `.filters`: 52x Excluded (Unsupported Extension: '.filters')
- `no_extension`: 19x Unsupported Format (.undeterminable), 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (Binary Format Detected)
- `.h`: 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 2140 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2438 LOC)
- `.wxs`: 44x Unsupported Format (.wxs)
- `.wixproj`: 30x Unsupported Format (.wixproj)
- `.icns`: 18x Excluded (Unsupported Extension: '.icns')
- `.c`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 2090 LOC), 1x Excluded (Machine-Generated Source Code Signature: 958 LOC)
- `.html`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 63 exceeds 500 chars), 1x Excluded (Saturation: Line 27 exceeds 500 chars)
- `.gif`: 13x Excluded (Explicitly Denied Extension: '.gif')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 26.8 | 22.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.5 | 47.2 | 54.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.7 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.2 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.0 | 90.6 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 25.3 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 19881 | 1594 | 13 | `Lib/test/test_itertools.py` |
| cleanup | 26589 | 1316 | 14 | `Lib/test/test_typing.py` |
| guards | 77973 | 2260 | 52 | `Include/internal/pycore_unicodeobject_generated.h` |
| danger | 27515 | 2018 | 19 | `Lib/test/test_subprocess.py` |
| concurrency | 13071 | 672 | 3 | `Lib/test/test_asyncio/test_locks.py` |
| connectivity | 84427 | 2868 | 57 | `Lib/test/test_typing.py` |
| io | 12394 | 784 | 5 | `Lib/test/test_socket.py` |
| crypto | 64 | 48 | 0 | `Lib/test/test_httplib.py` |
| ipc | 2052 | 206 | 0 | `Lib/test/test_subprocess.py` |
| time | 2168 | 188 | 0 | `Lib/test/datetimetester.py` |
| serialization | 1203 | 187 | 0 | `Lib/test/test_xml_etree.py` |
| regex | 2105 | 270 | 0 | `Lib/test/test_re.py` |
| events | 2664 | 217 | 0 | `configure.ac` |
| tests | 140519 | 1058 | 71 | `Lib/test/test_typing.py` |
| docs | 12812 | 1377 | 8 | `Lib/tkinter/__init__.py` |
| debt | 9618 | 1197 | 6 | `Tools/peg_generator/pegen/c_generator.py` |
| mutation | 436736 | 2792 | 311 | `Python/Python-ast.c` |
| dead_code | 32991 | 1570 | 22 | `Lib/test/test_typing.py` |
| credential | 166 | 31 | 0 | `Lib/test/test_zoneinfo/data/zoneinfo_data.json` |
| threat | 2316 | 171 | 0 | `Lib/test/test_lzma.py` |
| ml_ai | 832 | 54 | 0 | `Modules/_decimal/libmpdec/mpdecimal.c` |
| ui | 384 | 31 | 0 | `Lib/profiling/sampling/_heatmap_assets/heatmap.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Lib/test/test_socket.py` (Hits: 433)
- `Lib/test/test_ssl.py` (Hits: 400)
- `Lib/test/test_tarfile.py` (Hits: 382)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`Lib/unittest/__init__.py`) — 936 inbound connections
2. **case.py** (`Lib/unittest/case.py`) — 881 inbound connections
3. **__init__.py** (`Lib/test/support/__init__.py`) — 614 inbound connections
4. **os.py** (`Lib/os.py`) — 585 inbound connections
5. **errors.c** (`Python/errors.c`) — 447 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **posixmodule.c** (`Modules/posixmodule.c`) — 98 outbound dependencies
2. **Python.h** (`Include/Python.h`) — 94 outbound dependencies
3. **__init__.py** (`Lib/test/test_import/__init__.py`) — 75 outbound dependencies
4. **test_inspect.py** (`Lib/test/test_inspect/test_inspect.py`) — 66 outbound dependencies
5. **__init__.py** (`Lib/test/support/__init__.py`) — 60 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `obj2ast_stmt` **(Many-Argument Workhorses)** (@ `Python/Python-ast.c`) -> Impact: **1659.6** | LOC: 2692
- `dummy_func` **(Many-Argument Workhorses)** (@ `Python/bytecodes.c`) -> Impact: **1546.0** | LOC: 6187
- `obj2ast_expr` **(Many-Argument Workhorses)** (@ `Python/Python-ast.c`) -> Impact: **1209.1** | LOC: 1911
- `add_ast_annotations` **(Many-Argument Workhorses)** (@ `Python/Python-ast.c`) -> Impact: **1144.8** | LOC: 4341
- `sock_initobj_impl` **(Many-Argument Workhorses)** (@ `Modules/socketmodule.c`) -> Impact: **712.1** | LOC: 2044
- `_socket_socket_sendmsg_impl` **(Many-Argument Workhorses)** (@ `Modules/socketmodule.c`) -> Impact: **710.5** | LOC: 2012
- `tok_get_normal_mode` **(Many-Argument Workhorses)** (@ `Parser/lexer/lexer.c`) -> Impact: **652.5** | LOC: 891
- `convertsimple` **(Many-Argument Workhorses)** (@ `Python/getargs.c`) -> Impact: **531.4** | LOC: 671
  * *Intent:* */
- `_Py_dg_dtoa` **(Many-Argument Workhorses)** (@ `Python/dtoa.c`) -> Impact: **504.0** | LOC: 609
  * *Intent:* call to _Py_dg_freedtoa. */
- `dummy_func` **(I/O & Config Routines)** (@ `Python/optimizer_bytecodes.c`) -> Impact: **462.4** | LOC: 2028

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Lib/test` | 439 | 248723.65 | 26.72% | 0.0% |
| `Lib` | 146 | 114068.12 | 48.69% | 17.4% |
| `Python` | 115 | 97350.26 | 43.92% | 29.19% |
| `Modules` | 120 | 93193.8 | 37.91% | 34.67% |
| `Objects` | 55 | 72411.34 | 47.15% | 29.39% |
| `Lib/test/test_asyncio` | 42 | 40514.9 | 40.83% | 0.0% |
| `Modules/clinic` | 79 | 31008.34 | 41.59% | 0.13% |
| `Lib/idlelib` | 75 | 17671.66 | 40.98% | 19.66% |
| `Lib/test/test_capi` | 41 | 14403.82 | 22.33% | 0.0% |
| `Lib/asyncio` | 35 | 13858.04 | 54.12% | 17.22% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Lib/asyncio/protocols.py` -> **100.0%** Exposure
- `Lib/codecs.py` -> **100.0%** Exposure
- `Lib/multiprocessing/dummy/connection.py` -> **100.0%** Exposure
- `Lib/queue.py` -> **100.0%** Exposure
- `Lib/idlelib/idle_test/test_calltip.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Android/android-env.sh` -> **100.0%** Exposure
- `Mac/BuildScript/scripts/postflight.patch-profile` -> **100.0%** Exposure
- `Misc/python-config.sh.in` -> **100.0%** Exposure
- `Modules/makesetup` -> **100.0%** Exposure
- `Tools/wasm/wasi-env` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Lib/test/test_typing.py` -> **546** Orphaned Functions | **123** Duplicates
- `Lib/test/test_email/test_email.py` -> **473** Orphaned Functions | **0** Duplicates
- `Lib/test/test_inspect/test_inspect.py` -> **334** Orphaned Functions | **128** Duplicates
- `Lib/test/test_socket.py` -> **415** Orphaned Functions | **39** Duplicates
- `Lib/test/test_email/test__header_value_parser.py` -> **367** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `Lib/ssl.py` -> **25.2695%** Exposure
- `Lib/test/test_ssl.py` -> **7.0836%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `71` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `17897` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Python/Python-ast.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_6: 7.291, file_cluster_8: 10.887, file_cluster_4: 14.702
- **Magnitude:** 17875.62 | **LOC:** 18576 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **11**; blast radius 0.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obj2ast_stmt` **(Many-Argument Workhorses)** (Impact: 1659.6)
  * `obj2ast_expr` **(Many-Argument Workhorses)** (Impact: 1209.1)
  * `add_ast_annotations` **(Many-Argument Workhorses)** (Impact: 1144.8)
  * `ast2obj_stmt` **(Many-Argument Workhorses)** (Impact: 425.6)
  * `init_types` **(Compute Cores)** (Impact: 376.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2766 instances
* *State Mutation (weighted view):* 8526
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3884`, Structural Keywords (return/def/void/export) `structural_boundaries: 2390`, Calls & Signatures With Arguments `args: 1478`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 209`, State Mutation `state_mutation: 2994`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 181`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.061586
  * `Imports (Out-Degree: 38):` Python.h, pycore_ast.h, pycore_ast_state.h, pycore_ceval.h, pycore_lock.h, pycore_modsupport.h, pycore_pystate.h, pycore_runtime.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `Objects/unicodeobject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.845)
- **Top Global Matches:** file_cluster_6: 6.845, file_cluster_4: 8.917, file_cluster_16: 16.976
- **Magnitude:** 11913.8 | **LOC:** 14992 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **267** in-repo importer(s); it depends on **41**; blast radius 2.354; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%), Guard Balance (formerly Safety Score) (68.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unicode_fromformat_arg` **(Many-Argument Workhorses)** (Impact: 272.7)
  * `_PyUnicode_DecodeUnicodeEscapeInternal2` **(Many-Argument Workhorses)** (Impact: 187.1)
    * *Intent:* /* --- Unicode Escape Codec ----------------------------------------------- */
  * `replace` **(Many-Argument Workhorses)** (Impact: 157.0)
  * `PyUnicode_DecodeUTF7Stateful` **(Many-Argument Workhorses)** (Impact: 123.8)
    * *Intent:* /* The decoder. The only state we preserve is our read position, * i.e. how many characters we have ...
  * `unicode_decode_utf8_impl` **(Many-Argument Workhorses)** (Impact: 105.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1579 instances
* *State Mutation (weighted view):* 4871
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2262`, Structural Keywords (return/def/void/export) `structural_boundaries: 1456`, Calls & Signatures With Arguments `args: 747`, Function Declarations `func_start: 354`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 108`, State Mutation `state_mutation: 1713`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 274`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 239`, Immutability (const/readonly/final) `immutability_locks: 479`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.354
  * `Betweenness (structural):` 0.003011 | `Closeness (structural):` 0.101031
  * `Imports (Out-Degree: 86):` Python.h, unicodeobject.c.h, pycore_abstract.h, pycore_bytes_methods.h, pycore_bytesobject.h, pycore_ceval.h, pycore_codecs.h, pycore_critical_section.h...
  * `Imported By (In-Degree: 267):` (Excluded from Brief to save tokens)

### `Modules/posixmodule.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.94)
- **Top Global Matches:** file_cluster_4: 8.94, file_cluster_16: 12.562, file_cluster_6: 13.475
- **Magnitude:** 8295.24 | **LOC:** 18842 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **98**; blast radius 0.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `all_ins` **(Compute Cores)** (Impact: 362.6)
  * `os_sendfile_impl` **(Many-Argument Workhorses)** (Impact: 136.8)
  * `win32_xstat_slow_impl` **(Many-Argument Workhorses)** (Impact: 123.3)
  * `py_posix_spawn` **(Many-Argument Workhorses)** (Impact: 111.7)
  * `os_utime_impl` **(Many-Argument Workhorses)** (Impact: 110.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 869 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 2708
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1792`, Structural Keywords (return/def/void/export) `structural_boundaries: 1380`, Calls & Signatures With Arguments `args: 1067`, Function Declarations `func_start: 367`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 970`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 220`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 32`, Imports & Includes `import: 105`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Immutability (const/readonly/final) `immutability_locks: 89`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 0.000319 | `Closeness (structural):` 0.066682
  * `Imports (Out-Degree: 67):` ProcessSnapshot.h, Python.h, aclapi.h, posixmodule.c.h, copyfile.h, crt_externs.h, limits.h, direct.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `Modules/_decimal/libmpdec/mpdecimal.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.201)
- **Top Global Matches:** file_cluster_4: 5.201, file_cluster_6: 10.127, file_cluster_16: 11.082
- **Magnitude:** 7181.28 | **LOC:** 9016 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **16**; blast radius 0.278; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mpd_qdivmod` **(Many-Argument Workhorses)** (Impact: 94.4)
    * *Intent:* /* Internal function. */
  * `_mpd_qdiv` **(Many-Argument Workhorses)** (Impact: 90.7)
    * *Intent:* /* Divide a by b. */
  * `mpd_qpowmod` **(Many-Argument Workhorses)** (Impact: 85.9)
    * *Intent:* /* The powmod function: (base**exp) % mod */
  * `mpd_qpow` **(Many-Argument Workhorses)** (Impact: 83.0)
    * *Intent:* /* The power function: base**exp */
  * `_mpd_base_ndivmod` **(Many-Argument Workhorses)** (Impact: 69.6)
    * *Intent:* * Internal function for large numbers: * * q, r = divmod(coeff(a), coeff(b)) * * Strategy: Multiply ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 911 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *State Mutation (weighted view):* 2886
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1126`, Structural Keywords (return/def/void/export) `structural_boundaries: 738`, Calls & Signatures With Arguments `args: 367`, Function Declarations `func_start: 304`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 1064`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* Public / Exported Surface `api: 198`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Immutability (const/readonly/final) `immutability_locks: 454`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.278
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.003739
  * `Imports (Out-Degree: 13):` assert.h, basearith.h, bits.h, constants.h, convolute.h, crt.h, fenv.h, float.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `Objects/typeobject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.143)
- **Top Global Matches:** file_cluster_4: 8.143, file_cluster_12: 9.76, file_cluster_16: 10.335
- **Magnitude:** 7138.5 | **LOC:** 12874 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **157** in-repo importer(s); it depends on **30**; blast radius 2.07; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.3%), Guard Balance (formerly Safety Score) (62.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyType_FromMetaclass` **(Many-Argument Workhorses)** (Impact: 191.3)
  * `update_one_slot` **(Many-Argument Workhorses)** (Impact: 99.3)
    * *Intent:* * There are some further special cases for specific slots, like supporting * __hash__ = None for tp_...
  * `inherit_slots` **(Many-Argument Workhorses)** (Impact: 70.4)
  * `subtype_dealloc` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `object_getstate_default` **(Many-Argument Workhorses)** (Impact: 51.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 764 instances
* *State Mutation (weighted view):* 2381
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1533`, Structural Keywords (return/def/void/export) `structural_boundaries: 1296`, Calls & Signatures With Arguments `args: 847`, Function Declarations `func_start: 418`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 193`, State Mutation `state_mutation: 853`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 60`
* *Architecture:* Public / Exported Surface `api: 95`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 244`, Documentation Blocks `doc: 1`, Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.07
  * `Betweenness (structural):` 0.001491 | `Closeness (structural):` 0.092379
  * `Imports (Out-Degree: 74):` Python.h, typeobject.c.h, opcode.h, pycore_abstract.h, pycore_call.h, pycore_cell.h, pycore_code.h, pycore_descrobject.h...
  * `Imported By (In-Degree: 157):` (Excluded from Brief to save tokens)

### `Lib/test/_test_multiprocessing.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.181)
- **Top Global Matches:** file_cluster_12: 9.181, file_cluster_15: 9.8, file_cluster_16: 9.814
- **Magnitude:** 6267.74 | **LOC:** 7490 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **47**; blast radius 0.411; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (76.4%), Guard Balance (formerly Safety Score) (60.2%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 97.0427% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install_tests_in_module_dict` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* # # Functions used to create test cases from the base ones in this module #
  * `test_many_processes` **(Compute Cores)** (Impact: 21.5)
  * `test_heap` **(Compute Cores)** (Impact: 20.1)
  * `test_wait_socket` **(Compute Cores)** (Impact: 17.3)
  * `_kill_process` **(Many-Argument Workhorses)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 246 instances
* *Amplified Cascading Flux:* 516 instances
* *Async & Concurrency (weighted view):* 1517
* *State Mutation (weighted view):* 2411
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 425`, Structural Keywords (return/def/void/export) `structural_boundaries: 1052`, Calls & Signatures With Arguments `args: 522`, Function Declarations `func_start: 507`, Class / Struct Declarations `class_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 1379`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* File & Network I/O `io: 51`, Public / Exported Surface `api: 434`, Async & Concurrency `concurrency: 287`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 174`, Documentation Blocks `doc: 23`, Test Assertions `test: 1169`, Locks & Synchronization `sync_locks: 102`, Resource Cleanup (close/free/dispose) `cleanup: 350`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.003141
  * `Imports (Out-Degree: 66):` array, atexit, collections.abc, ctypes, errno, functools, gc, glob...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `Lib/test/test_capi/test_opt.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.988)
- **Top Global Matches:** file_cluster_15: 6.988, file_cluster_12: 7.504, file_cluster_11: 8.685
- **Magnitude:** 5814.8 | **LOC:** 4774 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 21.2%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.2%), Guard Balance (formerly Safety Score) (75.3%), Complexity Load (formerly Cognitive Load) (31.0%), Connectivity (formerly Api Exposure) (14.6%)
- **Documentation Coverage:** 98.8561% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalidate_object` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* # Generate a new set of functions at each call ns = {} func_src = "\n".join( f"""
  * `test_143092` **(Compute Cores)** (Impact: 14.8)
  * `test_executor_side_exits_create_another_executor` **(Compute Cores)** (Impact: 14.4)
  * `test_combine_stack_space_checks_large_framesize` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* # Create a function with a large framesize. This ensures _CHECK_STACK_SPACE is # actually doing its ...
  * `test_int_type_propagation_through_frame` **(Compute Cores)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 941 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 3084
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 443`, Structural Keywords (return/def/void/export) `structural_boundaries: 884`, Calls & Signatures With Arguments `args: 539`, Function Declarations `func_start: 539`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 1202`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 40`, Unreferenced Definitions `unreferenced_by_name: 237`
* *Architecture:* Public / Exported Surface `api: 503`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 6`, Test Assertions `test: 1178`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` _opcode, _testinternalcapi, contextlib, gc, itertools, math, os, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Modules/_pickle.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.621)
- **Top Global Matches:** file_cluster_4: 5.621, file_cluster_6: 10.316, file_cluster_16: 10.748
- **Magnitude:** 5481.3 | **LOC:** 8277 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.6%), Guard Balance (formerly Safety Score) (66.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_reduce` **(Many-Argument Workhorses)** (Impact: 187.5)
    * *Intent:* /* We're saving obj, and args is the 2-thru-5 tuple returned by the * appropriate __reduce__ method ...
  * `save` **(Many-Argument Workhorses)** (Impact: 142.9)
  * `save_global` **(Many-Argument Workhorses)** (Impact: 141.2)
  * `batch_dict` **(Many-Argument Workhorses)** (Impact: 82.9)
    * *Intent:* /* iter is an iterator giving (key, value) pairs, and we batch up chunks of * MARK key value ... key...
  * `save_long` **(Many-Argument Workhorses)** (Impact: 68.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 716 instances
* *State Mutation (weighted view):* 2222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1106`, Structural Keywords (return/def/void/export) `structural_boundaries: 804`, Calls & Signatures With Arguments `args: 400`, Function Declarations `func_start: 208`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 790`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Immutability (const/readonly/final) `immutability_locks: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 57):` Python.h, _pickle.c.h, pycore_bytesobject.h, pycore_ceval.h, pycore_critical_section.h, pycore_long.h, pycore_moduleobject.h, pycore_object.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Lib/_pydecimal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.043)
- **Top Global Matches:** file_cluster_4: 5.043, file_cluster_16: 10.01, file_cluster_15: 10.124
- **Magnitude:** 5451.56 | **LOC:** 6413 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 0.45; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 15.8151% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__pow__` **(Many-Argument Workhorses)** (Impact: 120.3)
    * *Intent:* """Return self ** other [ % modulo]. With two arguments, compute self**other. With three arguments, ...
  * `_power_exact` **(Many-Argument Workhorses)** (Impact: 106.3)
    * *Intent:* """Attempt to compute self**other exactly. Given Decimals self and other and an integer p, attempt t...
  * `__new__` **(Stateful Encapsulated Methods)** (Impact: 83.5)
    * *Intent:* # Generally, the value of the Decimal instance is given by # (-1)**_sign * _int * 10**_exp # Special...
  * `__format__` **(Many-Argument Workhorses)** (Impact: 73.6)
    * *Intent:* # PEP 3101 support. the _localeconv keyword argument should be # considered private: it's provided f...
  * `compare_total` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* """Compares self to other using the abstract representations. This is not like the standard compare,...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 815 instances
* *State Mutation (weighted view):* 2589
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 848`, Structural Keywords (return/def/void/export) `structural_boundaries: 867`, Calls & Signatures With Arguments `args: 241`, Function Declarations `func_start: 240`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 959`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 177`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 224`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.45
  * `Betweenness (structural):` 0.000126 | `Closeness (structural):` 0.096909
  * `Imports (Out-Degree: 8):` collections, contextvars, itertools, locale, math, numbers, re, sys...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Lib/test/test_typing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.586)
- **Top Global Matches:** file_cluster_5: 9.586, file_cluster_0: 10.54, file_cluster_12: 10.794
- **Magnitude:** 5433.1 | **LOC:** 11170 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 0.081; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (41.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.5%), Complexity Load (formerly Cognitive Load) (16.5%), Connectivity (formerly Api Exposure) (15.5%)
- **Documentation Coverage:** 99.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `template_replace` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* """Renders templates with possible combinations of replacements. Example 1: Suppose that: templates ...
  * `test_all_exported_names` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* # ensure all dynamically created objects are actualised for name in typing.__all__: getattr(typing, ...
  * `test_pickle` **(Generic / Templated Code)** (Impact: 13.7)
  * `test_all_repr_eq_any` **(Defensive Guards)** (Impact: 13.4)
  * `test_variadic_parameters` **(I/O & Config Routines)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 157 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 46
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 1467
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 3262`, Calls & Signatures With Arguments `args: 1070`, Function Declarations `func_start: 1062`, Class / Struct Declarations `class_start: 870`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 164`, Process Exit, Eval & Shell Execution `high_risk_execution: 47`, State Mutation `state_mutation: 1153`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 123`, Unreferenced Definitions `unreferenced_by_name: 546`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1430`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 145`, Documentation Blocks `doc: 13`, Test Assertions `test: 3593`, Immutability (const/readonly/final) `immutability_locks: 157`, Resource Cleanup (close/free/dispose) `cleanup: 594`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.081
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.001246
  * `Imports (Out-Degree: 51):` abc, annotationlib, collections, collections.abc, contextlib, copy, dataclasses, doctest...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Objects/longobject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.64)
- **Top Global Matches:** file_cluster_4: 8.64, file_cluster_6: 10.696, file_cluster_12: 12.834
- **Magnitude:** 5370.62 | **LOC:** 6969 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **320** in-repo importer(s); it depends on **15**; blast radius 2.515; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (74.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyLong_AsNativeBytes` **(Many-Argument Workhorses)** (Impact: 150.0)
  * `long_pow` **(Many-Argument Workhorses)** (Impact: 112.0)
    * *Intent:* /* pow(v, w, x) */
  * `long_format_binary` **(Many-Argument Workhorses)** (Impact: 101.6)
    * *Intent:* if alternate is nonzero. */
  * `_PyLong_AsByteArray` **(Many-Argument Workhorses)** (Impact: 89.4)
  * `PyLong_FromString` **(Many-Argument Workhorses)** (Impact: 87.2)
    * *Intent:* /* Parses an int from a bytestring. Leading and trailing whitespace will be * ignored. * * If succes...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 876 instances
* *State Mutation (weighted view):* 2739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 826`, Structural Keywords (return/def/void/export) `structural_boundaries: 472`, Calls & Signatures With Arguments `args: 338`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 222`, State Mutation `state_mutation: 987`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 164`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.515
  * `Betweenness (structural):` 0.001346 | `Closeness (structural):` 0.099667
  * `Imports (Out-Degree: 39):` Python.h, longobject.c.h, float.h, pycore_bitutils.h, pycore_call.h, pycore_freelist.h, pycore_initconfig.h, pycore_long.h...
  * `Imported By (In-Degree: 320):` (Excluded from Brief to save tokens)

### `Modules/socketmodule.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.388)
- **Top Global Matches:** file_cluster_4: 6.388, file_cluster_6: 9.551, file_cluster_16: 12.015
- **Magnitude:** 5347.14 | **LOC:** 9359 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 16.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **35**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.3%), Guard Balance (formerly Safety Score) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sock_initobj_impl` **(Many-Argument Workhorses)** (Impact: 712.1)
  * `_socket_socket_sendmsg_impl` **(Many-Argument Workhorses)** (Impact: 710.5)
  * `getsockaddrarg` **(Many-Argument Workhorses)** (Impact: 376.7)
    * *Intent:* through len_ret. */
  * `makesockaddr` **(Many-Argument Workhorses)** (Impact: 140.3)
    * *Intent:* to determine what kind of address it really is. */ /*ARGSUSED*/
  * `sock_call_ex` **(Many-Argument Workhorses)** (Impact: 88.4)
    * *Intent:* called with the GIL released. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 510 instances
* *State Mutation (weighted view):* 1630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 803`, Structural Keywords (return/def/void/export) `structural_boundaries: 794`, Calls & Signatures With Arguments `args: 498`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 610`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 13`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 44):` AvailabilityMacros.h, Python.h, Rpc.h, addrinfo.h, inet.h, socketmodule.c.h, fcntl.h, getaddrinfo.c...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Lib/test/test_asyncio/test_locks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.151)
- **Top Global Matches:** file_cluster_12: 8.151, file_cluster_7: 10.183, file_cluster_5: 10.86
- **Magnitude:** 5316.94 | **LOC:** 1826 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (49.6%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_repr` **(Compute Cores)** (Impact: 9.6)
  * `test_wait` **(Compute Cores)** (Impact: 8.8)
  * `test_acquire` **(Compute Cores)** (Impact: 8.7)
  * `test_acquire` **(Compute Cores)** (Impact: 8.2)
  * `test_notify` **(Compute Cores)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 685 instances
* *Amplified Cascading Flux:* 88 instances
* *Async & Concurrency (weighted view):* 4213
* *State Mutation (weighted view):* 510
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 505`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 334`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Public / Exported Surface `api: 145`, Async & Concurrency `concurrency: 788`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 1`, Test Assertions `test: 417`, Locks & Synchronization `sync_locks: 161`, Resource Cleanup (close/free/dispose) `cleanup: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` asyncio, collections, re, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Objects/dictobject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.974)
- **Top Global Matches:** file_cluster_4: 9.974, file_cluster_12: 11.393, file_cluster_16: 12.436
- **Magnitude:** 5307.76 | **LOC:** 8326 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **125** in-repo importer(s); it depends on **19**; blast radius 1.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dictiter_iternextitem` **(Many-Argument Workhorses)** (Impact: 429.6)
  * `_PyDict_FromKeys` **(Many-Argument Workhorses)** (Impact: 74.8)
    * *Intent:* /* Internal version of dict.from_keys(). It is subclass-friendly. */
  * `dict_setdefault_ref_lock_held` **(Many-Argument Workhorses)** (Impact: 73.6)
  * `dictresize` **(Many-Argument Workhorses)** (Impact: 63.5)
    * *Intent:* */
  * `store_instance_attr_lock_held` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* // Called with either the object's lock or the dict's lock held // depending on whether or not a dic...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 571 instances
* *State Mutation (weighted view):* 1782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 946`, Structural Keywords (return/def/void/export) `structural_boundaries: 708`, Calls & Signatures With Arguments `args: 466`, Function Declarations `func_start: 282`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 161`, State Mutation `state_mutation: 640`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 230`, Test Assertions `test: 60`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.192
  * `Betweenness (structural):` 0.00037 | `Closeness (structural):` 0.088196
  * `Imports (Out-Degree: 49):` Python.h, dictobject.c.h, pycore_bitutils.h, pycore_call.h, pycore_ceval.h, pycore_code.h, pycore_critical_section.h, pycore_dict.h...
  * `Imported By (In-Degree: 125):` (Excluded from Brief to save tokens)

### `Lib/test/test_asyncio/test_tasks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.52)
- **Top Global Matches:** file_cluster_12: 8.52, file_cluster_15: 8.947, file_cluster_11: 9.091
- **Magnitude:** 5202.88 | **LOC:** 3753 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.086; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (47.8%), Connectivity (formerly Api Exposure) (14.7%)
- **Documentation Coverage:** 97.8208% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_as_completed_resume_iterator` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* # Test that as_completed returns an iterator that can be resumed # the next time iteration is perfor...
  * `format_coroutine` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `test_as_completed` **(Compute Cores)** (Impact: 12.2)
  * `test_uncancel_structured_blocks` **(I/O & Config Routines)** (Impact: 10.9)
    * *Intent:* # This test recreates the following high-level structure using uncancel():: # # async def make_reque...
  * `make_request_with_timeout` **(Many-Argument Workhorses)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 425 instances
* *Amplified Cascading Flux:* 113 instances
* *Async & Concurrency (weighted view):* 2807
* *State Mutation (weighted view):* 970
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 866`, Calls & Signatures With Arguments `args: 425`, Function Declarations `func_start: 417`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 744`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 60`, Unreferenced Definitions `unreferenced_by_name: 171`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 444`, Async & Concurrency `concurrency: 682`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 12`, Test Assertions `test: 713`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 121`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.086
  * `Betweenness (structural):` 0.000758 | `Closeness (structural):` 0.084707
  * `Imports (Out-Degree: 27):` _asyncio, _functools, _json, _pickle, asyncio, collections, contextlib, contextvars...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Modules/clinic/posixmodule.c.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.147)
- **Top Global Matches:** file_cluster_16: 7.147, file_cluster_4: 8.093, file_cluster_17: 9.734
- **Magnitude:** 5139.86 | **LOC:** 13615 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.069; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Complexity Load (formerly Cognitive Load) (40.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `os_posix_spawn` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `os_posix_spawnp` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `os_sendfile` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `os_timerfd_settime` **(Stateful Encapsulated Methods)** (Impact: 47.0)
  * `os_startfile` **(Many-Argument Workhorses)** (Impact: 45.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 624 instances
* *State Mutation (weighted view):* 1976
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 776`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 932`, Function Declarations `func_start: 229`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 728`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 358`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.069
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049482
  * `Imports (Out-Degree: 17):` pycore_abstract.h, pycore_gc.h, pycore_long.h, pycore_modsupport.h, pycore_runtime.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Lib/test/datetimetester.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.172)
- **Top Global Matches:** file_cluster_15: 8.172, file_cluster_12: 9.17, file_cluster_10: 9.339
- **Magnitude:** 4801.12 | **LOC:** 7510 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.2%), Complexity Load (formerly Cognitive Load) (41.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.0%), Connectivity (formerly Api Exposure) (13.7%)
- **Documentation Coverage:** 98.0349% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aware_compare` **(Compute Cores)** (Impact: 24.9)
  * `dst` **(Defensive Guards)** (Impact: 24.0)
  * `test_aware_subtract` **(Compute Cores)** (Impact: 21.9)
  * `stats` **(Compute Cores)** (Impact: 21.4)
  * `checkinside` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* # Check a time that's inside DST.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 505 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 2467
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 405`, Structural Keywords (return/def/void/export) `structural_boundaries: 1003`, Calls & Signatures With Arguments `args: 554`, Function Declarations `func_start: 456`, Class / Struct Declarations `class_start: 106`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 1457`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 50`, Unreferenced Definitions `unreferenced_by_name: 186`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 504`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 11`, Test Assertions `test: 1966`, Resource Cleanup (close/free/dispose) `cleanup: 172`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000262
  * `Imports (Out-Degree: 33):` _datetime, _interpreters, _pydatetime, _strptime, _testcapi, array, bisect, contextlib...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Lib/test/test_patma.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.729)
- **Top Global Matches:** file_cluster_15: 6.729, file_cluster_12: 8.166, file_cluster_11: 8.509
- **Magnitude:** 4447.64 | **LOC:** 3560 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.07; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.6%), Complexity Load (formerly Cognitive Load) (37.0%), Connectivity (formerly Api Exposure) (14.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_patma_protocol_with_match_args` **(Compute Cores)** (Impact: 19.9)
    * *Intent:* # Runtime-checkable protocol with `__match_args__` from typing import Protocol, runtime_checkable # ...
  * `test_patma_174` **(Compute Cores)** (Impact: 12.5)
  * `f` **(Compute Cores)** (Impact: 12.5)
  * `test_patma_252` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* # Side effects must be possible in guards: effects = [] def lt(x, y): effects.append((x, y)) return ...
  * `test_jump_threading` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* # See gh-123048 def f(): x = 0 v = 1 match v: case 1: if x < 0: x = 1 case 2:
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 645 instances
* *State Mutation (weighted view):* 1961
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 765`, Structural Keywords (return/def/void/export) `structural_boundaries: 706`, Calls & Signatures With Arguments `args: 399`, Function Declarations `func_start: 399`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 671`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 330`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 397`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 1153`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.060927
  * `Imports (Out-Degree: 13):` array, collections, dataclasses, dis, enum, inspect, pyperf, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Lib/test/test_enum.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.154)
- **Top Global Matches:** file_cluster_15: 9.154, file_cluster_12: 9.228, file_cluster_16: 9.698
- **Magnitude:** 4416.26 | **LOC:** 5574 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.3%), Complexity Load (formerly Cognitive Load) (44.8%), Connectivity (formerly Api Exposure) (14.5%), Concurrency Surface (formerly Concurrency) (14.4%)
- **Documentation Coverage:** 98.5844% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(C Struct Operations)** (Impact: 35.1)
  * `test_basics` **(Defensive Guards)** (Impact: 18.8)
  * `test_inspect_classify_class_attrs` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* # indirectly test __objclass__ from inspect import Attribute values = [ Attribute(name='__class__', ...
  * `member_dir` **(Defensive Guards)** (Impact: 16.4)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 301 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 2062
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 1354`, Calls & Signatures With Arguments `args: 476`, Function Declarations `func_start: 467`, Class / Struct Declarations `class_start: 434`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1460`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 113`, Unreferenced Definitions `unreferenced_by_name: 209`
* *Architecture:* Public / Exported Surface `api: 743`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 12`, Test Assertions `test: 1499`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 84`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.001463 | `Closeness (structural):` 0.055987
  * `Imports (Out-Degree: 30):` builtins, collections, copy, dataclasses, datetime, doctest, enum, functools...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Modules/_ssl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.77)
- **Top Global Matches:** file_cluster_4: 5.77, file_cluster_6: 8.458, file_cluster_16: 12.078
- **Magnitude:** 4238.8 | **LOC:** 7422 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (73.5%), Guard Balance (formerly Safety Score) (66.4%), Debt Markers (formerly Tech Debt) (57.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_and_set_sslerror` **(Many-Argument Workhorses)** (Impact: 129.3)
  * `_get_peer_alt_names` **(Many-Argument Workhorses)** (Impact: 110.0)
  * `newPySSLSocket` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `_ssl__SSLSocket_read_impl` **(Many-Argument Workhorses)** (Impact: 84.7)
  * `_ssl__SSLContext_load_verify_locations_impl` **(Many-Argument Workhorses)** (Impact: 79.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 581 instances
* *State Mutation (weighted view):* 1803
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 859`, Structural Keywords (return/def/void/export) `structural_boundaries: 538`, Calls & Signatures With Arguments `args: 435`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 641`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 94`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Immutability (const/readonly/final) `immutability_locks: 85`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 48):` Python.h, _ssl.h, cert.c, debughelpers.c, misc.c, _ssl_data_111.h, _ssl_data_300.h, _ssl_data_340.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Lib/test/test_buffer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.303)
- **Top Global Matches:** file_cluster_12: 8.303, file_cluster_4: 8.879, file_cluster_15: 9.059
- **Magnitude:** 4211.46 | **LOC:** 4873 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (39.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.5%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 77.6204% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify` **(Many-Argument Workhorses)** (Impact: 194.0)
  * `rand_structure` **(Many-Argument Workhorses)** (Impact: 69.2)
    * *Intent:* """Return random structure: (memlen, itemsize, ndim, shape, strides, offset) If 'valid' is true, the...
  * `test_py_buffer_to_contiguous` **(I/O & Config Routines)** (Impact: 64.3)
    * *Intent:* # The requests are used in _testbuffer.c:py_buffer_to_contiguous # to generate buffers without full ...
  * `verify_getbuf` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `test_ndarray_getbuf` **(Compute Cores)** (Impact: 47.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 591 instances
* *State Mutation (weighted view):* 2505
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 459`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 1323`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 101`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 167`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 41`, Test Assertions `test: 1031`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 91`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` _testbuffer, _testcapi, array, contextlib, ctypes, decimal, fractions, inspect...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Lib/test/test_descr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.039)
- **Top Global Matches:** file_cluster_12: 8.039, file_cluster_15: 10.039, file_cluster_16: 10.755
- **Magnitude:** 4119.38 | **LOC:** 6277 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **24**; blast radius 0.104; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Complexity Load (formerly Cognitive Load) (44.7%), Connectivity (formerly Api Exposure) (13.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.3%)
- **Documentation Coverage:** 97.539% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_reduce` **(Compute Cores)** (Impact: 40.0)
  * `test_rich_comparisons` **(Defensive Guards)** (Impact: 36.3)
    * *Intent:* # Testing rich comparisons... class Z(complex): pass z = Z(1) self.assertEqual(z, 1+0j) self.assertE...
  * `test_classic_comparisons` **(Defensive Guards)** (Impact: 35.7)
    * *Intent:* # Testing classic comparisons... class classic: pass for base in (classic, int, object): class C(bas...
  * `_check_reduce` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `test_metaclass` **(C Struct Operations)** (Impact: 32.6)
    * *Intent:* # Testing metaclasses... class C(metaclass=type): def __init__(self): self.__state = 0 def getstate(...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 278 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 17
* *State Mutation (weighted view):* 1574
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 320`, Structural Keywords (return/def/void/export) `structural_boundaries: 2107`, Calls & Signatures With Arguments `args: 560`, Function Declarations `func_start: 543`, Class / Struct Declarations `class_start: 545`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, Process Exit, Eval & Shell Execution `high_risk_execution: 25`, State Mutation `state_mutation: 1018`, Commented-Out Code `dead_code: 8`, FIXME / HACK Markers `fragile_debt: 23`, Duplicated Logic `duplicate_logic: 59`, Unreferenced Definitions `unreferenced_by_name: 165`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 515`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 205`, Documentation Blocks `doc: 17`, Test Assertions `test: 1393`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 209`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.104
  * `Betweenness (structural):` 0.004867 | `Closeness (structural):` 0.069279
  * `Imports (Out-Degree: 28):` _io, _testcapi, abc, binascii, builtins, collections, contextlib, copy...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Lib/test/pickletester.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_15: 7.257, file_cluster_12: 7.98, file_cluster_16: 8.686
- **Magnitude:** 4086.06 | **LOC:** 5495 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **32**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.3%), Guard Balance (formerly Safety Score) (61.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.3%), Complexity Load (formerly Cognitive Load) (43.4%)
- **Documentation Coverage:** 98.2005% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_frame_opcodes` **(Compute Cores)** (Impact: 30.0)
    * *Intent:* """ Check the arguments of FRAME opcodes in a protocol 4+ pickle. Note that binary objects that are ...
  * `test_builtin_exceptions` **(Defensive Guards)** (Impact: 23.4)
  * `test_complex_newobj` **(Compute Cores)** (Impact: 21.2)
  * `test_framed_write_sizes_with_delayed_writer` **(Compute Cores)** (Impact: 20.3)
  * `_test_recursive_collection_and_inst` **(Stateful Encapsulated Methods)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 527 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 1948
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 503`, Structural Keywords (return/def/void/export) `structural_boundaries: 976`, Calls & Signatures With Arguments `args: 422`, Function Declarations `func_start: 390`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 894`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 395`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 10`, Test Assertions `test: 978`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 261`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.003078 | `Closeness (structural):` 0.073774
  * `Imports (Out-Degree: 29):` __main__, _testbuffer, builtins, collections, copyreg, dbm, functools, http.cookies...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Modules/_datetimemodule.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.81)
- **Top Global Matches:** file_cluster_4: 7.81, file_cluster_16: 8.771, file_cluster_12: 8.96
- **Magnitude:** 4070.6 | **LOC:** 7910 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.085; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (58.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap_strftime` **(Many-Argument Workhorses)** (Impact: 123.2)
    * *Intent:* /* I sure don't want to reproduce the strftime code from the time module, * so this imports the modu...
  * `datetime_richcompare` **(Many-Argument Workhorses)** (Impact: 62.0)
  * `parse_hh_mm_ss_ff` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `parse_isoformat_time` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `datetime_datetime_fromisoformat_impl` **(Many-Argument Workhorses)** (Impact: 49.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 478 instances
* *State Mutation (weighted view):* 1469
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 741`, Structural Keywords (return/def/void/export) `structural_boundaries: 610`, Calls & Signatures With Arguments `args: 461`, Function Declarations `func_start: 249`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 104`, State Mutation `state_mutation: 513`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Immutability (const/readonly/final) `immutability_locks: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.085
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.060627
  * `Imports (Out-Degree: 41):` Python.h, _datetimemodule.c.h, datetime.h, pycore_initconfig.h, pycore_long.h, pycore_object.h, pycore_pyatomic_ft_wrappers.h, pycore_time.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Lib/test/test_socket.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.953)
- **Top Global Matches:** file_cluster_12: 8.953, file_cluster_15: 9.321, file_cluster_16: 9.569
- **Magnitude:** 3901.34 | **LOC:** 7528 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 0.07; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.2%), Concurrency Surface (formerly Concurrency) (37.6%), Complexity Load (formerly Cognitive Load) (27.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 97.3258% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testGetServBy` **(Defensive Guards)** (Impact: 19.3)
  * `testBluetoothConstants` **(I/O & Config Routines)** (Impact: 19.2)
  * `requireSocket` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* """Skip decorated test if a socket cannot be created with given arguments. When an argument is given...
  * `testGetaddrinfo` **(Defensive Guards)** (Impact: 16.8)
  * `checkFlags` **(Many-Argument Workhorses)** (Impact: 13.2)
    * *Intent:* # Method to check the value of msg_flags returned by recvmsg[_into](). # # Checks that all bits in m...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 208 instances
* *Async & Concurrency (weighted view):* 103
* *State Mutation (weighted view):* 1297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 1581`, Calls & Signatures With Arguments `args: 725`, Function Declarations `func_start: 708`, Class / Struct Declarations `class_start: 141`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 881`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 39`, Unreferenced Definitions `unreferenced_by_name: 415`
* *Architecture:* File & Network I/O `io: 433`, Public / Exported Surface `api: 659`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 261`, Documentation Blocks `doc: 51`, Test Assertions `test: 1088`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 378`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.000675
  * `Imports (Out-Degree: 42):` _socket, _testcapi, _thread, array, contextlib, decimal, enum, errno...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Lib/test/test_types.py` (PYTHON) | Magnitude: 1491.18 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2064), Test Assertions (test: 733), Structural Keywords (return/def/void/export) (structural_boundaries: 656), State Mutation (state_mutation: 354)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `Platforms/emscripten/web_example/index.html` (HTML) | Magnitude: 421.9 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 613), State Mutation (state_mutation: 84), Branches & Conditionals (branch: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 71)
- `Lib/test/test_zipfile/_path/test_complexity.py` (PYTHON) | Magnitude: 53.08 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25)
- `Lib/test/test_json/test_speedups.py` (PYTHON) | Magnitude: 51.14 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Test Assertions (test: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Public / Exported Surface (api: 18)
- `Lib/idlelib/idle_test/test_rpc.py` (PYTHON) | Magnitude: 13.58 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 11), Calls & Signatures With Arguments (args: 6)
- `Lib/test/test_unittest/testmock/testsentinel.py` (PYTHON) | Magnitude: 22.66 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Lib/test/test_concurrent_futures/test_wait.py` (PYTHON) | Magnitude: 95.96 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44), State Mutation (state_mutation: 33)
- `Lib/encodings/charmap.py` (PYTHON) | Magnitude: 35.66 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `Lib/test/support/_hypothesis_stubs/strategies.py` (PYTHON) | Magnitude: 35.74 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Public / Exported Surface (api: 10), Calls & Signatures With Arguments (args: 9)
- `Lib/test/test_threadsignals.py` (PYTHON) | Magnitude: 101.42 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 35), State Mutation (state_mutation: 30), Test Assertions (test: 30)
- `Tools/c-analyzer/c_common/logging.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `Lib/test/test_asyncio/test_subprocess.py` (PYTHON) | Magnitude: 1694.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 723), Structural Keywords (return/def/void/export) (structural_boundaries: 245), Variable Declarations (core_var_decl: 229), snake_case Names (design_snake_case: 223)
- `Lib/xml/etree/ElementTree.py` (PYTHON) | Magnitude: 2037.76 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1159), State Mutation (state_mutation: 329), Structural Keywords (return/def/void/export) (structural_boundaries: 296), Branches & Conditionals (branch: 295)
- `Lib/turtledemo/fractalcurves.py` (PYTHON) | Magnitude: 39.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `Lib/socket.py` (PYTHON) | Magnitude: 725.96 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 593), Structural Keywords (return/def/void/export) (structural_boundaries: 157), State Mutation (state_mutation: 118), Branches & Conditionals (branch: 110)
- `Lib/test/test_context.py` (PYTHON) | Magnitude: 784.52 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 912), Test Assertions (test: 330), State Mutation (state_mutation: 324), Variable Declarations (core_var_decl: 310)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Lib/test/test_capi/test_number.py` (PYTHON) | Magnitude: 133.44 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 246), Test Assertions (test: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 37)
- `Lib/test/test_type_cache.py` (PYTHON) | Magnitude: 171.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 34)
- `Lib/test/test_concurrent_futures/test_process_pool.py` (PYTHON) | Magnitude: 208.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 242), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Test Assertions (test: 69), Variable Declarations (core_var_decl: 59)
- `Lib/test/test_dataclasses/__init__.py` (PYTHON) | Magnitude: 2116.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3939), Structural Keywords (return/def/void/export) (structural_boundaries: 1301), Test Assertions (test: 1151), Variable Declarations (core_var_decl: 551)
- `Lib/test/test_capi/test_run.py` (PYTHON) | Magnitude: 30.88 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Test Assertions (test: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Explicit Casts & Conversions (explicit_casts: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Modules/_testcapi/run.c` (C) | Magnitude: 60.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Pointers & Addressing (pointers: 32), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `Lib/test/test_capi/test_function.py` (PYTHON) | Magnitude: 174.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 240), Test Assertions (test: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Public / Exported Surface (api: 43)
- `Lib/test/test_sys.py` (PYTHON) | Magnitude: 1237.82 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1550), Test Assertions (test: 536), Structural Keywords (return/def/void/export) (structural_boundaries: 383), State Mutation (state_mutation: 322)
- `Modules/_decimal/libmpdec/examples/powmod.c` (C) | Magnitude: 21.52 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Pointers & Addressing (pointers: 14), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 7)
- `Lib/idlelib/idle_test/test_undo.py` (PYTHON) | Magnitude: 68.86 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Test Assertions (test: 30), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `PC/clinic/_wmimodule.cpp.h` (C) | Magnitude: 18.42 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Pointers & Addressing (pointers: 15), Preprocessor Directives & Macros (macros: 11), Calls & Signatures With Arguments (args: 6)
- `Modules/_testcapi/float.c` (C) | Magnitude: 68.72 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 15), Calls & Signatures With Arguments (args: 12)
- `Lib/poplib.py` (PYTHON) | Magnitude: 286.56 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Structural Keywords (return/def/void/export) (structural_boundaries: 72), State Mutation (state_mutation: 65), Variable Declarations (core_var_decl: 55)
- `Lib/profiling/sampling/_sync_coordinator.py` (PYTHON) | Magnitude: 109.94 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 44), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 24)
- `Objects/interpolationobject.c` (C) | Magnitude: 102.64 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Pointers & Addressing (pointers: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `Modules/tkappinit.c` (C) | Magnitude: 22.84 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 11), Public / Exported Surface (api: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `Modules/_io/_iomodule.h` (C) | Magnitude: 41.82 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 49), Preprocessor Directives & Macros (macros: 36), Public / Exported Surface (api: 34), Space Indentation (indent_spaces: 32)
- `Platforms/emscripten/web_example_pyrepl_jspi/index.html` (HTML) | Magnitude: 16.62 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Class / Struct Declarations (class_start: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `Include/pylifecycle.h` (C) | Magnitude: 18.92 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Preprocessor Directives & Macros (macros: 14), Immutability (const/readonly/final) (immutability_locks: 8)
- `Modules/clinic/timemodule.c.h` (C) | Magnitude: 15.44 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Preprocessor Directives & Macros (macros: 10), Pointers & Addressing (pointers: 10), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Modules/_decimal/libmpdec/examples/divmod.c` (C) | Magnitude: 22.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Pointers & Addressing (pointers: 14), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 8)
- `Lib/test/test_lazy_import/data/global_filter.py` (PYTHON) | Magnitude: 3.34 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 3), Defensive Checks (assert/try/guards) (safety: 2), Calls & Signatures With Arguments (args: 1)
- `Lib/test/test_lazy_import/data/global_filter_from.py` (PYTHON) | Magnitude: 3.36 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), Calls & Signatures With Arguments (args: 1)
- `Lib/test/test_import/data/double_const.py` (PYTHON) | Magnitude: 15.18 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 6), Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `Lib/test/test_http_cookies.py` (PYTHON) | Magnitude: 67.6 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 405), Variable Declarations (core_var_decl: 77), snake_case Names (design_snake_case: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Modules/_stat.c` (C) | Magnitude: 164.92 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 226), Preprocessor Directives & Macros (macros: 124), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `Lib/fnmatch.py` (PYTHON) | Magnitude: 262.46 | Delta: **0.164** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 47)
- `Lib/test/libregrtest/results.py` (PYTHON) | Magnitude: 432.1 | Delta: **0.211** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), State Mutation (state_mutation: 89), Variable Declarations (core_var_decl: 64), Branches & Conditionals (branch: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `Lib/idlelib/filelist.py` (PYTHON) | Magnitude: 129.52 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 22)
- `Lib/test/test_zoneinfo/data/update_test_data.py` (PYTHON) | Magnitude: 56.2 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 18), State Mutation (state_mutation: 16)
- `Tools/cases_generator/parsing.py` (PYTHON) | Magnitude: 0.87 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 559), Structural Keywords (return/def/void/export) (structural_boundaries: 176), State Mutation (state_mutation: 164), Branches & Conditionals (branch: 146)
- `Tools/peg_generator/pegen/tokenizer.py` (PYTHON) | Magnitude: 0.15 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 27), Branches & Conditionals (branch: 23)
- `Tools/cases_generator/parser.py` (PYTHON) | Magnitude: 0.06 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `Python/modsupport.c` (C) | Magnitude: 593.78 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 571), Branches & Conditionals (branch: 151), Pointers & Addressing (pointers: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 108)
- `Tools/peg_generator/pegen/grammar_parser.py` (PYTHON) | Magnitude: 0.87 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 642), State Mutation (state_mutation: 189), Structural Keywords (return/def/void/export) (structural_boundaries: 135), Short-Circuit Boolean Operators (short_circuit: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Include/internal/pycore_interp.h` (C) | Magnitude: 18.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 23), Pointers & Addressing (pointers: 22), Preprocessor Directives & Macros (macros: 20), Space Indentation (indent_spaces: 16)
- `Python/pyarena.c` (C) | Magnitude: 105.42 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Pointers & Addressing (pointers: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 24)
- `Mac/PythonLauncher/MyDocument.m` (OBJECTIVE-C) | Magnitude: 107.3 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Explicit Casts & Conversions (explicit_casts: 36), Function Declarations (func_start: 26), State Mutation (state_mutation: 24)
- `Include/cpython/ceval.h` (C) | Magnitude: 16.64 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 8), Pointers & Addressing (pointers: 5)
- `Makefile.pre.in` (MAKEFILE) | Magnitude: 641.0 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1886), Structural Keywords (return/def/void/export) (structural_boundaries: 336), Variable Declarations (core_var_decl: 328), UPPER_CASE Names (design_upper_case: 268)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `Modules/_zstd/clinic/decompressor.c.h` (C) | Magnitude: 74.4 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Pointers & Addressing (pointers: 41), Preprocessor Directives & Macros (macros: 32), Variable Declarations (core_var_decl: 19)
- `Modules/clinic/overlapped.c.h` (C) | Magnitude: 634.78 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 632), Pointers & Addressing (pointers: 214), Branches & Conditionals (branch: 110), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 100)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `Python/optimizer_bytecodes.c` -> Churn: **97.31%** | Cog Load: 72.1594% | Debt: 7.9832%
- `Python/optimizer.c` -> Churn: **78.91%** | Cog Load: 64.0502% | Debt: 8.4029%
- `Objects/dictobject.c` -> Churn: **78.09%** | Cog Load: 79.5564% | Debt: 32.9913%
- `Python/ceval.c` -> Churn: **76.7%** | Cog Load: 79.0548% | Debt: 8.7208%
- `Python/optimizer_analysis.c` -> Churn: **71.89%** | Cog Load: 53.9058% | Debt: 10.1514%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Lib/test/test_asyncio/test_tasks.py` -> **Kumar Aditya** (100.0% isolated ownership) | Magnitude: 5202.88
- `Lib/test/test_decimal.py` -> **Sergey B Kirpichev** (100.0% isolated ownership) | Magnitude: 3574.52
- `Python/dtoa.c` -> **Sergey B Kirpichev** (100.0% isolated ownership) | Magnitude: 3360.56
- `Python/flowgraph.c` -> **Mark Shannon** (100.0% isolated ownership) | Magnitude: 2980.58
- `Python/getargs.c` -> **Victor Stinner** (100.0% isolated ownership) | Magnitude: 2930.18

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Lib/multiprocessing/context.py` -> **Severity: 0.585** (Bridge: 0.0069 * Flux: 84.9973%)
- `Lib/_py_warnings.py` -> **Severity: 0.564** (Bridge: 0.0056 * Flux: 100.0%)
- `Lib/doctest.py` -> **Severity: 0.54** (Bridge: 0.0054 * Flux: 100.0%)
- `Lib/random.py` -> **Severity: 0.519** (Bridge: 0.0052 * Flux: 100.0%)
- `Lib/heapq.py` -> **Severity: 0.497** (Bridge: 0.005 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Lib/os.py` -> **Severity: 18.883** (Embedded: 0.2484 * Error Risk: 76.0138%)
- `Lib/functools.py` -> **Severity: 17.878** (Embedded: 0.2234 * Error Risk: 80.0149%)
- `Lib/re/__init__.py` -> **Severity: 17.875** (Embedded: 0.2342 * Error Risk: 76.3129%)
- `Lib/inspect.py` -> **Severity: 16.618** (Embedded: 0.2032 * Error Risk: 81.7678%)
- `Lib/re/_parser.py` -> **Severity: 16.538** (Embedded: 0.2016 * Error Risk: 82.0426%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Lib/warnings.py` -> **Severity: 3118.7** (Blast Radius: 31.187 * Doc Risk: 100.0%)
- `Lib/functools.py` -> **Severity: 2817.59** (Blast Radius: 36.545 * Doc Risk: 77.0992%)
- `Lib/types.py` -> **Severity: 2742.421** (Blast Radius: 34.7 * Doc Risk: 79.0323%)
- `Lib/_py_warnings.py` -> **Severity: 2235.717** (Blast Radius: 27.148 * Doc Risk: 82.3529%)
- `Lib/_collections_abc.py` -> **Severity: 1831.831** (Blast Radius: 25.318 * Doc Risk: 72.3529%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3070 literal sites + 84 sites through wrappers = 3154
- **`memory_alloc`:** 140 literal sites + 636 sites through wrappers = 776
- **`panics_and_aborts`:** 8028 literal sites + 218 sites through wrappers = 8246

- `PyMem_Malloc` (function, memory_alloc, primitive): 245 call sites in 92 files -- `Objects/obmalloc.c`
- `PyMem_New` (macro, memory_alloc, via PyMem_Malloc): 62 call sites in 23 files -- `Include/pymem.h`
- `PyMem_Realloc` (function, memory_alloc, primitive): 44 call sites in 35 files -- `Objects/obmalloc.c`
- `PyMem_Calloc` (function, memory_alloc, primitive): 41 call sites in 24 files -- `Objects/obmalloc.c`
- `PyObject_New` (macro, memory_alloc, via _PyObject_New): 37 call sites in 21 files -- `Include/objimpl.h`
- `PyMem_NEW` (macro, memory_alloc, via PyMem_New): 35 call sites in 16 files -- `Include/pymem.h`
- `PyMem_RawCalloc` (function, memory_alloc, primitive): 24 call sites in 12 files -- `Objects/obmalloc.c`
- `PyObject_Malloc` (function, memory_alloc, primitive): 21 call sites in 11 files -- `Objects/obmalloc.c`
- `PyMem_RawRealloc` (function, memory_alloc, primitive): 17 call sites in 10 files -- `Objects/obmalloc.c`
- `cycle` (function, panics_and_aborts, primitive): 16 call sites in 6 files -- `Lib/test/test_exceptions.py`
- `usage` (function, debug_prints, primitive): 14 call sites in 1 files -- `Tools/freeze/freeze.py`
- `usage` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `Tools/freeze/freeze.py`
*(+134 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 351518 call pairs -- scoped 49.5%, unique 10.0%, ambiguous 15.2%, external 25.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 238023 | 58.0% | 0.0% | 22.2% | 19.8% |
| c | 111747 | 31.8% | 31.3% | 0.7% | 36.3% |
| javascript | 565 | 18.6% | 0.0% | 2.8% | 78.6% |
| cpp | 331 | 22.1% | 8.8% | 0.0% | 69.2% |
| objective-c | 250 | 29.6% | 10.0% | 5.2% | 55.2% |
| m4 | 248 | 7.3% | 1.2% | 0.0% | 91.5% |
| shell | 152 | 8.6% | 0.0% | 0.0% | 91.4% |
| html | 135 | 1.5% | 0.0% | 0.0% | 98.5% |
| kotlin | 46 | 15.2% | 2.2% | 0.0% | 82.6% |
| typescript | 10 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2423 source files by call graph, 594 headers by include count, 801 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Lib/unittest/case.py` | 745 (+129 possible) | 9915 | 8847 |
| `Python/errors.c` | 446 | 5007 | 8966 |
| `Objects/object.c` | 433 | 4899 | 8092 |
| `Objects/longobject.c` | 319 | 1812 | 2696 |
| `Lib/threading.py` | 307 (+253 possible) | 642 | 1002 |

| Header | Files that include it |
|---|---|
| `Include/Python.h` | 322 |
| `Include/internal/pycore_modsupport.h` | 179 |
| `Include/internal/pycore_runtime.h` | 153 |
| `Include/internal/pycore_gc.h` | 114 |
| `Include/internal/pycore_object.h` | 102 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| freetype | 70 | 364 | 57 |
| _multibytecodec | 25 | 25 | 0 |
| _thread | 21 | 21 | 0 |
| _imp | 11 | 11 | 0 |
| _interpreters | 11 | 11 | 0 |
| zstd | 9 | 85 | 36 |
| _hashlib | 7 | 7 | 0 |
| pathlib_abc | 7 | 9 | 0 |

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
