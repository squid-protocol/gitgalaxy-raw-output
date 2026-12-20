# ARCHITECTURAL_BRIEF: pypy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pypy/pypy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4998 analyzed artifact(s), 1026950 LOC.
- **Load-bearing artifact:** `lib-python/2.7/os.py` -- 927 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pypy/module/imp/test/test_import.py` -- pulls in 71 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `rpython/jit/metainterp/test/test_ajit.py` at magnitude 6695.66 (structural weight, not risk).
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
| Total Artifacts | 6000 |
| Analyzed Artifacts (Scanned) | 4998 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1002 |
| Total LOC | 1026950 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 83.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5529 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1347 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.9334 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 224 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 4405 | 971081 | 88.1% |
| C | 285 | 46323 | 5.7% |
| PLAINTEXT | 174 | 0 | 3.5% |
| CPP | 39 | 4936 | 0.8% |
| SHELL | 24 | 108 | 0.5% |
| MARKDOWN | 20 | 0 | 0.4% |
| XML | 17 | 0 | 0.3% |
| MAKEFILE | 13 | 2198 | 0.3% |
| BATCH | 5 | 391 | 0.1% |
| YAML | 4 | 185 | 0.1% |
| HTML | 3 | 968 | 0.1% |
| JSON | 2 | 2 | 0.0% |
| HCL | 2 | 13 | 0.0% |
| M4 | 2 | 599 | 0.0% |
| ASSEMBLY | 2 | 97 | 0.0% |
| CSS | 1 | 49 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 37 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4959 |
| cp1252 | cp1252-fallback | 29 |
| latin-1 | latin-1-fallback | 8 |
| utf-8 | bom | 2 |

> 3 guessed file(s) read as double-byte text that decodes strictly as gbk: if that is the estate's code page, rescan with `--source-encoding gbk` (or the right one of those). E.g. `lib-python/2.7/test/cjkencodings/gb2312.txt`, `lib-python/2.7/test/cjkencodings/gbk.txt`, `lib-python/2.7/test/test_shlex.py`.

> 1 guessed file(s) read as double-byte text that decodes strictly as big5: if that is the estate's code page, rescan with `--source-encoding big5` (or the right one of those). E.g. `lib-python/2.7/test/cjkencodings/big5.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `lib-python/2.7/test/cjkencodings/euc_jp.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `lib-python/2.7/test/cjkencodings/euc_kr.txt`.

> 1 guessed file(s) read as double-byte text that decodes strictly as shift_jis / gbk: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `lib-python/2.7/test/cjkencodings/shift_jis.txt`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 24%, Large Core Modules (2) 20%, Data / Markup / Trivial 19%, Large Core Modules (3) 16%, Declarative / Non-Code 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4803 | 96.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 194 | 3.9% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1002*

**Composition by Extension & Reason:**
- `.rst`: 217x Excluded (Unsupported Extension: '.rst'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 183x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Lexical Monotony: High structural repetition detected in 2366 LOC), 2x Excluded (Lexical Monotony: High structural repetition detected in 2215 LOC)
- `.py`: 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 15x Excluded: Neighborhood Micro-Mass Limit Exceeded, 12x Excluded (Embedded Hex Payload: 1024 hex tokens in 699 LOC)
- `.dectest`: 143x Excluded (Unsupported Extension: '.decTest')
- `no_extension`: 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.benchmark_result')
- `.png`: 15x Excluded (Explicitly Denied Extension: '.png')
- `.gif`: 11x Excluded (Explicitly Denied Extension: '.gif')
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 23 LOC), 1x Excluded (Machine-Generated Source Code Signature: 16 LOC), 1x Excluded (Machine-Generated Source Code Signature: 29 LOC)
- `.dot`: 8x Excluded (Unsupported Extension: '.dot')
- `.0`: 7x Excluded (Unsupported Extension: '.0')
- `.h`: 1x Excluded (Machine-Generated Source Code Signature: 98 LOC), 1x Excluded (Embedded Array/Matrix Payload: 55661 commas in 4104 LOC), 1x Excluded (Embedded Array/Matrix Payload: 65036 commas in 2379 LOC)
- `.au`: 6x Excluded (Unsupported Extension: '.au')
- `.pem`: 6x Excluded (Unsupported Extension: '.pem')
- `.graffle`: 6x Excluded (Unsupported Extension: '.graffle')
- `.pdf`: 6x Excluded (Explicitly Denied Extension: '.pdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 32.6 | 31.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.1 | 53.2 | 56.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.5 | 10.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.6 | 9.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.4 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 49.4 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 17861 | 2103 | 8 | `extra_tests/cffi_tests/test_c.py` |
| cleanup | 12701 | 1745 | 6 | `lib-python/2.7/test/test_zipfile.py` |
| guards | 95633 | 3249 | 47 | `pypy/module/micronumpy/test/test_ndarray.py` |
| danger | 30146 | 2839 | 16 | `extra_tests/cffi_tests/test_c.py` |
| concurrency | 3228 | 501 | 1 | `lib-python/2.7/test/test_multiprocessing.py` |
| connectivity | 95097 | 4154 | 51 | `rpython/annotator/test/test_annrpython.py` |
| io | 10764 | 1085 | 4 | `lib-python/2.7/test/test_io.py` |
| crypto | 53 | 39 | 0 | `lib-python/2.7/test/test_httplib.py` |
| ipc | 854 | 126 | 0 | `lib-python/2.7/test/test_subprocess.py` |
| time | 1304 | 174 | 0 | `lib-python/2.7/test/test_datetime.py` |
| serialization | 681 | 121 | 0 | `lib-python/2.7/test/test_xml_etree.py` |
| regex | 2201 | 288 | 0 | `lib-python/2.7/test/test_re.py` |
| events | 1868 | 257 | 0 | `lib-python/2.7/compiler/pycodegen.py` |
| tests | 64181 | 1714 | 26 | `lib-python/2.7/test/test_datetime.py` |
| docs | 14877 | 2093 | 7 | `lib-python/2.7/lib-tk/Tkinter.py` |
| debt | 8777 | 1565 | 5 | `rpython/annotator/test/test_annrpython.py` |
| mutation | 527448 | 4063 | 279 | `lib-python/2.7/plat-mac/macerrors.py` |
| dead_code | 27248 | 2441 | 14 | `rpython/jit/metainterp/optimizeopt/test/test_optimizeopt.py` |
| credential | 23 | 20 | 0 | `extra_tests/test_string.py` |
| threat | 2978 | 128 | 0 | `rpython/rlib/unicodedata/unicodedb_3_2_0.py` |
| ml_ai | 765 | 50 | 0 | `pypy/module/micronumpy/test/test_ndarray.py` |
| ui | 48 | 18 | 0 | `lib-python/2.7/test/sgml_input.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib-python/2.7/test/test_io.py` (Hits: 339)
- `lib-python/2.7/test/test_ssl.py` (Hits: 244)
- `lib-python/2.7/test/test_zipfile.py` (Hits: 218)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **os.py** (`lib-python/2.7/os.py`) — 927 inbound connections
2. **__init__.py** (`py/__init__.py`) — 670 inbound connections
3. **lltype.py** (`rpython/rtyper/lltypesystem/lltype.py`) — 625 inbound connections
4. **__init__.py** (`lib-python/2.7/unittest/__init__.py`) — 582 inbound connections
5. **case.py** (`lib-python/2.7/unittest/case.py`) — 527 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_import.py** (`pypy/module/imp/test/test_import.py`) — 71 outbound dependencies
2. **test_sundry.py** (`lib-python/2.7/test/test_sundry.py`) — 65 outbound dependencies
3. **Python.h** (`pypy/module/cpyext/include/Python.h`) — 61 outbound dependencies
4. **api.py** (`pypy/module/cpyext/api.py`) — 52 outbound dependencies
5. **moduledef.py** (`pypy/module/cpyext/moduledef.py`) — 45 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Many-Argument Workhorses)** (@ `lib-python/2.7/test/regrtest.py`) -> Impact: **1092.3** | LOC: 746
- `convertsimple` **(Many-Argument Workhorses)** (@ `pypy/module/cpyext/src/getargs.c`) -> Impact: **655.7** | LOC: 783
  * *Intent:* */
- `__Py_dg_dtoa` **(Many-Argument Workhorses)** (@ `rpython/translator/c/src/dtoa.c`) -> Impact: **504.0** | LOC: 609
  * *Intent:* call to __Py_dg_freedtoa. */
- `__Py_dg_strtod` **(Many-Argument Workhorses)** (@ `rpython/translator/c/src/dtoa.c`) -> Impact: **361.5** | LOC: 753
- `make_formatting_class` **(Stateful Encapsulated Methods)** (@ `pypy/objspace/std/newformat.py`) -> Impact: **348.2** | LOC: 770
- `dispatch_bytecode` **(Many-Argument Workhorses)** (@ `pypy/interpreter/pyopcode.py`) -> Impact: **328.3** | LOC: 306
- `make_timsort_class` **(Many-Argument Workhorses)** (@ `rpython/rlib/listsort.py`) -> Impact: **300.7** | LOC: 625
- `llexternal` **(Many-Argument Workhorses)** (@ `rpython/rtyper/lltypesystem/rffi.py`) -> Impact: **269.4** | LOC: 275
- `_parse` **(Many-Argument Workhorses)** (@ `lib-python/2.7/sre_parse.py`) -> Impact: **265.5** | LOC: 310
  * *Intent:* # parse a simple pattern subpattern = SubPattern(state) # precompute constants into local variables subpatternappend = subpattern.append sourceget = s...
- `_parse` **(Many-Argument Workhorses)** (@ `rpython/rlib/rsre/rpy/sre_parse.py`) -> Impact: **265.5** | LOC: 310
  * *Intent:* # parse a simple pattern subpattern = SubPattern(state) # precompute constants into local variables subpatternappend = subpattern.append sourceget = s...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib-python/2.7/test` | 476 | 113505.06 | 23.27% | 0.0% |
