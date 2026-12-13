# ARCHITECTURAL_BRIEF: freebsd-src
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/freebsd/freebsd-src.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 85811 analyzed artifact(s), 18222859 LOC.
- **Load-bearing artifact:** `contrib/jemalloc/src/jemalloc.c` -- 7485 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `contrib/llvm-project/llvm/lib/Passes/PassBuilder.cpp` -- pulls in 305 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sys/netinet/tcp_stacks/rack.c` at magnitude 26040.76 (structural weight, not risk).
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
| Total Artifacts | 110116 |
| Analyzed Artifacts (Scanned) | 85811 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24305 |
| Total LOC | 18222859 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 77.9% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7075 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0648 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2849 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 41850 | 12495184 | 48.8% |
| PLAINTEXT | 10944 | 8014 | 12.8% |
| CPP | 10518 | 3262864 | 12.3% |
| SHELL | 6468 | 405274 | 7.5% |
| MAKEFILE | 5356 | 286959 | 6.2% |
| YAML | 4668 | 392042 | 5.4% |
| PERL | 1859 | 393050 | 2.2% |
| M4 | 997 | 172414 | 1.2% |
| ASSEMBLY | 933 | 367992 | 1.1% |
| JSON | 540 | 103240 | 0.6% |
| MARKDOWN | 508 | 0 | 0.6% |
| PYTHON | 295 | 49485 | 0.3% |
| YACC | 172 | 61915 | 0.2% |
| HTML | 122 | 39262 | 0.1% |
| TD | 122 | 87460 | 0.1% |
| BMS | 87 | 1814 | 0.1% |
| XML | 66 | 49 | 0.1% |
| LUA | 64 | 10654 | 0.1% |
| CSS | 33 | 6686 | 0.0% |
| CSHARP | 32 | 3473 | 0.0% |
| FORTRAN | 26 | 16629 | 0.0% |
| GLSL | 18 | 18 | 0.0% |
| PHP | 17 | 195 | 0.0% |
| R | 15 | 131 | 0.0% |
| JAVA | 15 | 3211 | 0.0% |
| RUBY | 15 | 1289 | 0.0% |
| BATCH | 14 | 934 | 0.0% |
| SQLITE | 11 | 1272 | 0.0% |
| CSV | 9 | 521 | 0.0% |
| DB2_SQL | 6 | 1327 | 0.0% |
| LIVECODE | 6 | 2921 | 0.0% |
| POWERSHELL | 4 | 379 | 0.0% |
| REXX | 4 | 168 | 0.0% |
| TCL | 4 | 430 | 0.0% |
| MATLAB | 3 | 241 | 0.0% |
| JULIA | 2 | 885 | 0.0% |
| DOCKERFILE | 2 | 45 | 0.0% |
| JAVASCRIPT | 2 | 215 | 0.0% |
| OBJECTIVE-C | 1 | 2313 | 0.0% |
| PROTO | 1 | 80 | 0.0% |
| COBOL | 1 | 41486 | 0.0% |
| EMBEDDED_PYTHON | 1 | 338 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 104 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 85568 |
| unknown | unknown | 136 |
| cp1252 | cp1252-fallback | 98 |
| latin-1 | latin-1-fallback | 6 |
| utf-8 | bom | 2 |
| utf-16-le | bom | 1 |

> 1 guessed file(s) read as double-byte text that decodes strictly as shift_jis / euc_jp / gbk / euc_kr: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `contrib/dialog/samples/msgbox4-eucjp`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 29%, Data / Markup / Trivial 27%, Large Core Modules (3) 11%, Large Core Modules 7%, Many-Argument Workhorses Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 74346 | 86.6% |
| Unknown | 136 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11309 | 13.2% |
| Static: Minified & Vendor Opaque Mass | 20 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24305*

**Composition by Extension & Reason:**
- `no_extension`: 2620x Unsupported Format (.undeterminable), 349x Excluded (ignored directory: build), 323x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.depend`: 1578x Excluded (Unsupported Extension: '.depend'), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: build)
- `.h`: 800x Excluded (ignored directory: Target), 178x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 94x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.cpp`: 1167x Excluded (ignored directory: Target), 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: Coverage)
- `.d`: 1072x Excluded (Unsupported Extension: '.d'), 32x Excluded: Neighborhood Micro-Mass Limit Exceeded, 8x Unsupported Format (.d)
- `.src`: 940x Excluded (Unsupported Extension: '.src')
- `.yaml`: 36x Zero-Density Threshold (LOC: 51, Signals: 0), 34x Zero-Density Threshold (LOC: 52, Signals: 0), 30x Zero-Density Threshold (LOC: 53, Signals: 0)
- `.3`: 607x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Machine-Generated Source Code Signature: 96 LOC), 1x Excluded (Saturation: Line 50 exceeds 500 chars)
- `.pem`: 578x Excluded (Unsupported Extension: '.pem')
- `.bc`: 532x Unsupported Format (.bc), 2x Excluded (Unsupported Extension: '.bc')
- `.td`: 517x Excluded (ignored directory: Target), 1x Excluded (Embedded Array/Matrix Payload: 2638 commas in 821 LOC), 1x Excluded (Embedded Array/Matrix Payload: 8044 commas in 2404 LOC)
- `.uu`: 506x Excluded (Unsupported Extension: '.uu'), 6x Unsupported Format (.uu), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.0`: 447x Unsupported Format (.0), 40x Excluded: Neighborhood Micro-Mass Limit Exceeded, 31x Excluded (Unsupported Extension: '.0')
- `.exp`: 513x Excluded (Unsupported Extension: '.exp'), 1x Unsupported Format (.exp)
- `.c`: 228x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Excluded (ignored directory: build), 4x Excluded: Neighborhood Micro-Mass Limit Exceeded

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 22.5 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 39.0 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.8 | 0.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 49.3 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 240501 | 20103 | 5 | `crypto/openssh/libcrux_mlkem768_sha3.h` |
| cleanup | 56860 | 11346 | 1 | `sys/contrib/openzfs/contrib/pyzfs/libzfs_core/test/test_libzfs_core.py` |
| guards | 921970 | 36204 | 27 | `contrib/llvm-project/clang/lib/Headers/altivec.h` |
| danger | 219991 | 18869 | 5 | `usr.sbin/etcupdate/etcupdate.sh` |
| concurrency | 44824 | 5614 | 0 | `sys/cam/ctl/ctl.c` |
| connectivity | 397722 | 38738 | 11 | `sys/dev/bnxt/bnxt_en/hsi_struct_def.h` |
| io | 53154 | 8524 | 0 | `contrib/lua/doc/manual.html` |
| crypto | 5 | 4 | 0 | `tests/sys/geom/class/eli/gentestvect.py` |
| ipc | 16808 | 3860 | 0 | `crypto/openssl/crypto/bn/asm/ppc64-mont.pl` |
| time | 4736 | 1662 | 0 | `lib/libc/softfloat/timesoftfloat.c` |
| serialization | 1619 | 301 | 0 | `contrib/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors.inc` |
| regex | 18638 | 3061 | 0 | `crypto/openssl/crypto/chacha/asm/chacha-loongarch64.pl` |
| events | 15334 | 3125 | 0 | `crypto/openssh/configure.ac` |
| tests | 23896 | 995 | 0 | `contrib/googletest/googletest/test/gtest_unittest.cc` |
| docs | 393580 | 14961 | 2 | `contrib/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h` |
| debt | 129551 | 17892 | 2 | `contrib/netbsd-tests/kernel/t_ptrace_wait.c` |
| mutation | 4181338 | 54662 | 118 | `contrib/one-true-awk/testdir/funstack.in` |
| dead_code | 176087 | 24030 | 4 | `contrib/llvm-project/llvm/lib/IR/Core.cpp` |
| credential | 575 | 127 | 0 | `crypto/openssl/test/crltest.c` |
| threat | 1801 | 300 | 0 | `crypto/krb5/src/lib/crypto/crypto_tests/t_decrypt.c` |
| ml_ai | 26146 | 3310 | 0 | `contrib/llvm-project/clang/lib/Headers/avx512fintrin.h` |
| ui | 2808 | 259 | 0 | `contrib/lua/doc/manual.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `contrib/lua/doc/manual.html` (Hits: 1668)
- `contrib/lua/doc/contents.html` (Hits: 1094)
- `contrib/tzcode/tz-link.html` (Hits: 666)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **jemalloc.c** (`contrib/jemalloc/src/jemalloc.c`) — 7485 inbound connections
2. **unity_fixture.c** (`contrib/ntp/sntp/unity/unity_fixture.c`) — 7479 inbound connections
3. **mv.c** (`sys/dev/hptmv/mv.c`) — 6480 inbound connections
4. **DwarfDebug.cpp** (`contrib/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp`) — 4766 inbound connections
5. **kernel.h** (`sys/sys/kernel.h`) — 3265 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **PassBuilder.cpp** (`contrib/llvm-project/llvm/lib/Passes/PassBuilder.cpp`) — 305 outbound dependencies
2. **sanitizer_platform_limits_netbsd.cpp** (`contrib/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_netbsd.cpp`) — 202 outbound dependencies
3. **ASTReader.cpp** (`contrib/llvm-project/clang/lib/Serialization/ASTReader.cpp`) — 149 outbound dependencies
4. **PassBuilderPipelines.cpp** (`contrib/llvm-project/llvm/lib/Passes/PassBuilderPipelines.cpp`) — 125 outbound dependencies
5. **AsmPrinter.cpp** (`contrib/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinter.cpp`) — 119 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ossl_aes_gcm_encrypt_avx512` **(Many-Argument Workhorses)** (@ `sys/crypto/openssl/amd64/aes-gcm-avx512.S`) -> Impact: **4990.7** | LOC: 65945
- `ossl_aes_gcm_decrypt_avx512` **(Many-Argument Workhorses)** (@ `sys/crypto/openssl/amd64/aes-gcm-avx512.S`) -> Impact: **4990.7** | LOC: 65945
- `hostapd_config_fill` **(Many-Argument Workhorses)** (@ `contrib/wpa/hostapd/config_file.c`) -> Impact: **3741.7** | LOC: 2672
- `CodeGenFunction::EmitBuiltinExpr` **(Many-Argument Workhorses)** (@ `contrib/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`) -> Impact: **2947.5** | LOC: 3719
- `Clang::ConstructJob` **(Many-Argument Workhorses)** (@ `contrib/llvm-project/clang/lib/Driver/ToolChains/Clang.cpp`) -> Impact: **2616.3** | LOC: 3116
- `nfsv4_loadattr` **(Many-Argument Workhorses)** (@ `sys/fs/nfs/nfs_commonsubs.c`) -> Impact: **2574.7** | LOC: 1268
  * *Intent:* /* * Get the attributes for V4. * If the compare flag is true, test for any attribute changes, * otherwise return the attribute values. * These attrib...
- `sctp_setopt` **(Many-Argument Workhorses)** (@ `sys/netinet/sctp_usrreq.c`) -> Impact: **2285.8** | LOC: 3144
- `CodeGenFunction::EmitX86BuiltinExpr` **(Many-Argument Workhorses)** (@ `contrib/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`) -> Impact: **2262.4** | LOC: 2466
- `upgradeX86IntrinsicCall` **(Many-Argument Workhorses)** (@ `contrib/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`) -> Impact: **2101.4** | LOC: 1689
- `CodeGenFunction::EmitAArch64BuiltinExpr` **(Many-Argument Workhorses)** (@ `contrib/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`) -> Impact: **1797.6** | LOC: 2592

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sys/kern` | 243 | 204018.16 | 65.78% | 44.77% |
| `crypto/openssh/regress/unittests/hostkeys/testdata` | 30 | 150000.0 | 0.0% | 0.0% |
| `crypto/openssh/regress/unittests/sshkey/testdata` | 43 | 125000.18 | 0.0% | 0.0% |
| `sys/netinet` | 147 | 111705.12 | 36.03% | 16.78% |
| `crypto/openssh/regress/misc/fuzz-harness/testdata` | 18 | 80000.02 | 1.74% | 3.46% |
| `crypto/openssl/apps` | 73 | 70419.59 | 69.54% | 7.65% |
| `crypto/openssh/regress/unittests/sshsig/testdata` | 14 | 70000.0 | 0.0% | 0.0% |
| `sys/net` | 116 | 49038.9 | 32.25% | 19.51% |
| `sys/dev/qlnx/qlnxe` | 102 | 46959.5 | 18.17% | 10.23% |
| `sys/netpfil/ipfilter/netinet` | 45 | 46238.0 | 43.25% | 15.57% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `contrib/bmake/mk/sys/NetBSD.mk` -> **100.0%** Exposure
- `contrib/bmake/mk/sys/UnixWare.mk` -> **100.0%** Exposure
- `contrib/bmake/unit-tests/deptgt-suffixes.mk` -> **100.0%** Exposure
- `contrib/bmake/unit-tests/directive-for-escape.mk` -> **100.0%** Exposure
- `contrib/bmake/unit-tests/directive-include.mk` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cddl/usr.sbin/dwatch/libexec/Makefile` -> **100.0%** Exposure
- `contrib/bmake/unit-tests/Makefile` -> **100.0%** Exposure
- `contrib/bmake/unit-tests/varmod-hash.mk` -> **100.0%** Exposure
- `contrib/elftoolchain/libelf/os.Linux.mk` -> **100.0%** Exposure
- `contrib/wpa/hostapd/Android.mk` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `contrib/llvm-project/llvm/lib/IR/Core.cpp` -> **623** Orphaned Functions | **0** Duplicates
- `contrib/llvm-project/clang/lib/Headers/lasxintrin.h` -> **537** Orphaned Functions | **0** Duplicates
- `contrib/llvm-project/clang/lib/Headers/lsxintrin.h` -> **519** Orphaned Functions | **0** Duplicates
- `contrib/llvm-project/clang/include/clang/AST/OpenMPClause.h` -> **0** Orphaned Functions | **488** Duplicates
- `contrib/llvm-project/clang/lib/Serialization/ASTReader.cpp` -> **382** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `contrib/wpa/src/tls/tlsv1_cred.c` -> **100.0%** Exposure
- `contrib/wpa/wpa_supplicant/eapol_test.c` -> **100.0%** Exposure
- `crypto/openssl/test/pemtest.c` -> **100.0%** Exposure
- `crypto/openssh/regress/brokenkeys.sh` -> **100.0%** Exposure
- `crypto/openssh/regress/unittests/hostkeys/mktestdata.sh` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1009` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `347896` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sys/netinet/tcp_stacks/rack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.788)
- **Top Global Matches:** file_cluster_8: 8.788, file_cluster_6: 16.358, file_cluster_3: 23.003
- **Magnitude:** 26040.76 | **LOC:** 24750 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **74**; blast radius 0.005; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rack_output` **(Many-Argument Workhorses)** (Impact: 1229.6)
  * `rack_process_option` **(Many-Argument Workhorses)** (Impact: 694.8)
  * `rack_do_segment_nounlock` **(Many-Argument Workhorses)** (Impact: 486.0)
  * `rack_proc_sack_blk` **(Many-Argument Workhorses)** (Impact: 479.8)
  * `rack_fast_rsm_output` **(Many-Argument Workhorses)** (Impact: 424.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4086 instances
* *State Mutation (weighted view):* 13273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3561`, Structural Keywords (return/def/void/export) `structural_boundaries: 1976`, Calls & Signatures With Arguments `args: 478`, Function Declarations `func_start: 218`, Class / Struct Declarations `class_start: 347`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 5101`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 75`
* *Defense:* Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.005
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 109):` cpu.h, in_cksum.h, route.h, nhop.h, vnet.h, cc.h, cc_newreno.h, in.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/fs/nfsclient/nfs_clrpcops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.169)
- **Top Global Matches:** file_cluster_3: 7.169, file_cluster_8: 18.183, file_cluster_6: 31.068
- **Magnitude:** 15786.3 | **LOC:** 10019 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfsrpc_readdirplus` **(Many-Argument Workhorses)** (Impact: 415.9)
    * *Intent:* /* * NFS V3 readdir plus RPC. Used in place of nfsrpc_readdir(). * (Also used for NFS V4 when mount ...
  * `nfsrpc_openrpc` **(Many-Argument Workhorses)** (Impact: 325.5)
    * *Intent:* /* * the actual open rpc */
  * `nfsrpc_readdir` **(Many-Argument Workhorses)** (Impact: 323.5)
    * *Intent:* * 3 - return them to userland in the "struct dirent", so future versions * of libc can use them and ...
  * `nfsrpc_createlayout` **(Many-Argument Workhorses)** (Impact: 287.8)
    * *Intent:* /* * Similar nfsrpc_createv4(), but also does the LayoutGet operation. * Used only for mounts with p...
  * `nfsrpc_rename` **(Many-Argument Workhorses)** (Impact: 277.6)
    * *Intent:* /* * Do an nfs rename rpc. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 2246 instances
* *Async & Concurrency (weighted view):* 18
* *Manual Memory Allocation (weighted view):* 26
* *State Mutation (weighted view):* 7226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1692`, Structural Keywords (return/def/void/export) `structural_boundaries: 1251`, Calls & Signatures With Arguments `args: 441`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 407`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 2734`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Public / Exported Surface `api: 76`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 53):` nfsport.h, nfs.h, opt_inet6.h, cdefs.h, extattr.h, sysctl.h, taskqueue.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `sys/dev/pms/RefTisa/tisa/sassata/sata/host/sat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.503)
- **Top Global Matches:** file_cluster_8: 5.503, file_cluster_6: 13.542, file_cluster_4: 22.303
- **Magnitude:** 15335.96 | **LOC:** 23309 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **31**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (34.8%)
- **Documentation Coverage:** 77.0751% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `satModeSense10` **(Many-Argument Workhorses)** (Impact: 281.8)
    * *Intent:* * * \param tiRoot: Pointer to TISA initiator driver/port instance. * \param tiIORequest: Pointer to ...
  * `satAddSATAIDDevCB` **(Many-Argument Workhorses)** (Impact: 212.1)
    * *Intent:* * new or old. If new, add it to the devicelist. * * \param agRoot: Handles for this instance of SAS/...
  * `satModeSelect10` **(Many-Argument Workhorses)** (Impact: 211.1)
    * *Intent:* * * \param tiRoot: Pointer to TISA initiator driver/port instance. * \param tiIORequest: Pointer to ...
  * `tdsaDiscoveryStartIDDevCB` **(Many-Argument Workhorses)** (Impact: 203.4)
    * *Intent:* * of discovery. * * \param agRoot: Handles for this instance of SAS/SATA hardware * \param agIOReque...
  * `satModeSelect6` **(Many-Argument Workhorses)** (Impact: 179.8)
    * *Intent:* * * \param tiRoot: Pointer to TISA initiator driver/port instance. * \param tiIORequest: Pointer to ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2023 instances
* *State Mutation (weighted view):* 9596
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1242`, Structural Keywords (return/def/void/export) `structural_boundaries: 628`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 125`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 118`, State Mutation `state_mutation: 5550`, Commented-Out Code `dead_code: 38`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* Public / Exported Surface `api: 125`, Imports & Includes `import: 31`
* *Defense:* Documentation Blocks `doc: 757`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 42):` dm.h, dmapi.h, tddmapi.h, sa.h, saapi.h, saosapi.h, sm.h, smapi.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `sys/dev/pms/RefTisa/sat/src/smsat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.716)
- **Top Global Matches:** file_cluster_8: 5.716, file_cluster_6: 12.579, file_cluster_4: 21.267
- **Magnitude:** 15172.7 | **LOC:** 20820 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **15**; blast radius 0.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%), Complexity Load (formerly Cognitive Load) (64.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smsatModeSense10` **(Many-Argument Workhorses)** (Impact: 281.8)
  * `smsatModeSelect10` **(Many-Argument Workhorses)** (Impact: 217.7)
  * `smsatModeSelect6` **(Many-Argument Workhorses)** (Impact: 186.4)
  * `smsatIOStart` **(Many-Argument Workhorses)** (Impact: 150.6)
  * `smsatModeSense6` **(Many-Argument Workhorses)** (Impact: 149.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2014 instances
* *State Mutation (weighted view):* 9671
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1267`, Structural Keywords (return/def/void/export) `structural_boundaries: 611`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 126`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 5643`, Commented-Out Code `dead_code: 241`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 26):` sa.h, saapi.h, saosapi.h, sm.h, smapi.h, tdsmapi.h, smdefs.h, smproto.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `sys/netinet/sctp_output.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.484)
- **Top Global Matches:** file_cluster_3: 10.484, file_cluster_8: 14.396, file_cluster_6: 27.048
- **Magnitude:** 14386.46 | **LOC:** 13929 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **20**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.4%), Complexity Load (formerly Cognitive Load) (72.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sctp_med_chunk_output` **(Many-Argument Workhorses)** (Impact: 985.3)
  * `sctp_lower_sosend` **(Many-Argument Workhorses)** (Impact: 955.2)
  * `sctp_lowlevel_chunk_output` **(Many-Argument Workhorses)** (Impact: 624.5)
  * `sctp_send_initiate_ack` **(Many-Argument Workhorses)** (Impact: 573.8)
    * *Intent:* /* * Given a MBUF chain that was sent into us containing an INIT. Build a * INIT-ACK with COOKIE and...
  * `sctp_chunk_retransmission` **(Many-Argument Workhorses)** (Impact: 348.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2121 instances
* *State Mutation (weighted view):* 6739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1846`, Structural Keywords (return/def/void/export) `structural_boundaries: 1703`, Calls & Signatures With Arguments `args: 402`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 390`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 2497`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 18`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 70):` in_cksum.h, sctp_asconf.h, sctp_auth.h, sctp_bsd_addr.h, sctp_crc32.h, sctp_header.h, sctp_indata.h, sctp_input.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `sys/netinet/tcp_stacks/bbr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.904)
- **Top Global Matches:** file_cluster_8: 9.904, file_cluster_6: 11.231, file_cluster_4: 18.748
- **Magnitude:** 14377.84 | **LOC:** 14818 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **71**; blast radius 0.005; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bbr_output_wtime` **(Many-Argument Workhorses)** (Impact: 1021.6)
    * *Intent:* /* * Return 0 on success and a errno on failure to send. * Note that a 0 return may not mean we sent...
  * `bbr_set_sockopt` **(Many-Argument Workhorses)** (Impact: 319.1)
    * *Intent:* /* * bbr_ctloutput() must drop the inpcb lock before performing copyin on * socket option arguments....
  * `bbr_do_segment_nounlock` **(Many-Argument Workhorses)** (Impact: 290.1)
  * `bbr_process_data` **(Many-Argument Workhorses)** (Impact: 270.2)
    * *Intent:* /* * Return value of 1, the TCB is unlocked and most * likely gone, return value of 0, the TCB is st...
  * `bbr_log_ack` **(Many-Argument Workhorses)** (Impact: 188.6)
    * *Intent:* /* * Returns the number of bytes that were * acknowledged by SACK blocks. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2165 instances
* *State Mutation (weighted view):* 6957
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2138`, Structural Keywords (return/def/void/export) `structural_boundaries: 1260`, Calls & Signatures With Arguments `args: 291`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 180`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2627`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* Imports & Includes `import: 71`
* *Defense:* Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.005
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 101):` in_cksum.h, ethernet.h, if.h, if_var.h, route.h, nhop.h, vnet.h, cc.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/cam/ctl/ctl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.006)
- **Top Global Matches:** file_cluster_6: 7.006, file_cluster_4: 13.042, file_cluster_8: 13.139
- **Magnitude:** 12299.26 | **LOC:** 14553 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **42**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ctl_ioctl` **(Many-Argument Workhorses)** (Impact: 483.7)
  * `ctl_pro_preempt` **(Many-Argument Workhorses)** (Impact: 148.8)
    * *Intent:* /* * Returns 0 if ctl_persistent_reserve_out() should continue, non-zero if * it should return. */
  * `ctl_mode_sense` **(Compute Cores)** (Impact: 129.8)
  * `ctl_persistent_reserve_out` **(Compute Cores)** (Impact: 118.3)
  * `ctl_isc_event_handler` **(Many-Argument Workhorses)** (Impact: 105.0)
    * *Intent:* /* * ISC (Inter Shelf Communication) event handler. Events from the HA * subsystem come in here. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 19 instances
* *Amplified Race Conditions:* 106 instances
* *Amplified Cascading Flux:* 1991 instances
* *Async & Concurrency (weighted view):* 650
* *Manual Memory Allocation (weighted view):* 50
* *State Mutation (weighted view):* 6660
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1780`, Structural Keywords (return/def/void/export) `structural_boundaries: 2475`, Calls & Signatures With Arguments `args: 409`, Function Declarations `func_start: 226`, Class / Struct Declarations `class_start: 485`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 2678`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 42`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 120`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Locks & Synchronization `sync_locks: 322`, Immutability (const/readonly/final) `immutability_locks: 66`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 80):` cam.h, ctl.h, ctl_backend.h, ctl_debug.h, ctl_error.h, ctl_frontend.h, ctl_ha.h, ctl_io.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `sys/dev/bxe/bxe.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.823)
- **Top Global Matches:** file_cluster_4: 5.823, file_cluster_6: 8.807, file_cluster_16: 12.223
- **Magnitude:** 12065.52 | **LOC:** 19454 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (68.3%)
- **Documentation Coverage:** 98.6355% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bxe_tx_encap` **(Many-Argument Workhorses)** (Impact: 135.8)
    * *Intent:* /* * Encapsulte an mbuf cluster into the tx bd chain and makes the memory * visible to the controlle...
  * `bxe_eioctl` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `bxe_ioctl` **(Many-Argument Workhorses)** (Impact: 94.7)
    * *Intent:* /* * Handles any IOCTL calls from the operating system. * * Returns: * 0 = Success, >0 Failure */
  * `bxe_init_hw_common` **(Many-Argument Workhorses)** (Impact: 93.5)
    * *Intent:* /** * bxe_init_hw_common - initialize the HW at the COMMON phase. * * @sc: driver handle */
  * `bxe_check_blocks_with_parity1` **(Many-Argument Workhorses)** (Impact: 92.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 1861 instances
* *Async & Concurrency (weighted view):* 18
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 6234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2118`, Structural Keywords (return/def/void/export) `structural_boundaries: 1900`, Calls & Signatures With Arguments `args: 680`, Function Declarations `func_start: 422`, Class / Struct Declarations `class_start: 276`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 2512`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 105`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 65):` 57710_int_offsets.h, 57711_int_offsets.h, 57712_int_offsets.h, bxe.h, bxe_dump.h, bxe_ioctl.h, ecore_init.h, ecore_init_ops.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `sys/netpfil/pf/pf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.248)
- **Top Global Matches:** file_cluster_6: 8.248, file_cluster_8: 9.595, file_cluster_4: 16.055
- **Magnitude:** 11960.76 | **LOC:** 12125 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 63.6%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **67**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 99.3671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pf_test` **(Many-Argument Workhorses)** (Impact: 518.0)
  * `pf_test_state_icmp` **(Many-Argument Workhorses)** (Impact: 442.9)
  * `pf_tcp_track_full` **(Many-Argument Workhorses)** (Impact: 346.6)
  * `pf_test_rule` **(Many-Argument Workhorses)** (Impact: 245.4)
  * `pf_route` **(Many-Argument Workhorses)** (Impact: 235.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1697 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 5309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1940`, Structural Keywords (return/def/void/export) `structural_boundaries: 1973`, Calls & Signatures With Arguments `args: 496`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 405`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1915`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 86`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 68`
* *Defense:* Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 62`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 126):` sha512.h, in_cksum.h, if.h, if_pflog.h, if_pfsync.h, if_private.h, if_types.h, if_var.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `sys/dev/cxgbe/t4_main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_4: 6.953, file_cluster_6: 8.405, file_cluster_16: 13.628
- **Magnitude:** 11103.6 | **LOC:** 14378 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **51**; blast radius 0.008; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%), Guard Balance (formerly Safety Score) (73.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `port_mword` **(Compute Cores)** (Impact: 166.1)
    * *Intent:* /* * Base media word (without ETHER, pause, link active, etc.) for the port at the * given speed. */
  * `cxgbe_ioctl` **(Many-Argument Workhorses)** (Impact: 163.4)
  * `t4_ioctl` **(Many-Argument Workhorses)** (Impact: 132.8)
  * `sysctl_meminfo` **(Many-Argument Workhorses)** (Impact: 127.6)
  * `t4_attach` **(Many-Argument Workhorses)** (Impact: 116.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Race Conditions:* 66 instances
* *Amplified Cascading Flux:* 1915 instances
* *Async & Concurrency (weighted view):* 399
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 6056
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1816`, Structural Keywords (return/def/void/export) `structural_boundaries: 1681`, Calls & Signatures With Arguments `args: 775`, Function Declarations `func_start: 262`, Class / Struct Declarations `class_start: 381`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 2226`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 17`, Locks & Synchronization `sync_locks: 178`, Immutability (const/readonly/final) `immutability_locks: 78`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.008
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 120):` common.h, t4_msg.h, t4_regs.h, t4_regs_values.h, cudbg.h, db_lex.h, ddb.h, pcireg.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `sys/ufs/ffs/ffs_softdep.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.732)
- **Top Global Matches:** file_cluster_4: 5.732, file_cluster_6: 8.859, file_cluster_16: 12.363
- **Magnitude:** 10478.04 | **LOC:** 15021 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **42**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (70.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `softdep_journal_freeblocks` **(Many-Argument Workhorses)** (Impact: 144.2)
    * *Intent:* * disk through step 4. * 4) Reap unsatisfied dependencies that are beyond the truncated area, * elim...
  * `handle_written_inodeblock` **(Many-Argument Workhorses)** (Impact: 137.1)
    * *Intent:* /* * Called from within softdep_disk_write_complete above to restore * in-memory inode block content...
  * `softdep_process_journal` **(Many-Argument Workhorses)** (Impact: 109.2)
    * *Intent:* /* * Flush some journal records to disk. */
  * `softdep_check_suspend` **(Many-Argument Workhorses)** (Impact: 100.2)
    * *Intent:* /* * Check if it is safe to suspend the file system now. On entry, * the vnode interlock for devvp s...
  * `initiate_write_inodeblock_ufs2` **(Many-Argument Workhorses)** (Impact: 99.8)
    * *Intent:* /* * Version of initiate_write_inodeblock that handles UFS2 dinodes. * Note that any bug fixes made ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 1652 instances
* *Manual Memory Allocation (weighted view):* 38
* *State Mutation (weighted view):* 5314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1583`, Structural Keywords (return/def/void/export) `structural_boundaries: 2637`, Calls & Signatures With Arguments `args: 776`, Function Declarations `func_start: 324`, Class / Struct Declarations `class_start: 919`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 2010`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 42`
* *Defense:* Test Assertions `test: 11`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 76):` ddb.h, geom.h, geom_vfs.h, opt_ddb.h, opt_ffs.h, opt_quota.h, bio.h, buf.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `sbin/camcontrol/camcontrol.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.749)
- **Top Global Matches:** file_cluster_8: 7.749, file_cluster_3: 17.705, file_cluster_6: 19.298
- **Magnitude:** 10115.64 | **LOC:** 10824 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **32**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readdefects` **(Many-Argument Workhorses)** (Impact: 381.0)
  * `sanitize` **(Many-Argument Workhorses)** (Impact: 335.4)
  * `ratecontrol` **(Many-Argument Workhorses)** (Impact: 288.0)
  * `mmcsdcmd` **(Many-Argument Workhorses)** (Impact: 274.5)
  * `atacapprint` **(Compute Cores)** (Impact: 239.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 1398 instances
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 4276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1848`, Structural Keywords (return/def/void/export) `structural_boundaries: 1072`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 190`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 1480`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 20`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 79):` ata_all.h, cam.h, cam_ccb.h, cam_debug.h, mmc_all.h, scsi_all.h, scsi_da.h, scsi_message.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `sys/amd64/amd64/pmap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.288)
- **Top Global Matches:** file_cluster_4: 5.288, file_cluster_6: 10.327, file_cluster_16: 11.035
- **Magnitude:** 10106.42 | **LOC:** 12332 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **59**; blast radius 0.023; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 99.5833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pmap_enter` **(Many-Argument Workhorses)** (Impact: 193.5)
    * *Intent:* * the specified virtual address (v) in the * target physical map with the protection requested. * * ...
  * `pmap_change_props_locked` **(Many-Argument Workhorses)** (Impact: 149.2)
  * `pmap_copy` **(Many-Argument Workhorses)** (Impact: 102.4)
    * *Intent:* /* * Copy the range specified by src_addr/len * from the source map to the range dst_addr/len * in t...
  * `pmap_enter_pde` **(Many-Argument Workhorses)** (Impact: 102.1)
    * *Intent:* * KERN_FAILURE if either (1) PMAP_ENTER_NOREPLACE was specified and a 4KB * page mapping already exi...
  * `pmap_enter_quick_locked` **(Many-Argument Workhorses)** (Impact: 88.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 1746 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 5485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1393`, Structural Keywords (return/def/void/export) `structural_boundaries: 1313`, Calls & Signatures With Arguments `args: 552`, Function Declarations `func_start: 311`, Class / Struct Declarations `class_start: 143`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, State Mutation `state_mutation: 1993`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 165`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 75`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 77):` ddb.h, asan.h, cpu.h, cputypes.h, intr_machdep.h, md_var.h, msan.h, pcb.h...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `sys/fs/nfs/nfs_commonsubs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_8: 6.018, file_cluster_6: 12.999, file_cluster_4: 21.689
- **Magnitude:** 9629.58 | **LOC:** 5610 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **8**; blast radius 0.01; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.8%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfsv4_loadattr` **(Many-Argument Workhorses)** (Impact: 2574.7)
    * *Intent:* /* * Get the attributes for V4. * If the compare flag is true, test for any attribute changes, * oth...
  * `nfsv4_fillattr` **(Many-Argument Workhorses)** (Impact: 1000.2)
    * *Intent:* /* * Fill in the attributes as marked by the bitmap (V4). */
  * `nfscl_reqstart` **(Many-Argument Workhorses)** (Impact: 163.5)
    * *Intent:* /* * Start building a request. Mostly just put the first file handle in * place. */
  * `nfscl_fillsattr` **(Many-Argument Workhorses)** (Impact: 141.6)
    * *Intent:* /* * Fill in the setable attributes. The full argument indicates whether * to fill in them all or ju...
  * `nfssvc_idname` **(Many-Argument Workhorses)** (Impact: 139.9)
    * *Intent:* /* * This function is called from the nfssvc(2) system call, to update the * kernel user/group name ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 15 instances
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 1359 instances
* *Async & Concurrency (weighted view):* 162
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 4120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1181`, Structural Keywords (return/def/void/export) `structural_boundaries: 526`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 80`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1402`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 56`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 8`
* *Defense:* Locks & Synchronization `sync_locks: 59`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` nfsport.h, nfsmount.h, opt_inet.h, opt_inet6.h, mac_framework.h, cdefs.h, extattr.h, vm_param.h
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `sys/fs/nfsserver/nfs_nfsdport.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.937)
- **Top Global Matches:** file_cluster_8: 6.937, file_cluster_6: 10.814, file_cluster_4: 19.338
- **Magnitude:** 9628.92 | **LOC:** 7622 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfsrvd_readdirplus` **(Many-Argument Workhorses)** (Impact: 369.1)
    * *Intent:* /* * Readdirplus for V3 and Readdir for V4. */
  * `nfsv4_sattr` **(Many-Argument Workhorses)** (Impact: 340.8)
    * *Intent:* /* * Handle the setable attributes for V4. * Returns NFSERR_BADXDR if it can't be parsed, 0 otherwis...
  * `nfsrv_dsgetsockmnt` **(Many-Argument Workhorses)** (Impact: 326.8)
    * *Intent:* /* * Get the DS mount point, fh and directory from the "pnfsd.dsfile" extended * attribute. * newnmp...
  * `nfsrv_proxyds` **(Many-Argument Workhorses)** (Impact: 208.0)
  * `nfsvno_open` **(Many-Argument Workhorses)** (Impact: 164.5)
    * *Intent:* /* * Do the vnode op stuff for Open. Similar to nfsvno_createsub(), but * must handle nfsrv_openchec...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 30 instances
* *Amplified Cascading Flux:* 1535 instances
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 4776
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1159`, Structural Keywords (return/def/void/export) `structural_boundaries: 943`, Calls & Signatures With Arguments `args: 210`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 275`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 1706`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 13`
* *Defense:* Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 73):` nfsport.h, nlm.h, nlm_prot.h, mac_framework.h, callout.h, capsicum.h, extattr.h, filio.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `sys/dev/bxe/bxe_elink.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.261)
- **Top Global Matches:** file_cluster_4: 7.261, file_cluster_6: 7.546, file_cluster_16: 14.047
- **Magnitude:** 9420.7 | **LOC:** 15119 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.005; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%), Complexity Load (formerly Cognitive Load) (62.8%)
- **Documentation Coverage:** 99.3569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elink_set_led` **(Many-Argument Workhorses)** (Impact: 101.4)
  * `elink_link_update` **(Many-Argument Workhorses)** (Impact: 95.0)
    * *Intent:* /* The elink_link_update function should be called upon link * interrupt. * Link is considered up as...
  * `elink_populate_ext_phy` **(Many-Argument Workhorses)** (Impact: 88.4)
  * `elink_get_link_speed_duplex` **(Many-Argument Workhorses)** (Impact: 81.3)
  * `elink_848x3_config_init` **(Many-Argument Workhorses)** (Impact: 80.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1331 instances
* *State Mutation (weighted view):* 4285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1627`, Structural Keywords (return/def/void/export) `structural_boundaries: 1548`, Calls & Signatures With Arguments `args: 384`, Function Declarations `func_start: 281`, Class / Struct Declarations `class_start: 456`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1623`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 90`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.005
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 11):` bxe.h, bxe_elink.h, ecore_fw_defs.h, ecore_hsi.h, ecore_mfw_req.h, ecore_reg.h, cdefs.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/netpfil/ipfilter/netinet/fil.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.181)
- **Top Global Matches:** file_cluster_6: 7.181, file_cluster_4: 9.636, file_cluster_8: 17.183
- **Magnitude:** 9169.64 | **LOC:** 10060 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **54** in-repo importer(s); it depends on **49**; blast radius 0.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ipf_checkl4sum` **(Many-Argument Workhorses)** (Impact: 926.2)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_chec...
  * `frrequest` **(Many-Argument Workhorses)** (Impact: 565.6)
    * *Intent:* /* Parameters: unit(I) - device for which this is for */ /* req(I) - ioctl command (SIOC*) */ /* dat...
  * `ipf_ipf_ioctl` **(Many-Argument Workhorses)** (Impact: 220.3)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_ipf_...
  * `ipf_scanlist` **(Many-Argument Workhorses)** (Impact: 122.8)
    * *Intent:* /* Returns: int - result flags of scanning filter list */ /* Parameters: fin(I) - pointer to packet ...
  * `ipf_ipftune` **(Many-Argument Workhorses)** (Impact: 102.3)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_tune...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1425 instances
* *State Mutation (weighted view):* 4442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1372`, Structural Keywords (return/def/void/export) `structural_boundaries: 869`, Calls & Signatures With Arguments `args: 310`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 1592`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 72):` ipf.h, ipt.h, af.h, bpf.h, if.h, icmp6.h, in.h, in_systm.h...
  * `Imported By (In-Degree: 54):` (Excluded from Brief to save tokens)

### `sys/fs/nfsserver/nfs_nfsdstate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.642)
- **Top Global Matches:** file_cluster_8: 8.642, file_cluster_6: 9.275, file_cluster_4: 17.377
- **Magnitude:** 9089.16 | **LOC:** 9058 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (78.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfsrv_lockctrl` **(Many-Argument Workhorses)** (Impact: 637.7)
    * *Intent:* /* * Lock control function called to update lock status. * Returns 0 upon success, -1 if there is no...
  * `nfsrv_openctrl` **(Many-Argument Workhorses)** (Impact: 390.2)
    * *Intent:* /* * Open control function to create/update open state for an open. */
  * `nfsrv_getclient` **(Many-Argument Workhorses)** (Impact: 270.5)
    * *Intent:* /* * Check to see if the client id exists and optionally confirm it. */
  * `nfsrv_opencheck` **(Many-Argument Workhorses)** (Impact: 170.9)
    * *Intent:* /* * Check for state errors for Open. * repstat is passed back out as an error if more critical erro...
  * `nfsrv_mdscopymr` **(Many-Argument Workhorses)** (Impact: 168.6)
    * *Intent:* /* * Look up the MDS file shared locked, and then get the extended attribute * to find the extant DS...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 12 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1310 instances
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 4208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1173`, Structural Keywords (return/def/void/export) `structural_boundaries: 930`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 243`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1588`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 11`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` nfsport.h, opt_inet.h, opt_inet6.h, cdefs.h, extattr.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `sys/fs/nfsserver/nfs_nfsdserv.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.3)
- **Top Global Matches:** file_cluster_3: 6.3, file_cluster_8: 25.138, file_cluster_6: 38.161
- **Magnitude:** 8936.56 | **LOC:** 6703 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.005; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Complexity Load (formerly Cognitive Load) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfsrvd_open` **(Many-Argument Workhorses)** (Impact: 517.8)
    * *Intent:* /* * nfsv4 open service */
  * `nfsrvd_setattr` **(Many-Argument Workhorses)** (Impact: 231.0)
    * *Intent:* /* * nfs setattr service */
  * `nfsrvd_read` **(Many-Argument Workhorses)** (Impact: 166.8)
    * *Intent:* /* * nfs read service */
  * `nfsrvd_clone` **(Many-Argument Workhorses)** (Impact: 163.6)
    * *Intent:* /* * nfs clone service */
  * `nfsrvd_mknod` **(Many-Argument Workhorses)** (Impact: 159.9)
    * *Intent:* /* * nfs v3 mknod service (and v4 create) */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 1446 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 4674
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1224`, Structural Keywords (return/def/void/export) `structural_boundaries: 538`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 151`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 1782`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* Public / Exported Surface `api: 77`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.005
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 31):` nfsport.h, opt_inet.h, opt_inet6.h, cdefs.h, extattr.h, filio.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/dev/ocs_fc/ocs_hw.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.093)
- **Top Global Matches:** file_cluster_4: 6.093, file_cluster_6: 8.869, file_cluster_16: 13.176
- **Magnitude:** 8438.26 | **LOC:** 12703 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **4**; blast radius 0.009; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%), Complexity Load (formerly Cognitive Load) (55.0%)
- **Documentation Coverage:** 27.5229% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ocs_hw_get` **(Many-Argument Workhorses)** (Impact: 212.3)
  * `ocs_hw_io_send` **(Many-Argument Workhorses)** (Impact: 176.2)
    * *Intent:* * @param type Type of IO (target read, target response, and so on). * @param io Previously-allocated...
  * `ocs_hw_init` **(Many-Argument Workhorses)** (Impact: 156.6)
    * *Intent:* * @ingroup devInitShutdown * @brief Allocate memory structures to prepare for the device operation. ...
  * `ocs_hw_set` **(Many-Argument Workhorses)** (Impact: 155.1)
  * `ocs_hw_srrs_send` **(Many-Argument Workhorses)** (Impact: 148.4)
    * *Intent:* * * @param hw Hardware context. * @param type Type of sequence (ELS request/response, FC-CT). * @par...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1214 instances
* *State Mutation (weighted view):* 3805
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1529`, Structural Keywords (return/def/void/export) `structural_boundaries: 1186`, Calls & Signatures With Arguments `args: 323`, Function Declarations `func_start: 225`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 1377`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 178`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.009
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 33):` ocs.h, ocs_hw.h, ocs_hw_queues.h, ocs_os.h
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `sys/arm64/arm64/pmap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.923)
- **Top Global Matches:** file_cluster_4: 6.923, file_cluster_6: 7.1, file_cluster_16: 14.548
- **Magnitude:** 8385.84 | **LOC:** 10232 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **49**; blast radius 0.009; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%), Complexity Load (formerly Cognitive Load) (75.3%)
- **Documentation Coverage:** 99.41% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pmap_enter` **(Many-Argument Workhorses)** (Impact: 250.2)
    * *Intent:* /* * Insert the given physical page (p) at * the specified virtual address (v) in the * target physi...
  * `pmap_change_props_locked` **(Many-Argument Workhorses)** (Impact: 131.9)
  * `pmap_enter_quick_locked` **(Many-Argument Workhorses)** (Impact: 116.5)
  * `pmap_enter_l3c` **(Many-Argument Workhorses)** (Impact: 111.4)
  * `pmap_enter_l2` **(Many-Argument Workhorses)** (Impact: 110.1)
    * *Intent:* /* * Tries to create the specified L2 page mapping. Returns KERN_SUCCESS if * the mapping was create...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 1371 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 4264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1183`, Structural Keywords (return/def/void/export) `structural_boundaries: 1072`, Calls & Signatures With Arguments `args: 487`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 1522`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 135`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 49`
* *Defense:* Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 74`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.009
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 72):` asan.h, cpu_feat.h, elf.h, ifunc.h, machdep.h, md_var.h, pcb.h, opt_vm.h...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `sys/netpfil/ipfilter/netinet/ip_nat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.997)
- **Top Global Matches:** file_cluster_8: 9.997, file_cluster_3: 14.626, file_cluster_6: 22.274
- **Magnitude:** 8292.24 | **LOC:** 8417 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **49**; blast radius 0.009; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ipf_nat_ioctl` **(Many-Argument Workhorses)** (Impact: 332.6)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_nat_...
  * `ipf_nat_inlookup` **(Many-Argument Workhorses)** (Impact: 202.1)
    * *Intent:* /* mapdst(I) - destination IP address */ /* */ /* Lookup a nat entry based on the mapped destination...
  * `ipf_nat_outlookup` **(Many-Argument Workhorses)** (Impact: 191.8)
    * *Intent:* /* rw(I) - 1 == write lock on held, 0 == read lock. */ /* */ /* Lookup a nat entry based on the sour...
  * `ipf_nat_matcharray` **(Many-Argument Workhorses)** (Impact: 151.1)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_nat_...
  * `ipf_nat_newmap` **(Many-Argument Workhorses)** (Impact: 148.5)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* Function: ipf_nat_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1433 instances
* *State Mutation (weighted view):* 4437
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1331`, Structural Keywords (return/def/void/export) `structural_boundaries: 570`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 68`, State Mutation `state_mutation: 1571`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.009
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 61):` md5.h, af.h, if.h, if_var.h, in.h, in_systm.h, ip.h, ip_compat.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `sys/dev/pms/RefTisa/sat/src/smsatcb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.548)
- **Top Global Matches:** file_cluster_3: 15.548, file_cluster_1: 34.266, file_cluster_8: 36.558
- **Magnitude:** 8107.0 | **LOC:** 13769 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (41.1%)
- **Documentation Coverage:** 86.4407% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smsatLogSenseCB` **(Many-Argument Workhorses)** (Impact: 277.1)
  * `smsatDelayedProcessAbnormalCompletion` **(Many-Argument Workhorses)** (Impact: 272.7)
  * `smsatProcessAbnormalCompletion` **(Many-Argument Workhorses)** (Impact: 266.9)
  * `smsatStartStopUnitCB` **(Many-Argument Workhorses)** (Impact: 184.2)
  * `smsatRequestSenseCB` **(Many-Argument Workhorses)** (Impact: 178.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 762 instances
* *State Mutation (weighted view):* 2864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1219`, Structural Keywords (return/def/void/export) `structural_boundaries: 645`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 240`, State Mutation `state_mutation: 1340`, Commented-Out Code `dead_code: 15`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 22):` sa.h, saapi.h, saosapi.h, sm.h, smapi.h, tdsmapi.h, smdefs.h, smproto.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sys/dev/sound/pci/hda/hdaa.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.559)
- **Top Global Matches:** file_cluster_8: 10.559, file_cluster_3: 14.539, file_cluster_6: 22.714
- **Magnitude:** 8053.28 | **LOC:** 7175 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hdaa_audio_trace_dac` **(Many-Argument Workhorses)** (Impact: 131.3)
    * *Intent:* /* * Trace path from DAC to pin. */
  * `hdaa_audio_trace_adc` **(Many-Argument Workhorses)** (Impact: 130.6)
    * *Intent:* /* * Trace path from widget to ADC. */
  * `hdaa_audio_ctl_source_amp` **(Many-Argument Workhorses)** (Impact: 110.0)
    * *Intent:* /* * Find controls to control amplification for source and calculate possible * amplification range....
  * `hdaa_pcmchannel_setup` **(Compute Cores)** (Impact: 107.7)
  * `hdaa_audio_ctl_dest_amp` **(Many-Argument Workhorses)** (Impact: 97.8)
    * *Intent:* /* * Find controls to control amplification for destination and calculate * possible amplification r...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1385 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 4248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1441`, Structural Keywords (return/def/void/export) `structural_boundaries: 857`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 177`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1478`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 42):` hda_reg.h, hdaa.h, hdac.h, sound.h, mixer_if.h, opt_snd.h, ctype.h, taskqueue.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/dev/cxgbe/common/t4_hw.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.19)
- **Top Global Matches:** file_cluster_4: 5.19, file_cluster_16: 8.258, file_cluster_15: 8.853
- **Magnitude:** 7961.48 | **LOC:** 13642 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **8**; blast radius 0.012; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (71.2%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 28.7846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `t4_wr_mbox_meat_timeout` **(Many-Argument Workhorses)** (Impact: 105.2)
    * *Intent:* * store the FW's reply to the command. The command and its optional * reply are of the same length. ...
  * `t4_link_l1cfg` **(Many-Argument Workhorses)** (Impact: 73.6)
    * *Intent:* /** * t4_link_l1cfg - apply link configuration to MAC/PHY * @phy: the PHY to setup * @mac: the MAC t...
  * `t4_fw_hello` **(Many-Argument Workhorses)** (Impact: 62.1)
    * *Intent:* /** * t4_fw_hello - establish communication with FW * @adap: the adapter * @mbox: mailbox to use for...
  * `t4_filter_field_shift` **(Compute Cores)** (Impact: 58.4)
    * *Intent:* /** * t4_filter_field_shift - calculate filter field shift * @adap: the adapter * @filter_sel: the d...
  * `mem_intr_handler` **(Many-Argument Workhorses)** (Impact: 57.6)
    * *Intent:* /* * EDC/MC interrupt handler. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1307 instances
* *State Mutation (weighted view):* 4345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 938`, Structural Keywords (return/def/void/export) `structural_boundaries: 1208`, Calls & Signatures With Arguments `args: 663`, Function Declarations `func_start: 256`, Class / Struct Declarations `class_start: 113`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 1731`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 129`
* *Architecture:* Public / Exported Surface `api: 191`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 164`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 253`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 19):` common.h, t4fw_interface.h, opt_inet.h, cdefs.h, eventhandler.h, param.h, t4_regs.h, t4_regs_values.h
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `contrib/llvm-project/libcxx/include/__memory/temp_value.h` (CPP) | Magnitude: 0.08 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Preprocessor Directives & Macros (macros: 8), Imports & Includes (import: 5)
- `contrib/llvm-project/llvm/include/llvm/IR/ValueSymbolTable.h` (CPP) | Magnitude: 0.2 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 55), Documentation Blocks (doc: 53), Space Indentation (indent_spaces: 33), Class / Struct Declarations (class_start: 12)
- `contrib/llvm-project/llvm/include/llvm/IR/ValueMap.h` (CPP) | Magnitude: 1.72 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 246), Structural Keywords (return/def/void/export) (structural_boundaries: 178), Calls & Signatures With Arguments (args: 83), Pointers & Addressing (pointers: 71)
- `contrib/llvm-project/llvm/include/llvm/Support/ArrayRecycler.h` (CPP) | Magnitude: 0.57 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Documentation Blocks (doc: 31), Calls & Signatures With Arguments (args: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24)
- `contrib/llvm-project/llvm/include/llvm/CodeGen/NonRelocatableStringpool.h` (CPP) | Magnitude: 0.12 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Documentation Blocks (doc: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crypto/openssl/test/recipes/70-test_quic_multistream.t` (PERL) | Magnitude: 0.21 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `tests/sys/fs/fusefs/default_permissions_privileged.cc` (CPP) | Magnitude: 29.36 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 10), State Mutation (state_mutation: 8)
- `crypto/openssl/util/mknum.pl` (PERL) | Magnitude: 0.36 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 34), Global State (globals: 26)
- `crypto/openssl/test/recipes/25-test_req.t` (PERL) | Magnitude: 0.92 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 431), Test Assertions (test: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 55), State Mutation (state_mutation: 43)
- `tests/sys/fs/fusefs/readlink.cc` (CPP) | Magnitude: 32.24 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 76), Calls & Signatures With Arguments (args: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `contrib/llvm-project/clang/lib/Driver/DriverOptions.cpp` (CPP) | Magnitude: 0.04 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 9), Preprocessor Directives & Macros (macros: 8), Immutability (const/readonly/final) (immutability_locks: 8)
- `crypto/openssl/crypto/evp/m_null.c` (C) | Magnitude: 0.09 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 6)
- `sys/contrib/libsodium/src/libsodium/crypto_stream/xsalsa20/stream_xsalsa20.c` (C) | Magnitude: 0.24 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Pointers & Addressing (pointers: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Immutability (const/readonly/final) (immutability_locks: 8)
- `contrib/llvm-project/clang/include/clang/Serialization/ContinuousRangeMap.h` (CPP) | Magnitude: 0.58 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Function Declarations (func_start: 17), Calls & Signatures With Arguments (args: 15)
- `contrib/opencsd/decoder/include/opencsd/etmv3/trc_pkt_decode_etmv3.h` (CPP) | Magnitude: 1.07 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Branches & Conditionals (branch: 36), Immutability (const/readonly/final) (immutability_locks: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `contrib/llvm-project/lldb/include/lldb/Utility/StructuredData.h` (CPP) | Magnitude: 3.06 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 399), Structural Keywords (return/def/void/export) (structural_boundaries: 167), Pointers & Addressing (pointers: 93), Function Declarations (func_start: 74)
- `sys/amd64/include/counter.h` (C) | Magnitude: 15.62 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Preprocessor Directives & Macros (macros: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8)
- `contrib/llvm-project/libcxx/include/__thread/support/c11.h` (CPP) | Magnitude: 0.97 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 73), Space Indentation (indent_spaces: 33), Function Declarations (func_start: 28), Public / Exported Surface (api: 27)
- `crypto/openssl/test/x509_test.c` (C) | Magnitude: 1.37 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 192), Calls & Signatures With Arguments (args: 44), Pointers & Addressing (pointers: 32), Short-Circuit Boolean Operators (short_circuit: 29)
- `sys/contrib/libsodium/src/libsodium/sodium/utils.c` (C) | Magnitude: 3.66 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Pointers & Addressing (pointers: 153), Preprocessor Directives & Macros (macros: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 104)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `contrib/llvm-project/libcxx/include/__utility/unreachable.h` (CPP) | Magnitude: 0.03 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Function Declarations (func_start: 2), Imports & Includes (import: 2)
- `contrib/libarchive/libarchive/test/test_write_format_zip_zip64.c` (C) | Magnitude: 0.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Pointers & Addressing (pointers: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Function Declarations (func_start: 2)
- `contrib/llvm-project/compiler-rt/lib/nsan/tests/NSanUnitTest.cpp` (CPP) | Magnitude: 0.12 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Calls & Signatures With Arguments (args: 30), Test Assertions (test: 27), Explicit Casts & Conversions (explicit_casts: 25)
- `contrib/libarchive/libarchive/test/test_compat_tar_directory.c` (C) | Magnitude: 0.06 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Calls & Signatures With Arguments (args: 5), Pointers & Addressing (pointers: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `contrib/llvm-project/compiler-rt/lib/orc/tests/unit/extensible_rtti_test.cpp` (CPP) | Magnitude: 0.03 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 13), Test Assertions (test: 13), Explicit Casts & Conversions (explicit_casts: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `cddl/contrib/opensolaris/cmd/dtrace/test/tst/common/usdt/tst.include.ksh` (SHELL) | Magnitude: 0.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Tab Indentation (indent_tabs: 4), File & Network I/O (io: 3)
- `sys/dev/hptnr/wj.h` (CPP) | Magnitude: 15.42 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8), Pointers & Addressing (pointers: 7)
- `contrib/ncurses/form/fld_info.c` (C) | Magnitude: 0.43 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Pointers & Addressing (pointers: 29), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `libexec/rc/rc.d/zpool` (SHELL) | Magnitude: 23.9 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Tab Indentation (indent_tabs: 12), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `libexec/rc/rc.bsdextended` (SHELL) | Magnitude: 22.06 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 9), Space Indentation (indent_spaces: 9), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `contrib/netbsd-tests/lib/librt/t_sem.c` (C) | Magnitude: 1.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 174), Pointers & Addressing (pointers: 66), Calls & Signatures With Arguments (args: 28), State Mutation (state_mutation: 27)
- `contrib/llvm-project/clang/lib/Format/UsingDeclarationsSorter.cpp` (CPP) | Magnitude: 1.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Pointers & Addressing (pointers: 83), Calls & Signatures With Arguments (args: 45), Branches & Conditionals (branch: 34)
- `contrib/llvm-project/compiler-rt/lib/orc/executor_symbol_def.h` (CPP) | Magnitude: 0.43 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Calls & Signatures With Arguments (args: 23), Pointers & Addressing (pointers: 19)
- `sys/dev/adb/adb_bus.c` (C) | Magnitude: 264.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 177), Pointers & Addressing (pointers: 106), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 41)
- `sys/dev/isci/scil/sati_synchronize_cache.c` (C) | Magnitude: 17.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Imports & Includes (import: 8), Pointers & Addressing (pointers: 5), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `contrib/netbsd-tests/lib/libc/sys/t_link.c` (C) | Magnitude: 0.6 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 25), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 16)
- `sys/dev/drm2/drm_os_freebsd.h` (C) | Magnitude: 227.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 211), Tab Indentation (indent_tabs: 131), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 112)
- `contrib/libarchive/libarchive/test/test_read_format_zip.c` (C) | Magnitude: 3.13 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 802), Pointers & Addressing (pointers: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Class / Struct Declarations (class_start: 60)
- `contrib/wpa/src/crypto/fips_prf_openssl.c` (C) | Magnitude: 0.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 59), State Mutation (state_mutation: 38), Pointers & Addressing (pointers: 9), Imports & Includes (import: 7)
- `contrib/tcpdump/print-krb.c` (C) | Magnitude: 1.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Preprocessor Directives & Macros (macros: 25), State Mutation (state_mutation: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `contrib/llvm-project/llvm/include/llvm/IR/AssemblyAnnotationWriter.h` (CPP) | Magnitude: 0.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 12), Documentation Blocks (doc: 11), Class / Struct Declarations (class_start: 6)
- `include/ssp/socket.h` (C) | Magnitude: 13.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 33), Tab Indentation (indent_tabs: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 10)
- `contrib/arm-optimized-routines/math/aarch64/experimental/erfinv_24u5.c` (C) | Magnitude: 0.09 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `crypto/openssh/regress/unittests/conversion/tests.c` (C) | Magnitude: 0.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Test Assertions (test: 13), Imports & Includes (import: 8), Defensive Checks (assert/try/guards) (safety: 3)
- `contrib/libarchive/unzip/test/test_x.c` (C) | Magnitude: 0.11 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 36), Preprocessor Directives & Macros (macros: 6), Function Declarations (func_start: 3), State Mutation (state_mutation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crypto/krb5/src/util/profile/argv_parse.h` (C) | Magnitude: 0.13 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 2), Public / Exported Surface (api: 2), Pointers & Addressing (pointers: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `contrib/kyua/utils/cmdline/exceptions_test.cpp` (CPP) | Magnitude: 0.11 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Function Declarations (func_start: 5), Calls & Signatures With Arguments (args: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `contrib/llvm-project/clang/include/clang/Frontend/SerializedDiagnostics.h` (CPP) | Magnitude: 0.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 6)
- `sys/crypto/openssl/i386/crypt586.S` (ASSEMBLY) | Magnitude: 1.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 1712), Tab Indentation (indent_tabs: 1675), Structural Keywords (return/def/void/export) (structural_boundaries: 736), Branches & Conditionals (branch: 2)
- `sys/contrib/libsodium/test/default/box_seal.c` (C) | Magnitude: 0.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Pointers & Addressing (pointers: 6), Print / Console Output (debug_prints: 6), State Mutation (state_mutation: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_3
- `crypto/heimdal/lib/roken/getarg.c` (C) | Magnitude: 7.38 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Tab Indentation (indent_tabs: 154), Pointers & Addressing (pointers: 127), Branches & Conditionals (branch: 120)
- `contrib/tcsh/ed.inputl.c` (C) | Magnitude: 9.46 | Delta: **0.177** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 256), State Mutation (state_mutation: 215), Branches & Conditionals (branch: 173), Variable Declarations (core_var_decl: 171)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `crypto/openssl/crypto/param_build.c` (C) | Magnitude: 3.63 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Pointers & Addressing (pointers: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 53), State Mutation (state_mutation: 53)
- `contrib/googletest/googletest/src/gtest-printers.cc` (CPP) | Magnitude: 3.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Branches & Conditionals (branch: 68), Pointers & Addressing (pointers: 62)
- `contrib/wpa/wpa_supplicant/bgscan_simple.c` (C) | Magnitude: 2.17 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 153), Pointers & Addressing (pointers: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 53), State Mutation (state_mutation: 34)
- `sys/dev/cpufreq/ichss.c` (C) | Magnitude: 201.36 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 162), Pointers & Addressing (pointers: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 42), State Mutation (state_mutation: 40)
- `lib/libc/tests/nss/getserv_test.c` (C) | Magnitude: 394.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 300), Pointers & Addressing (pointers: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Branches & Conditionals (branch: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `contrib/llvm-project/llvm/include/llvm/CodeGen/MachineSSAUpdater.h` (CPP) | Magnitude: 0.17 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 20), Pointers & Addressing (pointers: 13)
- `contrib/llvm-project/compiler-rt/lib/asan/asan_allocator.h` (CPP) | Magnitude: 0.45 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Immutability (const/readonly/final) (immutability_locks: 54), Pointers & Addressing (pointers: 44)
- `tests/atf_python/sys/netlink/utils.py` (PYTHON) | Magnitude: 107.64 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 20), Branches & Conditionals (branch: 15)
- `contrib/llvm-project/llvm/include/llvm/PassAnalysisSupport.h` (CPP) | Magnitude: 1.0 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Pointers & Addressing (pointers: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Documentation Blocks (doc: 59)
- `contrib/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator.h` (CPP) | Magnitude: 0.28 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 17), Pointers & Addressing (pointers: 13), Space Indentation (indent_spaces: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/geom/mirror/geom_mirror.c` (C) | Magnitude: 347.52 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 318), State Mutation (state_mutation: 77), Pointers & Addressing (pointers: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 59)
- `lib/libc/rpc/svc_nl.c` (C) | Magnitude: 180.96 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Pointers & Addressing (pointers: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Branches & Conditionals (branch: 34)
- `lib/libkvm/kvm_i386.c` (C) | Magnitude: 292.4 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 244), Pointers & Addressing (pointers: 101), State Mutation (state_mutation: 58), Branches & Conditionals (branch: 45)
- `usr.sbin/virtual_oss/virtual_equalizer/equalizer.c` (C) | Magnitude: 351.66 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 268), State Mutation (state_mutation: 72), Pointers & Addressing (pointers: 68), Branches & Conditionals (branch: 63)
- `contrib/libarchive/libarchive/archive_read_support_filter_compress.c` (C) | Magnitude: 2.91 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 199), Pointers & Addressing (pointers: 147), State Mutation (state_mutation: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `crypto/openssh/regress/sftp-resume.sh` (SHELL) | Magnitude: 0.21 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11), File & Network I/O (io: 8), Branches & Conditionals (branch: 7)
- `tools/test/stress2/misc/mprotect.sh` (SHELL) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `contrib/llvm-project/llvm/include/llvm/Support/PrettyStackTrace.h` (CPP) | Magnitude: 0.11 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Documentation Blocks (doc: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Immutability (const/readonly/final) (immutability_locks: 19)
- `crypto/krb5/src/lib/krb5/keytab/read_servi.c` (C) | Magnitude: 0.28 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Pointers & Addressing (pointers: 4)
- `sys/dev/isci/scil/scif_sas_remote_device_states.c` (C) | Magnitude: 66.34 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Pointers & Addressing (pointers: 70), Documentation Blocks (doc: 17), Calls & Signatures With Arguments (args: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `contrib/ntp/ntpd/ntp_proto.c` (C) | Magnitude: 38.62 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2524), Pointers & Addressing (pointers: 1309), State Mutation (state_mutation: 794), Branches & Conditionals (branch: 674)
- `contrib/tcpdump/print-isoclns.c` (C) | Magnitude: 26.2 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1972), Branches & Conditionals (branch: 523), State Mutation (state_mutation: 456), Structural Keywords (return/def/void/export) (structural_boundaries: 382)
- `sys/fs/msdosfs/msdosfs_vnops.c` (C) | Magnitude: 1519.48 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1123), Pointers & Addressing (pointers: 714), State Mutation (state_mutation: 313), Branches & Conditionals (branch: 274)
- `contrib/dialog/dlg_keys.c` (C) | Magnitude: 9.09 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Tab Indentation (indent_tabs: 225), Pointers & Addressing (pointers: 188), Branches & Conditionals (branch: 167)
- `usr.sbin/pkg/pkg.c` (C) | Magnitude: 1005.74 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 809), Pointers & Addressing (pointers: 236), Branches & Conditionals (branch: 194), State Mutation (state_mutation: 178)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `sys/netpfil/ipfilter/netinet/ip_lookup.c` (C) | Magnitude: 647.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 405), Pointers & Addressing (pointers: 236), State Mutation (state_mutation: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 90)
- `contrib/atf/atf-c/detail/text.c` (C) | Magnitude: 1.53 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Pointers & Addressing (pointers: 33), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 24)
- `sys/netgraph/bluetooth/drivers/ubt/ng_ubt_rtl.c` (C) | Magnitude: 48.56 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 114), Imports & Includes (import: 18), Pointers & Addressing (pointers: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `contrib/libarchive/libarchive/test/test_tar_large.c` (C) | Magnitude: 1.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 135), Pointers & Addressing (pointers: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 40)
- `sys/contrib/ck/include/ck_hp_fifo.h` (C) | Magnitude: 1.24 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 104), Tab Indentation (indent_tabs: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Branches & Conditionals (branch: 22)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `sys/x86/cpufreq/hwpstate_amd.c` -> Churn: **100.0%** | Cog Load: 72.3377% | Debt: 8.8737%
- `sys/dev/acpica/acpi.c` -> Churn: **96.24%** | Cog Load: 72.4908% | Debt: 42.592%
- `sys/dev/asmc/asmc.c` -> Churn: **89.99%** | Cog Load: 59.5363% | Debt: 0.0%
- `sys/compat/linuxkpi/common/src/linux_80211.c` -> Churn: **86.33%** | Cog Load: 71.8409% | Debt: 50.1804%
- `sys/dev/qlnx/qlnxe/qlnx_os.c` -> Churn: **73.04%** | Cog Load: 89.7943% | Debt: 11.4326%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `sys/netinet/tcp_stacks/rack.c` -> **Randall Stewart** (100.0% isolated ownership) | Magnitude: 26040.76
- `sys/fs/nfsclient/nfs_clrpcops.c` -> **Rick Macklem** (100.0% isolated ownership) | Magnitude: 15786.3
- `sys/netinet/sctp_output.c` -> **Gleb Smirnoff** (100.0% isolated ownership) | Magnitude: 14386.46
- `sys/amd64/amd64/pmap.c` -> **Konstantin Belousov** (100.0% isolated ownership) | Magnitude: 10106.42
- `sys/fs/nfs/nfs_commonsubs.c` -> **Rick Macklem** (100.0% isolated ownership) | Magnitude: 9629.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `contrib/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp` -> **Severity: 738.117** (Blast Radius: 8.589 * Doc Risk: 85.9375%)
- `contrib/jemalloc/src/jemalloc.c` -> **Severity: 567.6** (Blast Radius: 5.676 * Doc Risk: 100.0%)
- `contrib/ntp/sntp/unity/unity_fixture.c` -> **Severity: 518.8** (Blast Radius: 5.188 * Doc Risk: 100.0%)
- `tools/test/stress2/misc/rename12.sh` -> **Severity: 420.7** (Blast Radius: 4.207 * Doc Risk: 100.0%)
- `sys/dev/hptmv/mv.c` -> **Severity: 408.6** (Blast Radius: 4.086 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `1` files carry mainframe facts -- `1` call sites, `0` dataset bindings, `543` record items.

### `share/misc/pci_vendors` (COBOL)
- **Calls:** `CALL IT`
- **Record layouts (543 items):** `PORT (364)`, `FILLER (13)`, `ETHERNET (11)`, `VENDOR (10)`, `UHCI (10)`, `GENERIC (9)`, `GENERIC (8)`, `IRDA (8)`, `ISA (7)`, `GENERIC (7)`, `VENDOR (6)`, `NORMAL (6)` … (+23 more)

- **Mainframe skeleton completeness:** 0% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 82644 literal sites + 4441 sites through wrappers = 87085
- **`memory_alloc`:** 28393 literal sites + 25307 sites through wrappers = 53700
- **`panics_and_aborts`:** 23506 literal sites + 1701 sites through wrappers = 25207

- `malloc` (macro, memory_alloc, primitive): 10792 call sites in 4195 files -- `contrib/llvm-project/openmp/runtime/src/kmp_wrapper_malloc.h`
- `ATF_ADD_TEST_CASE` (macro, memory_alloc, primitive): 1719 call sites in 148 files -- `contrib/atf/atf-c++/macros.hpp`
- `gettext` (function, debug_prints, primitive): 1227 call sites in 24 files -- `contrib/libcbor/doc/Makefile`
- `realloc` (macro, memory_alloc, via unbound_stat_realloc_log): 1150 call sites in 700 files -- `contrib/llvm-project/openmp/runtime/src/kmp_wrapper_malloc.h`
- `kzalloc` (macro, memory_alloc, primitive): 732 call sites in 256 files -- `sys/compat/linuxkpi/common/include/linux/slab.h`
- `BN_new` (macro, memory_alloc, primitive): 625 call sites in 105 files -- `usr.bin/factor/factor.c`
- `archive_entry_new` (function, memory_alloc, via archive_entry_new2): 466 call sites in 123 files -- `contrib/libarchive/libarchive/archive_entry.c`
- `ext_printf` (function, debug_prints, primitive): 350 call sites in 18 files -- `crypto/libecc/src/external_deps/print.c`
- `kmem_zalloc` (function, memory_alloc, primitive): 325 call sites in 110 files -- `contrib/netbsd-tests/sys/uvm/t_uvm_physseg.c`
- `kmalloc` (macro, memory_alloc, primitive): 311 call sites in 151 files -- `contrib/libucl/klib/khash.h`
- `kmem_alloc` (function, memory_alloc, primitive): 309 call sites in 124 files -- `contrib/netbsd-tests/sys/uvm/t_uvm_physseg.c`
- `ReturnImmediate` (function, memory_alloc, primitive): 282 call sites in 43 files -- `tests/sys/fs/fusefs/mockfs.cc`
*(+2597 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2914983 call pairs -- scoped 35.6%, unique 24.0%, ambiguous 12.8%, external 27.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 1830124 | 25.3% | 35.7% | 9.1% | 29.8% |
| cpp | 951751 | 58.5% | 4.2% | 20.8% | 16.5% |
| shell | 83520 | 7.9% | 4.6% | 2.7% | 84.8% |
| m4 | 14581 | 15.1% | 2.8% | 1.2% | 80.9% |
| python | 14167 | 37.6% | 0.0% | 11.9% | 50.5% |
| perl | 8658 | 24.7% | 0.0% | 3.0% | 72.3% |
| yacc | 6701 | 0.3% | 27.3% | 43.3% | 29.2% |
| lua | 2292 | 26.2% | 3.4% | 2.9% | 67.4% |
| java | 762 | 13.8% | 0.1% | 0.4% | 85.7% |
| livecode | 689 | 0.0% | 0.9% | 0.0% | 99.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 33895 source files by call graph, 18731 headers by include count, 33185 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `contrib/jemalloc/src/jemalloc.c` | 7485 | 26653 | 62053 |
| `contrib/ntp/sntp/unity/unity_fixture.c` | 7479 | 26609 | 58641 |
| `contrib/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp` | 4766 | 25709 | 32264 |
| `contrib/xz/src/xz/util.c` | 2579 (+4 possible) | 5707 | 10685 |
| `contrib/unifdef/win32/win32.c` | 2575 | 5696 | 10677 |

| Header | Files that include it |
|---|---|
| `sys/sys/param.h` | 6040 |
| `sys/contrib/openzfs/include/os/linux/spl/sys/param.h` | 6033 |
| `sys/contrib/openzfs/include/os/freebsd/spl/sys/param.h` | 6032 |
| `sys/contrib/openzfs/lib/libspl/include/os/freebsd/sys/param.h` | 6032 |
| `sys/contrib/openzfs/lib/libspl/include/os/linux/sys/param.h` | 6032 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 2072 | 18640 | 731 |
| __config | 909 | 909 | 0 |
| __undef_macros | 332 | 332 | 0 |
| coretext | 219 | 1935 | 118 |
| clang | 126 | 199 | 0 |
| libpcap | 117 | 229 | 10 |
| glib | 108 | 837 | 50 |
| llvm | 98 | 163 | 0 |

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