| `lib-python/2.7` | 200 | 103315.62 | 48.9% | 19.88% |
| `rpython/rlib` | 84 | 41139.64 | 57.24% | 26.16% |
| `rpython/jit/metainterp/test` | 55 | 31741.56 | 27.31% | 0.0% |
| `pypy/objspace/std` | 40 | 28561.88 | 59.38% | 18.22% |
| `pypy/module/micronumpy` | 27 | 21087.1 | 72.54% | 26.56% |
| `rpython/jit/metainterp` | 28 | 19821.72 | 59.46% | 10.25% |
| `lib-python/2.7/idlelib` | 74 | 17127.94 | 44.61% | 21.08% |
| `pypy/interpreter` | 30 | 17033.92 | 54.21% | 23.51% |
| `rpython/jit/metainterp/optimizeopt` | 26 | 16866.32 | 67.41% | 16.08% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `rpython/rlib/rvmprof/src/shared/libbacktrace/Makefile.am` -> **100.0%** Exposure
- `extra_tests/ctypes_tests/test_commethods.py` -> **100.0%** Exposure
- `extra_tests/test_json.py` -> **100.0%** Exposure
- `extra_tests/test_pyrepl/test_basic.py` -> **100.0%** Exposure
- `lib-python/2.7/Queue.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `_pytest/_argcomplete.py` -> **100.0%** Exposure
- `_pytest/_code/_py2traceback.py` -> **100.0%** Exposure
- `_pytest/_code/code.py` -> **100.0%** Exposure
- `_pytest/_code/source.py` -> **100.0%** Exposure
- `_pytest/assertion/__init__.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `rpython/jit/metainterp/optimizeopt/test/test_optimizeopt.py` -> **416** Orphaned Functions | **6** Duplicates
- `lib-python/2.7/lib2to3/tests/test_fixers.py` -> **263** Orphaned Functions | **114** Duplicates
- `rpython/jit/metainterp/test/test_ajit.py` -> **225** Orphaned Functions | **95** Duplicates
- `pypy/module/micronumpy/test/test_ndarray.py` -> **290** Orphaned Functions | **2** Duplicates
- `extra_tests/cffi_tests/test_c.py` -> **231** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `lib_pypy/_cffi_ssl/_stdssl/certificate.py` -> **49.4048%** Exposure
- `lib-python/2.7/ssl.py` -> **47.9938%** Exposure
- `lib-python/2.7/test/test_smtplib.py` -> **26.5066%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `23` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `24210` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `rpython/jit/metainterp/test/test_ajit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.186)
- **Top Global Matches:** file_cluster_12: 7.186, file_cluster_7: 9.722, file_cluster_5: 10.119
- **Magnitude:** 6695.66 | **LOC:** 5055 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **22**; blast radius 0.324; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (30.5%), Connectivity (formerly Api Exposure) (13.7%), Dead Code Surface (formerly Dead Code) (5.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cmp_fastpaths` **(Defensive Guards)** (Impact: 32.7)
  * `test_nested_retrace` **(Defensive Guards)** (Impact: 27.3)
  * `test_inputarg_reset_bug` **(Compute Cores)** (Impact: 26.2)
    * *Intent:* ## j = 0 ## while j < 100: ## j += 1 ## c = 0 ## j = 0 ## while j < 2: ## j += 1 ## if c == 0:...
  * `test_retrace_ending_up_retracing_another_loop` **(Defensive Guards)** (Impact: 22.8)
  * `make_int` **(Defensive Guards)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 957 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 3422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 474`, Structural Keywords (return/def/void/export) `structural_boundaries: 1732`, Calls & Signatures With Arguments `args: 697`, Function Declarations `func_start: 680`, Class / Struct Declarations `class_start: 140`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 141`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1508`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 95`, Unreferenced Definitions `unreferenced_by_name: 225`
* *Architecture:* Public / Exported Surface `api: 376`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 369`, Test Assertions `test: 225`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.324
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.008268
  * `Imports (Out-Degree: 28):` gc, math, py, pytest, rpython.jit.codewriter.policy, rpython.jit.metainterp, rpython.jit.metainterp.pyjitpl, rpython.jit.metainterp.test.support...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib-python/2.7/decimal.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.893)
- **Top Global Matches:** file_cluster_4: 4.893, file_cluster_16: 10.079, file_cluster_15: 10.168
- **Magnitude:** 5222.86 | **LOC:** 6222 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 0.109; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (49.9%)
- **Documentation Coverage:** 14.5408% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__pow__` **(Many-Argument Workhorses)** (Impact: 120.3)
    * *Intent:* """Return self ** other [ % modulo]. With two arguments, compute self**other. With three arguments, ...
  * `_power_exact` **(Many-Argument Workhorses)** (Impact: 109.8)
    * *Intent:* """Attempt to compute self**other exactly. Given Decimals self and other and an integer p, attempt t...
  * `__new__` **(Stateful Encapsulated Methods)** (Impact: 81.2)
    * *Intent:* # Generally, the value of the Decimal instance is given by # (-1)**_sign * _int * 10**_exp # Special...
  * `__format__` **(Many-Argument Workhorses)** (Impact: 64.4)
    * *Intent:* # PEP 3101 support. the _localeconv keyword argument should be # considered private: it's provided f...
  * `quantize` **(Many-Argument Workhorses)** (Impact: 59.8)
    * *Intent:* """Quantize self so its exponent is the same as that of exp. Similar to self._rescale(exp._exp) but ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 787 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 2488
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 784`, Structural Keywords (return/def/void/export) `structural_boundaries: 842`, Calls & Signatures With Arguments `args: 233`, Function Declarations `func_start: 232`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 914`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 173`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 219`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.109
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.001614
  * `Imports (Out-Degree: 6):` collections, doctest, itertools, locale, math, numbers, re, sys...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `rpython/annotator/test/test_annrpython.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.21)
- **Top Global Matches:** file_cluster_12: 7.21, file_cluster_15: 7.785, file_cluster_11: 8.619
- **Magnitude:** 4932.5 | **LOC:** 4842 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **28**; blast radius 0.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (87.3%), Guard Balance (formerly Safety Score) (54.2%), Complexity Load (formerly Cognitive Load) (41.7%)
- **Documentation Coverage:** 99.3426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `f` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `test_nonneg_cleverness` **(Defensive Guards)** (Impact: 15.0)
  * `test_general_nonneg_cleverness` **(Defensive Guards)** (Impact: 15.0)
  * `f` **(Compute Cores)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 382 instances
* *State Mutation (weighted view):* 2052
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 2330`, Calls & Signatures With Arguments `args: 858`, Function Declarations `func_start: 854`, Class / Struct Declarations `class_start: 197`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 1288`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 114`
* *Architecture:* Public / Exported Surface `api: 542`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 773`, Documentation Blocks `doc: 5`, Test Assertions `test: 329`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 45`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.363
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.130153
  * `Imports (Out-Degree: 28):` __future__, collections, os, py.test, rpython.annotator, rpython.annotator.annrpython, rpython.annotator.classdesc, rpython.annotator.dictdef...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `rpython/rlib/rbigint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.301)
- **Top Global Matches:** file_cluster_4: 6.301, file_cluster_16: 8.735, file_cluster_15: 9.059
- **Magnitude:** 4878.48 | **LOC:** 3668 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **10**; blast radius 1.027; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.9%)
- **Documentation Coverage:** 77.3852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pow` **(Many-Argument Workhorses)** (Impact: 80.8)
  * `_format_recursive` **(Many-Argument Workhorses)** (Impact: 65.4)
  * `_int_bitwise` **(Many-Argument Workhorses)** (Impact: 62.1)
    * *Intent:* """ Bitwise and/or/xor operations """
  * `_bitwise` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* """ Bitwise and/or/xor operations """
  * `tobytes` **(Many-Argument Workhorses)** (Impact: 57.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 972 instances
* *State Mutation (weighted view):* 3025
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 594`, Structural Keywords (return/def/void/export) `structural_boundaries: 631`, Calls & Signatures With Arguments `args: 173`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1081`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 117`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 91`, Documentation Blocks `doc: 51`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.164094
  * `Imports (Out-Degree: 10):` math, rpython.annotator, rpython.rlib, rpython.rlib.debug, rpython.rlib.objectmodel, rpython.rlib.rarithmetic, rpython.rlib.rstring, rpython.rtyper...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `rpython/jit/backend/test/runner_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.654)
- **Top Global Matches:** file_cluster_4: 7.654, file_cluster_12: 7.899, file_cluster_15: 9.413
- **Magnitude:** 4758.56 | **LOC:** 5486 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **39**; blast radius 0.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.5%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (42.5%)
- **Documentation Coverage:** 99.5146% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_call_release_gil_variable_function_and_arguments` **(Compute Cores)** (Impact: 61.3)
  * `nan_and_infinity` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `test_nan_and_infinity` **(Compute Cores)** (Impact: 38.6)
  * `test_floats_and_guards` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `test_jump` **(Defensive Guards)** (Impact: 37.1)
    * *Intent:* # this test generates small loops where the JUMP passes many # arguments of various types, shuffling...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 632 instances
* *State Mutation (weighted view):* 3092
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 458`, Structural Keywords (return/def/void/export) `structural_boundaries: 964`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 206`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 1828`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 213`, Imports & Includes `import: 90`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 523`, Documentation Blocks `doc: 1`, Test Assertions `test: 145`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.161
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002593
  * `Imports (Out-Degree: 43):` __future__, ctypes, gc, math, operator, os, py, random...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `rpython/rlib/parsing/pypackrat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.975)
- **Top Global Matches:** file_cluster_6: 7.975, file_cluster_4: 12.527, file_cluster_8: 15.23
- **Magnitude:** 4605.58 | **LOC:** 3135 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 0.125; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Complexity Load (formerly Cognitive Load) (64.9%), Connectivity (formerly Api Exposure) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_enclosed` **(Stateful Encapsulated Methods)** (Impact: 41.6)
  * `_repetition` **(Stateful Encapsulated Methods)** (Impact: 41.0)
  * `_if_` **(Stateful Encapsulated Methods)** (Impact: 38.8)
  * `_productionargs` **(Stateful Encapsulated Methods)** (Impact: 36.1)
  * `_arguments` **(Stateful Encapsulated Methods)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 862 instances
* *State Mutation (weighted view):* 3568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 437`, Structural Keywords (return/def/void/export) `structural_boundaries: 569`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, State Mutation `state_mutation: 1844`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 300`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.125
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.083595
  * `Imports (Out-Degree: 2):` rpython.rlib.parsing.makepackrat, rpython.rlib.parsing.tree
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `rpython/jit/metainterp/pyjitpl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.969)
- **Top Global Matches:** file_cluster_12: 7.969, file_cluster_16: 8.402, file_cluster_15: 8.436
- **Magnitude:** 4515.64 | **LOC:** 3900 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **31**; blast radius 0.181; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%)
- **Documentation Coverage:** 96.4657% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_residual_call` **(Many-Argument Workhorses)** (Impact: 99.9)
  * `_get_opimpl_method` **(Many-Argument Workhorses)** (Impact: 83.1)
    * *Intent:* # ____________________________________________________________
  * `handler` **(Many-Argument Workhorses)** (Impact: 80.8)
    * *Intent:* #
  * `get_list_of_active_boxes` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `_build_allboxes` **(Many-Argument Workhorses)** (Impact: 38.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 617 instances
* *Api Near Db Sink:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 2245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 528`, Structural Keywords (return/def/void/export) `structural_boundaries: 742`, Calls & Signatures With Arguments `args: 268`, Function Declarations `func_start: 268`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 1011`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 215`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 173`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.181
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.110325
  * `Imports (Out-Degree: 41):` __future__, py, rpython.config.translationoption, rpython.jit.backend.llsupport.ffisupport, rpython.jit.codewriter, rpython.jit.codewriter.effectinfo, rpython.jit.codewriter.jitcode, rpython.jit.codewriter.liveness...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `rpython/translator/c/src/dtoa.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.826)
- **Top Global Matches:** file_cluster_6: 5.826, file_cluster_4: 9.732, file_cluster_8: 15.82
- **Magnitude:** 3501.04 | **LOC:** 3024 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Guard Balance (formerly Safety Score) (88.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__Py_dg_dtoa` **(Many-Argument Workhorses)** (Impact: 504.0)
    * *Intent:* call to __Py_dg_freedtoa. */
  * `__Py_dg_strtod` **(Many-Argument Workhorses)** (Impact: 361.5)
  * `bigcomp` **(Many-Argument Workhorses)** (Impact: 59.5)
    * *Intent:* Returns 0 on success, -1 on failure (e.g., due to a failed malloc call). */
  * `mult` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* /* multiply two Bigints. Returns a new Bigint, or NULL on failure. Ignores the signs of a and b. */...
  * `quorem` **(Many-Argument Workhorses)** (Impact: 32.4)
    * *Intent:* bits (28--31) are zero and bit 27 is set. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 701 instances
* *State Mutation (weighted view):* 2134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 479`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 732`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` assert.h, errno.h, float.h, limits.h, asm.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib-python/2.7/test/test_descr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.837)
- **Top Global Matches:** file_cluster_12: 7.837, file_cluster_7: 10.348, file_cluster_5: 10.43
- **Magnitude:** 3446.2 | **LOC:** 4984 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 0.269; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.8%), Complexity Load (formerly Cognitive Load) (46.9%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 99.6024% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_rich_comparisons` **(Defensive Guards)** (Impact: 36.5)
    * *Intent:* # Testing rich comparisons... class Z(complex): pass z = Z(1) self.assertEqual(z, 1+0j) self.assertE...
  * `test_basic_inheritance` **(Many-Argument Workhorses)** (Impact: 32.4)
    * *Intent:* # Testing inheritance from basic types... class hexint(int): def __repr__(self): return hex(self) de...
  * `test_metaclass` **(C Struct Operations)** (Impact: 24.4)
    * *Intent:* # Testing __metaclass__... class C: __metaclass__ = type def __init__(self): self.__state = 0 def ge...
  * `test_pickle_slots` **(Defensive Guards)** (Impact: 24.3)
    * *Intent:* # Testing pickling of classes with __slots__ ... import pickle, cPickle # Pickling of classes with _...
  * `test_set_class` **(Defensive Guards)** (Impact: 23.7)
    * *Intent:* # Testing __class__ assignment... class C(object): pass class D(object): pass class E(object): pass ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 291 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 17
* *State Mutation (weighted view):* 1383
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 1561`, Calls & Signatures With Arguments `args: 462`, Function Declarations `func_start: 444`, Class / Struct Declarations `class_start: 401`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 120`, Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 801`, FIXME / HACK Markers `fragile_debt: 28`, Duplicated Logic `duplicate_logic: 54`, Unreferenced Definitions `unreferenced_by_name: 131`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 382`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 250`, Documentation Blocks `doc: 4`, Test Assertions `test: 1064`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.269
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.133484
  * `Imports (Out-Degree: 21):` __builtin__, _testcapi, abc, binascii, cPickle, cStringIO, copy, copy_reg...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `extra_tests/cffi_tests/test_c.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.651)
- **Top Global Matches:** file_cluster_7: 9.651, file_cluster_12: 10.24, file_cluster_5: 11.103
- **Magnitude:** 3134.78 | **LOC:** 4527 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (82.7%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 99.631% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_bitfield_details` **(Defensive Guards)** (Impact: 33.6)
  * `_test_wchar_variant` **(Defensive Guards)** (Impact: 30.7)
  * `test_buffer` **(Defensive Guards)** (Impact: 21.4)
  * `find_and_load_library` **(Defensive Guards)** (Impact: 16.3)
  * `check` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* #
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 269 instances
* *State Mutation (weighted view):* 1992
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 1735`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 273`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 416`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1454`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 231`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 268`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1187`, Documentation Blocks `doc: 1`, Test Assertions `test: 539`, Resource Cleanup (close/free/dispose) `cleanup: 137`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __builtin__, _cffi_backend, _weakref, array, builtins, ctypes.util, gc, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib-python/2.7/lib-tk/Tkinter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.4)
- **Top Global Matches:** file_cluster_12: 6.4, file_cluster_7: 8.421, file_cluster_5: 9.169
- **Magnitude:** 3126.02 | **LOC:** 3868 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **83** in-repo importer(s); it depends on **9**; blast radius 2.008; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 10.1554% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search` **(Many-Argument Workhorses)** (Impact: 39.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `_options` **(Stateful Encapsulated Methods)** (Impact: 27.3)
    * *Intent:* """Internal function."""
  * `_grid_configure` **(Stateful Encapsulated Methods)** (Impact: 20.6)
    * *Intent:* """Internal function."""
  * `_stringify` **(Stateful Encapsulated Methods)** (Impact: 19.7)
    * *Intent:* """Internal function."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 262 instances
* *State Mutation (weighted view):* 941
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 959`, Calls & Signatures With Arguments `args: 516`, Function Declarations `func_start: 515`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 80`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 417`, FIXME / HACK Markers `fragile_debt: 11`, Duplicated Logic `duplicate_logic: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 482`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 504`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.008
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.138194
  * `Imports (Out-Degree: 9):` FixTk, Tkconstants, _tkinter, os, re, sys, traceback, types...
  * `Imported By (In-Degree: 83):` (Excluded from Brief to save tokens)

### `pypy/module/_cffi_backend/test/_backend_test_c.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.643)
- **Top Global Matches:** file_cluster_7: 9.643, file_cluster_12: 10.247, file_cluster_5: 11.114
- **Magnitude:** 3116.88 | **LOC:** 4505 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (41.2%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 99.4455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_bitfield_details` **(Defensive Guards)** (Impact: 33.6)
  * `_test_wchar_variant` **(Defensive Guards)** (Impact: 30.7)
  * `test_buffer` **(Defensive Guards)** (Impact: 21.4)
  * `find_and_load_library` **(Defensive Guards)** (Impact: 16.3)
  * `check` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* #
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 263 instances
* *State Mutation (weighted view):* 1975
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 1719`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 272`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 414`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1449`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 231`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 268`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1183`, Documentation Blocks `doc: 2`, Test Assertions `test: 534`, Resource Cleanup (close/free/dispose) `cleanup: 136`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __builtin__, _cffi_backend, _weakref, array, builtins, contextlib, ctypes.util, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rpython/rlib/runicode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.52)
- **Top Global Matches:** file_cluster_6: 5.52, file_cluster_4: 7.533, file_cluster_16: 15.631
- **Magnitude:** 3087.72 | **LOC:** 1901 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **8**; blast radius 0.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.5816% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `str_decode_unicode_escape` **(Many-Argument Workhorses)** (Impact: 109.0)
  * `str_decode_utf_7` **(Many-Argument Workhorses)** (Impact: 96.9)
  * `str_decode_utf_16_helper` **(Many-Argument Workhorses)** (Impact: 95.8)
  * `make_unicode_escape_function` **(Many-Argument Workhorses)** (Impact: 85.9)
  * `str_decode_utf_32_helper` **(Many-Argument Workhorses)** (Impact: 85.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 534 instances
* *State Mutation (weighted view):* 1658
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 353`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 590`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.218
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.121452
  * `Imports (Out-Degree: 9):` rpython.rlib, rpython.rlib.objectmodel, rpython.rlib.rarithmetic, rpython.rlib.rstring, rpython.rlib.unicodedata, rpython.rtyper.lltypesystem, rpython.tool.sourcetools, sys
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pypy/module/micronumpy/test/test_ndarray.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.497)
- **Top Global Matches:** file_cluster_15: 7.497, file_cluster_11: 8.924, file_cluster_12: 8.967
- **Magnitude:** 3082.44 | **LOC:** 4479 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (41.3%), Guard Balance (formerly Safety Score) (31.4%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fromstring` **(Defensive Guards)** (Impact: 19.3)
  * `test_subarrays` **(Defensive Guards)** (Impact: 16.5)
  * `test_memoryview` **(Defensive Guards)** (Impact: 12.3)
  * `test_array_view` **(Defensive Guards)** (Impact: 12.0)
  * `test_fromstring_types` **(Defensive Guards)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 251 instances
* *State Mutation (weighted view):* 1772
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 2548`, Calls & Signatures With Arguments `args: 323`, Function Declarations `func_start: 320`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1270`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 290`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 324`, Imports & Includes `import: 342`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1520`, Test Assertions `test: 294`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.080523
  * `Imports (Out-Degree: 16):` _weakref, array, cPickle, math, mmap, numpy, numpy.core.multiarray, operator...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib-python/2.7/pydoc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_4: 8.021, file_cluster_12: 9.309, file_cluster_7: 11.536
- **Magnitude:** 3075.78 | **LOC:** 2424 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **28**; blast radius 0.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Connectivity (formerly Api Exposure) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 48.4293% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `docmodule` **(Many-Argument Workhorses)** (Impact: 111.6)
    * *Intent:* """Produce HTML documentation for a module object."""
  * `docclass` **(Many-Argument Workhorses)** (Impact: 89.6)
  * `docmodule` **(Many-Argument Workhorses)** (Impact: 85.4)
    * *Intent:* """Produce text documentation for a given module object."""
  * `docclass` **(Many-Argument Workhorses)** (Impact: 72.1)
    * *Intent:* """Produce text documentation for a given class object."""
  * `docroutine` **(Many-Argument Workhorses)** (Impact: 71.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 417 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 1398
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 396`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 148`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 564`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* File & Network I/O `io: 63`, Public / Exported Surface `api: 147`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 76`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.110602
  * `Imports (Out-Degree: 28):` BaseHTTPServer, StringIO, Tkinter, __builtin__, collections, formatter, getopt, imp...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pypy/module/micronumpy/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.205)
- **Top Global Matches:** file_cluster_15: 8.205, file_cluster_12: 8.653, file_cluster_13: 8.793
- **Magnitude:** 3058.64 | **LOC:** 2770 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **26**; blast radius 0.107; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (88.0%)
- **Documentation Coverage:** 98.9101% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `record_coerce` **(Many-Argument Workhorses)** (Impact: 35.4)
  * `make_integer_min_dtype` **(Type Conversions)** (Impact: 33.2)
  * `_coerce` **(Stateful Encapsulated Methods)** (Impact: 26.7)
    * *Intent:* # TODO: Make sure the shape and the array match from pypy.module.micronumpy.descriptor import W_Dtyp...
  * `floordiv` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `pow` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* #complex mod does not exist in numpy #@simple_binary_op #def mod(self, v1, v2): # return math.fmod(v...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 1045
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 307`, Structural Keywords (return/def/void/export) `structural_boundaries: 1049`, Calls & Signatures With Arguments `args: 378`, Function Declarations `func_start: 376`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 475`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 54`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 381`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 182`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.107
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.080749
  * `Imports (Out-Degree: 33):` .constants, functools, math, pypy.interpreter.baseobjspace, pypy.interpreter.error, pypy.module.micronumpy, pypy.module.micronumpy.base, pypy.module.micronumpy.concrete...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib-python/2.7/lib2to3/tests/test_fixers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.587)
- **Top Global Matches:** file_cluster_15: 7.587, file_cluster_11: 9.239, file_cluster_12: 9.425
- **Magnitude:** 3007.46 | **LOC:** 4545 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.064; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (40.4%), Connectivity (formerly Api Exposure) (14.8%)
- **Documentation Coverage:** 99.5662% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_runs_after` **(Compute Cores)** (Impact: 12.8)
  * `test` **(Compute Cores)** (Impact: 9.2)
  * `test_import_from` **(Compute Cores)** (Impact: 8.3)
  * `test_files_checked` **(Type Conversions)** (Impact: 8.2)
  * `test_import_module_usage` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 1516
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 550`, Calls & Signatures With Arguments `args: 466`, Function Declarations `func_start: 462`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1348`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 114`, Unreferenced Definitions `unreferenced_by_name: 263`
* *Architecture:* Public / Exported Surface `api: 514`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 449`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0002
  * `Imports (Out-Degree: 14):` ..fixes.fix_imports, ..fixes.fix_imports2, ..fixes.fix_urllib, itertools, lib2to3, lib2to3.fixes, lib2to3.tests, operator...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib-python/2.7/lib-tk/turtle.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.638)
- **Top Global Matches:** file_cluster_12: 6.638, file_cluster_16: 7.783, file_cluster_15: 8.365
- **Magnitude:** 2954.4 | **LOC:** 4035 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.069; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (45.8%)
- **Documentation Coverage:** 21.4493% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pen` **(Stateful Encapsulated Methods)** (Impact: 59.7)
    * *Intent:* """Return or set the pen's attributes. Arguments: pen -- a dictionary with some or all of the below ...
  * `_undogoto` **(Stateful Encapsulated Methods)** (Impact: 39.6)
    * *Intent:* """Reverse a _goto. Used for undo() """
  * `_drawturtle` **(Stateful Encapsulated Methods)** (Impact: 32.3)
    * *Intent:* """Manages the correct rendering of the turtle with respect to its shape, resizemode, stretch and ti...
  * `dot` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* """Draw a dot with diameter size, using color. Optional arguments: size -- an integer >= 1 (if given...
  * `circle` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* """ Draw a circle with given radius. Arguments: radius -- a number extent (optional) -- a number ste...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 433 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 1485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 401`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 214`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 619`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 138`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 182`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.069
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0002
  * `Imports (Out-Degree: 7):` Tkinter, copy, math, os, os.path, re, time, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pypy/objspace/std/listobject.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_15: 6.467, file_cluster_16: 6.865, file_cluster_12: 7.473
- **Magnitude:** 2932.58 | **LOC:** 2530 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **24**; blast radius 0.247; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.3%), Debt Markers (formerly Tech Debt) (79.3%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 86.7857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setslice` **(Many-Argument Workhorses)** (Impact: 48.3)
  * `descr_sort` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* """ L.sort(cmp=None, key=None, reverse=False) -- stable sort *IN PLACE*; cmp(x, y) -> -1, 0, 1"""
  * `find_or_count` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `_safe_find_or_count` **(Stateful Encapsulated Methods)** (Impact: 32.9)
  * `get_strategy_from_list_object` **(Compute Cores)** (Impact: 25.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 346 instances
* *State Mutation (weighted view):* 1245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 765`, Calls & Signatures With Arguments `args: 316`, Function Declarations `func_start: 307`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 553`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* Public / Exported Surface `api: 272`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 101`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.13942
  * `Imports (Out-Degree: 25):` math, operator, pypy.interpreter.baseobjspace, pypy.interpreter.error, pypy.interpreter.gateway, pypy.interpreter.miscutils, pypy.interpreter.signature, pypy.interpreter.typedef...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `rpython/rtyper/test/test_rpbc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.55)
- **Top Global Matches:** file_cluster_15: 7.55, file_cluster_11: 8.546, file_cluster_16: 8.99
- **Magnitude:** 2884.96 | **LOC:** 2218 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **174** in-repo importer(s); it depends on **13**; blast radius 2.214; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.6%), Complexity Load (formerly Cognitive Load) (43.1%), Connectivity (formerly Api Exposure) (14.3%), Dead Code Surface (formerly Dead Code) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f` **(Compute Cores)** (Impact: 45.8)
  * `test_call_star_and_keywords_starargs` **(Compute Cores)** (Impact: 41.1)
  * `f` **(Compute Cores)** (Impact: 23.8)
  * `test_call_star_and_keywords` **(Compute Cores)** (Impact: 22.9)
  * `test_call_keywords` **(Compute Cores)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 301 instances
* *State Mutation (weighted view):* 1129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 1165`, Calls & Signatures With Arguments `args: 406`, Function Declarations `func_start: 404`, Class / Struct Declarations `class_start: 104`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 527`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 73`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* Public / Exported Surface `api: 292`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 187`, Test Assertions `test: 103`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.214
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.138069
  * `Imports (Out-Degree: 18):` py, rpython.annotator, rpython.config.translationoption, rpython.rlib.cache, rpython.rlib.nonconst, rpython.rlib.objectmodel, rpython.rtyper, rpython.rtyper.llannotation...
  * `Imported By (In-Degree: 174):` (Excluded from Brief to save tokens)

### `rpython/rlib/rvmprof/src/shared/libbacktrace/dwarf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.075)
- **Top Global Matches:** file_cluster_6: 6.075, file_cluster_4: 11.256, file_cluster_8: 14.439
- **Magnitude:** 2853.64 | **LOC:** 3039 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.073; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.4%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_function_entry` **(Many-Argument Workhorses)** (Impact: 228.6)
    * *Intent:* /* Read one entry plus all its children. Add function addresses to VEC. Returns 1 on success, 0 on e...
  * `find_address_ranges` **(Many-Argument Workhorses)** (Impact: 158.9)
    * *Intent:* read, 0 if there is some error. */
  * `read_line_program` **(Many-Argument Workhorses)** (Impact: 118.6)
    * *Intent:* /* Read the line program, adding line mappings to VEC. Return 1 on success, 0 on failure. */
  * `read_attribute` **(Many-Argument Workhorses)** (Impact: 112.4)
    * *Intent:* *IS_VALID to 1. We don't try to store the value of other attribute forms, because we don't care abou...
  * `dwarf_lookup_pc` **(Many-Argument Workhorses)** (Impact: 98.5)
    * *Intent:* 0 if not. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 416 instances
* *State Mutation (weighted view):* 1326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 397`, Structural Keywords (return/def/void/export) `structural_boundaries: 545`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 108`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 494`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 129`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.073
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0004
  * `Imports (Out-Degree: 7):` backtrace.h, config.h, dwarf2.h, errno.h, filenames.h, internal.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `rpython/jit/backend/x86/assembler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.842)
- **Top Global Matches:** file_cluster_16: 6.842, file_cluster_12: 7.103, file_cluster_15: 7.115
- **Magnitude:** 2831.0 | **LOC:** 2782 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **33**; blast radius 0.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%)
- **Documentation Coverage:** 96.2617% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_wb_slowpath` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `assemble_loop` **(Many-Argument Workhorses)** (Impact: 40.8)
  * `_build_malloc_slowpath` **(Many-Argument Workhorses)** (Impact: 37.7)
    * *Intent:* """ While arriving on slowpath, we have a gcpattern on stack 0. The arguments are passed in ecx and ...
  * `load_from_mem` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* # ----------
  * `generate_body` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 332 instances
* *State Mutation (weighted view):* 1344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 680`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 143`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 171`, Documentation Blocks `doc: 10`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.08
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000956
  * `Imports (Out-Degree: 37):` __future__, itertools, rpython.jit.backend.llsupport, rpython.jit.backend.llsupport.asmmemmgr, rpython.jit.backend.llsupport.assembler, rpython.jit.backend.llsupport.descr, rpython.jit.backend.llsupport.gcmap, rpython.jit.backend.llsupport.regalloc...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `rpython/memory/gc/incminimark.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.611)
- **Top Global Matches:** file_cluster_4: 6.611, file_cluster_16: 7.263, file_cluster_15: 7.336
- **Magnitude:** 2788.34 | **LOC:** 3407 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 0.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 84.375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `major_collection_step` **(Many-Argument Workhorses)** (Impact: 61.2)
    * *Intent:* # Note - minor collections seem fast enough so that one # is done before every major collection step
  * `external_malloc` **(Many-Argument Workhorses)** (Impact: 51.4)
    * *Intent:* # XXX kill alloc_young and make it always True """Allocate a large object using the ArenaCollection ...
  * `writebarrier_before_copy` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `_minor_collection` **(I/O & Config Routines)** (Impact: 44.4)
    * *Intent:* # ---------- # Nursery collection """Perform a minor collection: find the objects from the nursery t...
  * `_trace_drag_out` **(Many-Argument Workhorses)** (Impact: 38.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 432 instances
* *State Mutation (weighted view):* 1531
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 667`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 21`
* *Architecture:* Public / Exported Surface `api: 106`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002065
  * `Imports (Out-Degree: 18):` os, rpython.memory.gc, rpython.memory.gc.base, rpython.memory.gc.minimarkpage, rpython.memory.support, rpython.rlib, rpython.rlib.debug, rpython.rlib.objectmodel...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib-python/2.7/tarfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.096)
- **Top Global Matches:** file_cluster_12: 7.096, file_cluster_4: 7.862, file_cluster_15: 8.307
- **Magnitude:** 2710.24 | **LOC:** 2633 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **20**; blast radius 0.241; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Connectivity (formerly Api Exposure) (60.5%), Complexity Load (formerly Cognitive Load) (37.0%)
- **Documentation Coverage:** 38.7097% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 113.6)
  * `gettarinfo` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* """Create a TarInfo object from the result of os.stat or equivalent on an existing file. The file is...
  * `open` **(Many-Argument Workhorses)** (Impact: 48.8)
    * *Intent:* #-------------------------------------------------------------------------- # Below are the classmet...
  * `add` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* """Add the file `name' to the archive. `name' may be any type of file (directory, fifo, symbolic lin...
  * `_extract_member` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* """Extract the TarInfo object tarinfo to a physical file called targetpath. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 395 instances
* *State Mutation (weighted view):* 1364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 363`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 574`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 44`, Public / Exported Surface `api: 115`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 101`, Documentation Blocks `doc: 116`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.241
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.156629
  * `Imports (Out-Degree: 12):` StringIO, __builtin__, bz2, cStringIO, calendar, copy, errno, grp...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `rpython/jit/codewriter/jtransform.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.415)
- **Top Global Matches:** file_cluster_12: 7.415, file_cluster_4: 8.052, file_cluster_16: 8.103
- **Magnitude:** 2688.36 | **LOC:** 2291 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 0.099; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 96.1131% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rewrite_op_force_cast` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `_int_to_int_cast` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `_handle_stroruni_call` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `rewrite_call` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `optimize_block` **(Defensive Guards)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 390 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 1357
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 366`, Structural Keywords (return/def/void/export) `structural_boundaries: 506`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 577`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 17`
* *Architecture:* Public / Exported Surface `api: 121`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.086342
  * `Imports (Out-Degree: 22):` py, rpython.flowspace.model, rpython.jit.codewriter, rpython.jit.codewriter.effectinfo, rpython.jit.codewriter.flatten, rpython.jit.codewriter.policy, rpython.jit.metainterp, rpython.jit.metainterp.blackhole...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `lib-python/2.7/json/tests/test_unicode.py` (PYTHON) | Magnitude: 71.42 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Test Assertions (test: 39), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30)
- `pypy/module/test_lib_pypy/test_structseq.py` (PYTHON) | Magnitude: 75.3 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 40)
- `lib-python/2.7/test/test_dbm.py` (PYTHON) | Magnitude: 34.9 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Test Assertions (test: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 7)
- `lib-python/2.7/test/test_gdbm.py` (PYTHON) | Magnitude: 95.82 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), State Mutation (state_mutation: 37), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `pypy/module/_cffi_backend/test/test_unicode_literals.py` (PYTHON) | Magnitude: 33.06 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib-python/2.7/test/test_buffer.py` (PYTHON) | Magnitude: 50.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 13), State Mutation (state_mutation: 10)
- `lib-python/2.7/test/test_sundry.py` (PYTHON) | Magnitude: 15.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Imports & Includes (import: 65), Branches & Conditionals (branch: 4)
- `pypy/module/pypyjit/test_pypy_c/test_micronumpy.py` (PYTHON) | Magnitude: 323.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 101), State Mutation (state_mutation: 81), Variable Declarations (core_var_decl: 68)
- `extra_tests/test_syslog.py` (PYTHON) | Magnitude: 3.18 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Test Assertions (test: 3), Defensive Checks (assert/try/guards) (safety: 2), Calls & Signatures With Arguments (args: 1)
- `lib-python/2.7/test/test_md5.py` (PYTHON) | Magnitude: 44.16 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), State Mutation (state_mutation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib-python/2.7/formatter.py` (PYTHON) | Magnitude: 699.98 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 315), State Mutation (state_mutation: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Public / Exported Surface (api: 72)
- `rpython/jit/backend/llsupport/rewrite.py` (PYTHON) | Magnitude: 1293.66 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 884), State Mutation (state_mutation: 293), Variable Declarations (core_var_decl: 272), snake_case Names (design_snake_case: 262)
- `rpython/rlib/rvmprof/src/shared/vmprof.h` (C) | Magnitude: 7.3 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 9), Imports & Includes (import: 8)
- `pypy/objspace/std/test/test_tupleobject.py` (PYTHON) | Magnitude: 246.52 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 397), Structural Keywords (return/def/void/export) (structural_boundaries: 232), Defensive Checks (assert/try/guards) (safety: 182), State Mutation (state_mutation: 92)
- `rpython/rlib/parsing/test/test_deterministic.py` (PYTHON) | Magnitude: 100.22 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 78), State Mutation (state_mutation: 66), Defensive Checks (assert/try/guards) (safety: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `lib-python/2.7/test/test_curses.py` (PYTHON) | Magnitude: 221.76 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 353), Test Assertions (test: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 50), State Mutation (state_mutation: 43)
- `rpython/tool/pytest/test/test_expecttest.py` (PYTHON) | Magnitude: 6.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Imports & Includes (import: 3)
- `lib-python/2.7/distutils/tests/test_version.py` (PYTHON) | Magnitude: 29.88 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 13), State Mutation (state_mutation: 6)
- `lib-python/2.7/distutils/tests/test_util.py` (PYTHON) | Magnitude: 32.18 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Test Assertions (test: 15), State Mutation (state_mutation: 11)
- `lib_pypy/cffi/_pycparser/c_lexer.py` (PYTHON) | Magnitude: 308.84 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 318), State Mutation (state_mutation: 127), Variable Declarations (core_var_decl: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib-python/2.7/plat-irix5/IOCTL.py` (PYTHON) | Magnitude: 237.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 221), State Mutation (state_mutation: 220), UPPER_CASE Names (design_upper_case: 211), Bitwise Operations (bitwise_ops: 31)
- `lib-python/2.7/plat-irix6/IOCTL.py` (PYTHON) | Magnitude: 237.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 221), State Mutation (state_mutation: 220), UPPER_CASE Names (design_upper_case: 211), Bitwise Operations (bitwise_ops: 31)
- `lib-python/2.7/lib-tk/Tkdnd.py` (PYTHON) | Magnitude: 245.32 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), State Mutation (state_mutation: 74), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 43)
- `pypy/tool/pytest/test/test_appsupport.py` (PYTHON) | Magnitude: 53.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 20)
- `pypy/module/_cffi_backend/func.py` (PYTHON) | Magnitude: 312.94 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pypy/module/cpyext/bytesobject.py` (PYTHON) | Magnitude: 263.54 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 63), State Mutation (state_mutation: 59), Variable Declarations (core_var_decl: 56)
- `rpython/jit/metainterp/optimizeopt/info.py` (PYTHON) | Magnitude: 1087.78 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 670), Structural Keywords (return/def/void/export) (structural_boundaries: 334), State Mutation (state_mutation: 184), Variable Declarations (core_var_decl: 137)
- `pypy/module/cpyext/src/sysmodule.c` (C) | Magnitude: 71.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Pointers & Addressing (pointers: 22), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 10)
- `rpython/rlib/rstrategies/rstrategies.py` (PYTHON) | Magnitude: 552.28 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 354), Structural Keywords (return/def/void/export) (structural_boundaries: 181), Calls & Signatures With Arguments (args: 95), Function Declarations (func_start: 95)
- `lib_pypy/_ctypes/basics.py` (PYTHON) | Magnitude: 278.78 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 115), State Mutation (state_mutation: 58), Variable Declarations (core_var_decl: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `rpython/rlib/rvmprof/src/shared/libbacktrace/state.c` (C) | Magnitude: 19.7 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Pointers & Addressing (pointers: 7), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `rpython/rtyper/extfuncregistry.py` (PYTHON) | Magnitude: 26.92 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `pypy/module/__pypy__/test/test_bytebuffer.py` (PYTHON) | Magnitude: 22.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Defensive Checks (assert/try/guards) (safety: 14), State Mutation (state_mutation: 14)
- `lib-python/2.7/test/double_const.py` (PYTHON) | Magnitude: 15.18 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 6), Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `rpython/rtyper/error.py` (PYTHON) | Magnitude: 12.26 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), Class / Struct Declarations (class_start: 2)
- `pypy/module/_io/test/fixtures.py` (PYTHON) | Magnitude: 5.0 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `rpython/translator/tool/taskengine.py` (PYTHON) | Magnitude: 199.7 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), State Mutation (state_mutation: 31), Branches & Conditionals (branch: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `rpython/translator/backendopt/inline.py` (PYTHON) | Magnitude: 1079.08 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 580), State Mutation (state_mutation: 223), Branches & Conditionals (branch: 162), Variable Declarations (core_var_decl: 161)
- `rpython/rlib/parsing/test/test_pythonlexer.py` (PYTHON) | Magnitude: 338.12 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), State Mutation (state_mutation: 105), Variable Declarations (core_var_decl: 83), snake_case Names (design_snake_case: 58)
- `rpython/rlib/listsort.py` (PYTHON) | Magnitude: 1090.62 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), State Mutation (state_mutation: 166), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 101)
- `rpython/tool/logparser.py` (PYTHON) | Magnitude: 673.5 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), State Mutation (state_mutation: 148), Variable Declarations (core_var_decl: 141), snake_case Names (design_snake_case: 137)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib-python/2.7/lib2to3/btm_matcher.py` (PYTHON) | Magnitude: 182.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), State Mutation (state_mutation: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 29)
- `lib-python/2.7/plat-irix5/readcd.py` (PYTHON) | Magnitude: 387.9 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Branches & Conditionals (branch: 71), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 46)
- `lib-python/2.7/plat-irix6/readcd.py` (PYTHON) | Magnitude: 387.9 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Branches & Conditionals (branch: 71), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 46)
- `rpython/translator/backendopt/storesink.py` (PYTHON) | Magnitude: 237.56 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), State Mutation (state_mutation: 46), Branches & Conditionals (branch: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `lib_pypy/cffi/cparser.py` (PYTHON) | Magnitude: 1322.74 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 771), State Mutation (state_mutation: 257), Structural Keywords (return/def/void/export) (structural_boundaries: 229), Branches & Conditionals (branch: 216)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib-python/2.7/rlcompleter.py` (PYTHON) | Magnitude: 133.14 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 20)
- `lib-python/2.7/atexit.py` (PYTHON) | Magnitude: 41.7 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8)
- `lib-python/2.7/plat-mac/lib-scriptpackages/Finder/Finder_items.py` (PYTHON) | Magnitude: 222.8 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), State Mutation (state_mutation: 94), Variable Declarations (core_var_decl: 91), snake_case Names (design_snake_case: 91)
- `lib-python/2.7/idlelib/PathBrowser.py` (PYTHON) | Magnitude: 124.58 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 21)
- `pypy/module/_minimal_curses/fficurses.py` (PYTHON) | Magnitude: 41.02 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Variable Declarations (core_var_decl: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pypy/module/posix/app_startfile.py` (PYTHON) | Magnitude: 60.5 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `rpython/annotator/signature.py` (PYTHON) | Magnitude: 181.72 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Branches & Conditionals (branch: 47), Defensive Checks (assert/try/guards) (safety: 27)
- `rpython/tool/gcanalyze.py` (PYTHON) | Magnitude: 96.82 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 22)
- `pypy/config/pypyoption.py` (PYTHON) | Magnitude: 119.46 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 55), State Mutation (state_mutation: 32)
- `pypy/tool/clean_old_branches.py` (PYTHON) | Magnitude: 30.68 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pypy/objspace/std/mapdict.py` -> Churn: **100.0%** | Cog Load: 87.8258% | Debt: 46.3906%
- `rpython/rlib/rbigint.py` -> Churn: **60.86%** | Cog Load: 59.4975% | Debt: 10.238%
- `rpython/rlib/rsignal.py` -> Churn: **60.86%** | Cog Load: 72.9621% | Debt: 42.3061%
- `rpython/rtyper/lltypesystem/ll2ctypes.py` -> Churn: **60.86%** | Cog Load: 89.4153% | Debt: 49.0459%
- `rpython/translator/c/src/signals.c` -> Churn: **60.86%** | Cog Load: 56.5293% | Debt: 96.6932%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `rpython/jit/metainterp/pyjitpl.py` -> **CF Bolz-Tereick** (100.0% isolated ownership) | Magnitude: 4515.64
- `rpython/rlib/runicode.py` -> **mattip** (100.0% isolated ownership) | Magnitude: 3087.72
- `rpython/jit/codewriter/jtransform.py` -> **CF Bolz-Tereick** (100.0% isolated ownership) | Magnitude: 2688.36
- `rpython/rtyper/lltypesystem/ll2ctypes.py` -> **mattip** (100.0% isolated ownership) | Magnitude: 2218.5
- `pypy/module/cpyext/api.py` -> **mattip** (100.0% isolated ownership) | Magnitude: 1985.18

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib-python/2.7/os.py` -> **Severity: 25.08** (Embedded: 0.3496 * Error Risk: 71.7431%)
- `lib-python/2.7/warnings.py` -> **Severity: 23.63** (Embedded: 0.2919 * Error Risk: 80.9649%)
- `lib-python/2.7/re.py` -> **Severity: 21.61** (Embedded: 0.2671 * Error Risk: 80.9219%)
- `lib-python/2.7/types.py` -> **Severity: 21.199** (Embedded: 0.2996 * Error Risk: 70.764%)
- `lib-python/2.7/StringIO.py` -> **Severity: 20.566** (Embedded: 0.2298 * Error Risk: 89.4973%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib-python/2.7/types.py` -> **Severity: 2433.7** (Blast Radius: 24.337 * Doc Risk: 100.0%)
- `lib-python/2.7/os.py` -> **Severity: 2279.867** (Blast Radius: 46.683 * Doc Risk: 48.8372%)
- `lib-python/2.7/warnings.py` -> **Severity: 1238.135** (Blast Radius: 20.046 * Doc Risk: 61.7647%)
- `lib-python/2.7/re.py` -> **Severity: 1144.44** (Blast Radius: 19.074 * Doc Risk: 60.0%)
- `rpython/rtyper/lltypesystem/lltype.py` -> **Severity: 1142.824** (Blast Radius: 11.879 * Doc Risk: 96.2054%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1237 literal sites + 53 sites through wrappers = 1290
- **`memory_alloc`:** 190 literal sites + 84 sites through wrappers = 274
- **`panics_and_aborts`:** 12841 literal sites + 1717 sites through wrappers = 14558

- `chr` (function, panics_and_aborts, primitive): 1145 call sites in 259 files -- `pypy/module/__builtin__/operation.py`
- `PyErr_BadInternalCall` (function, panics_and_aborts, primitive): 35 call sites in 13 files -- `pypy/module/cpyext/pyerrors.py`
- `cppstring_to_cstring` (function, memory_alloc, primitive): 24 call sites in 1 files -- `pypy/module/_cppyy/src/dummy_backend.cxx`
- `raiseWindowsError` (function, panics_and_aborts, primitive): 24 call sites in 1 files -- `pypy/module/_winreg/interp_winreg.py`
- `z` (function, panics_and_aborts, primitive): 17 call sites in 5 files -- `rpython/jit/metainterp/test/test_exception.py`
- `PUBLIC_CPPYY_DATA` (macro, memory_alloc, primitive): 16 call sites in 1 files -- `pypy/module/_cppyy/src/dummy_backend.cxx`
- `_cmperror` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `lib_pypy/datetime.py`
- `lookup_db_flags` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `rpython/rlib/unicodedata/unicodedb_3_2_0.py`
- `_assert_unraisable` (function, panics_and_aborts, primitive): 14 call sites in 2 files -- `pypy/module/_cffi_backend/test/_backend_test_c.py`
- `PyErr_BadArgument` (function, panics_and_aborts, primitive): 13 call sites in 4 files -- `pypy/module/cpyext/pyerrors.py`
- `PyMem_RESIZE` (macro, memory_alloc, via PyMem_REALLOC): 11 call sites in 1 files -- `pypy/module/cpyext/include/pymem.h`
- `letter2tp` (function, panics_and_aborts, primitive): 11 call sites in 5 files -- `pypy/module/_rawffi/interp_rawffi.py`
*(+288 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 294127 call pairs -- scoped 50.1%, unique 0.2%, ambiguous 37.1%, external 12.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 288770 | 50.6% | 0.0% | 37.7% | 11.6% |
| c | 4941 | 19.0% | 11.3% | 2.2% | 67.5% |
| cpp | 292 | 44.9% | 0.7% | 11.6% | 42.8% |
| m4 | 96 | 16.7% | 0.0% | 0.0% | 83.3% |
| shell | 25 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 2 | 0.0% | 0.0% | 0.0% | 100.0% |
| embedded_python | 1 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3874 source files by call graph, 178 headers by include count, 946 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pypy/module/__builtin__/operation.py` | 898 (+766 possible) | 1976 | 4233 |
| `lib-python/2.7/unittest/case.py` | 422 (+97 possible) | 2498 | 2756 |
| `lib-python/2.7/threading.py` | 402 (+41 possible) | 691 | 865 |
| `rpython/rtyper/lltypesystem/lltype.py` | 362 (+106 possible) | 1473 | 2962 |
| `rpython/rlib/objectmodel.py` | 280 (+167 possible) | 650 | 1263 |

| Header | Files that include it |
|---|---|
| `pypy/module/cpyext/include/Python.h` | 46 |
| `rpython/rlib/rvmprof/src/shared/libbacktrace/backtrace.h` | 20 |
| `rpython/rlib/rvmprof/src/shared/msiinttypes/stdint.h` | 20 |
| `rpython/rlib/rvmprof/src/shared/libbacktrace/internal.h` | 17 |
| `rpython/translator/c/src/precommondefs.h` | 15 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| MacOS | 65 | 65 | 0 |
| hypothesis | 54 | 57 | 0 |
| _tkinter | 10 | 10 | 0 |
| _pypy_openssl | 7 | 7 | 0 |
| pexpect | 7 | 7 | 0 |
| docutils | 6 | 10 | 0 |
| setuptools | 6 | 8 | 0 |
| z3 | 6 | 6 | 0 |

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
