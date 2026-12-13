# ARCHITECTURAL_BRIEF: runtime
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/dotnet/runtime.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 41325 analyzed artifact(s), 8202834 LOC.
- **Load-bearing artifact:** `src/libraries/System.Runtime/ref/System.Runtime.cs` -- 7407 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/coreclr/vm/common.h` -- pulls in 104 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/tests/JIT/Regression/JitBlue/DevDiv_255294/DevDiv_255294.cs` at magnitude 190922.02 (structural weight, not risk).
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
| Total Artifacts | 57632 |
| Analyzed Artifacts (Scanned) | 41325 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 16307 |
| Total LOC | 8202834 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.7% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5264 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3218 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1375 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 31677 | 6259329 | 76.7% |
| CPP | 3166 | 1257600 | 7.7% |
| C | 1893 | 522327 | 4.6% |
| XML | 1404 | 1994 | 3.4% |
| PLAINTEXT | 848 | 5 | 2.1% |
| MARKDOWN | 793 | 0 | 1.9% |
| ASSEMBLY | 299 | 37658 | 0.7% |
| YAML | 298 | 19028 | 0.7% |
| SHELL | 195 | 19447 | 0.5% |
| TYPESCRIPT | 182 | 28575 | 0.4% |
| JSON | 174 | 6372 | 0.4% |
| POWERSHELL | 67 | 5417 | 0.2% |
| PYTHON | 59 | 14936 | 0.1% |
| MAKEFILE | 58 | 4437 | 0.1% |
| BATCH | 52 | 2475 | 0.1% |
| JAVASCRIPT | 49 | 3539 | 0.1% |
| HTML | 24 | 598 | 0.1% |
| OBJECTIVE-C | 23 | 3013 | 0.1% |
| M4 | 19 | 876 | 0.0% |
| FSHARP | 13 | 1870 | 0.0% |
| DOCKERFILE | 9 | 225 | 0.0% |
| SWIFT | 9 | 9582 | 0.0% |
| PERL | 5 | 905 | 0.0% |
| JAVA | 5 | 345 | 0.0% |
| CSV | 2 | 496 | 0.0% |
| YACC | 1 | 1782 | 0.0% |
| CSS | 1 | 3 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 7 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 37636 |
| utf-8 | bom | 3652 |
| utf-16-le | bom | 23 |
| cp1252 | cp1252-fallback | 6 |
| unknown | unknown | 5 |
| latin-1 | latin-1-fallback | 1 |
| utf-16-be | utf-16-heuristic | 1 |
| utf-16-le | utf-16-heuristic | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** State Mutators Files 18%, Declarative / Non-Code 17%, Encapsulated Accessors Files 14%, Data / Markup / Trivial 12%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 39675 | 96.0% |
| Unknown | 5 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1636 | 4.0% |
| Static: Minified & Vendor Opaque Mass | 9 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 16307*

**Composition by Extension & Reason:**
- `.csproj`: 5707x Unsupported Format (.csproj), 103x Excluded (ignored directory: coverage), 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.il`: 3384x Unsupported Format (.il), 219x Excluded: Neighborhood Micro-Mass Limit Exceeded, 164x Excluded (ignored directory: coverage)
- `.ilproj`: 2748x Unsupported Format (.ilproj), 115x Excluded (ignored directory: coverage), 5x Excluded (ignored directory: Coverage)
- `.props`: 314x Unsupported Format (.props), 21x Excluded (Unsupported Extension: '.props'), 21x Excluded (ignored directory: build)
- `.cs`: 238x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 68x Excluded (ignored directory: coverage), 9x Excluded (ignored directory: Coverage)
- `.xml`: 177x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 81x Excluded (ignored directory: out), 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.targets`: 154x Unsupported Format (.targets), 58x Excluded (Unsupported Extension: '.targets'), 21x Excluded (ignored directory: build)
- `.slnx`: 236x Unsupported Format (.slnx)
- `.h`: 146x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 67x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 1569 LOC)
- `.resx`: 223x Unsupported Format (.resx)
- `.template`: 174x Unsupported Format (.template), 3x Excluded (Unsupported Extension: '.template')
- `.cpp`: 139x Excluded (ignored directory: debug), 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 9362 LOC)
- `no_extension`: 73x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 72x Unsupported Format (.undeterminable), 2x Excluded (Unsupported Extension: '.globalconfig')
- `.proj`: 104x Unsupported Format (.proj), 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Excluded (Unsupported Extension: '.proj')
- `.c`: 124x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: debug), 1x Excluded (Embedded Array/Matrix Payload: 65534 commas in 1849 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 19.0 | 7.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 33.4 | 47.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 18.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 7.8 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 19.4 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 74.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 90833 | 10537 | 4 | `src/libraries/System.Private.CoreLib/src/System/Reflection/Emit/OpCodes.cs` |
| cleanup | 13750 | 3959 | 0 | `src/libraries/System.Private.Xml.Linq/tests/xNodeBuilder/CommonTests.cs` |
| guards | 575038 | 27852 | 27 | `src/tests/JIT/Directed/nullabletypes/isinstvaluetype.cs` |
| danger | 143081 | 11369 | 4 | `src/libraries/System.Runtime.Intrinsics/ref/System.Runtime.Intrinsics.cs` |
| concurrency | 91789 | 4516 | 1 | `src/libraries/System.Net.Http/tests/FunctionalTests/HttpClientHandlerTest.Http2.cs` |
| connectivity | 656665 | 34304 | 26 | `src/tests/JIT/Regression/CLR-x86-JIT/V2.0-Beta2/b399444/Repro.cs` |
| io | 15152 | 2333 | 0 | `src/coreclr/scripts/superpmi.py` |
| crypto | 6 | 6 | 0 | `.github/skills/ci-pipeline-monitor/scripts/fetch_helix_logs.py` |
| ipc | 1032 | 260 | 0 | `src/native/libs/System.Native/pal_networking.c` |
| time | 20892 | 2000 | 0 | `src/tests/JIT/Methodical/tailcall/widen.cs` |
| serialization | 2663 | 314 | 0 | `src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/Value.ReadTests.cs` |
| regex | 1064 | 247 | 0 | `src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/Regex.Match.Tests.cs` |
| events | 126527 | 4676 | 1 | `src/tests/JIT/Directed/cmov/Double_And_Op.cs` |
| tests | 325137 | 11171 | 12 | `src/libraries/System.Runtime/tests/System.Runtime.Tests/System/IntPtrTests.GenericMath.cs` |
| docs | 363286 | 8110 | 9 | `src/libraries/System.Private.CoreLib/src/System/Runtime/Intrinsics/Arm/AdvSimd.cs` |
| debt | 106252 | 7951 | 3 | `src/tests/JIT/jit64/opt/cse/HugeArray1.cs` |
| mutation | 2271756 | 31546 | 90 | `src/tests/JIT/Regression/CLR-x86-JIT/V2.0-Beta2/b399444/Repro.cs` |
| dead_code | 194841 | 25955 | 10 | `src/libraries/System.Numerics.Vectors/tests/GenericVectorTests.cs` |
| credential | 3113 | 303 | 0 | `src/libraries/System.IO.Hashing/tests/XxHash3Tests.cs` |
| threat | 1500 | 202 | 0 | `src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/RegexPcreTests.cs` |
| ml_ai | 23209 | 2150 | 0 | `src/libraries/System.Runtime.Numerics/tests/ComplexTests.GenericMath.cs` |
| ui | 300 | 77 | 0 | `src/libraries/System.ObjectModel/tests/ObservableCollection/ObservableCollection_MethodsTest.cs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/coreclr/scripts/superpmi.py` (Hits: 178)
- `src/libraries/System.IO.Packaging/tests/Tests.cs` (Hits: 168)
- `src/libraries/System.Net.Http/tests/FunctionalTests/SocketsHttpHandlerTest.cs` (Hits: 158)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **System.Runtime.cs** (`src/libraries/System.Runtime/ref/System.Runtime.cs`) — 7407 inbound connections
2. **Assert.cs** (`src/libraries/Fuzzing/DotnetFuzzing/Assert.cs`) — 6195 inbound connections
3. **Debug.cs** (`src/coreclr/nativeaot/Runtime.Base/src/System/Diagnostics/Debug.cs`) — 4334 inbound connections
4. **System.Console.cs** (`src/libraries/System.Console/ref/System.Console.cs`) — 3697 inbound connections
5. **Assert.cs** (`src/tests/Common/Assert.cs`) — 2555 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **common.h** (`src/coreclr/vm/common.h`) — 104 outbound dependencies
2. **mini-runtime.c** (`src/mono/mono/mini/mini-runtime.c`) — 74 outbound dependencies
3. **icall.c** (`src/mono/mono/metadata/icall.c`) — 68 outbound dependencies
4. **ceemain.cpp** (`src/coreclr/vm/ceemain.cpp`) — 65 outbound dependencies
5. **debugger-agent.c** (`src/mono/mono/component/debugger-agent.c`) — 62 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `func` **(Many-Argument Workhorses)** (@ `src/tests/JIT/jit64/regress/vsw/524070/test2.cs`) -> Impact: **12877.0** | LOC: 10505
- `mono_method_to_ir` **(Many-Argument Workhorses)** (@ `src/mono/mono/mini/method-to-ir.c`) -> Impact: **5106.6** | LOC: 6072
  * *Intent:* * @end_bblock: if not NULL, the ending basic block, used during inlining. * @return_var: if not NULL, the place where the return value is stored, used...
- `process_bb` **(Many-Argument Workhorses)** (@ `src/mono/mono/mini/mini-llvm.c`) -> Impact: **4300.1** | LOC: 6848
- `TestEntryPoint` **(Compute Cores)** (@ `src/tests/JIT/Regression/CLR-x86-JIT/V1-M12-Beta2/b71005/b71005.cs`) -> Impact: **3461.1** | LOC: 1162
- `TestEntryPoint` **(Compute Cores)** (@ `src/tests/JIT/opt/virtualstubdispatch/bigvtbl/bigvtbl.cs`) -> Impact: **3177.9** | LOC: 3039
- `Compiler::impSpecialIntrinsic` **(Many-Argument Workhorses)** (@ `src/coreclr/jit/hwintrinsicxarch.cpp`) -> Impact: **3124.8** | LOC: 4359
  * *Intent:* // mustExpand -- true if the intrinsic must return a GenTree*; otherwise, false // // Return Value: // the expanded intrinsic. // // Assumptions: // F...
- `Test` **(Many-Argument Workhorses)** (@ `src/tests/JIT/Regression/JitBlue/GitHub_17777/GitHub_17777.cs`) -> Impact: **2890.5** | LOC: 249
- `HugeMethod` **(Compute Cores)** (@ `src/tests/JIT/Regression/JitBlue/DevDiv_255294/DevDiv_255294.cs`) -> Impact: **2625.2** | LOC: 2503
- `generate_code` **(Many-Argument Workhorses)** (@ `src/mono/mono/mini/interp/transform.c`) -> Impact: **2441.8** | LOC: 3619
- `InterpExecMethod` **(Many-Argument Workhorses)** (@ `src/coreclr/vm/interpexec.cpp`) -> Impact: **2196.7** | LOC: 3372

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/tests/JIT/Directed/cmov` | 16 | 805321.7 | 95.51% | 0.0% |
| `src/coreclr/jit` | 290 | 331405.9 | 32.4% | 31.26% |
| `src/tests/JIT/Regression/JitBlue/DevDiv_255294` | 1 | 190922.02 | 96.89% | 0.0% |
| `src/coreclr/vm` | 513 | 183757.94 | 20.95% | 34.15% |
| `src/mono/mono/mini` | 158 | 175246.56 | 45.88% | 47.09% |
| `src/tests/JIT/Regression/VS-ia64-JIT/V1.2-M01/b10827` | 1 | 104280.16 | 97.01% | 0.0% |
| `src/mono/mono/metadata` | 162 | 78625.16 | 25.39% | 37.26% |
| `src/libraries/System.Private.CoreLib/src/System` | 276 | 76663.33 | 22.51% | 28.16% |
| `src/tests/JIT/Regression/CLR-x86-JIT/V2.0-Beta2/b399444` | 1 | 66865.72 | 5.22% | 0.0% |
| `src/tests/JIT/jit64/opt/cse` | 33 | 59888.5 | 75.43% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/coreclr/gc/sample/gcenv.ee.cpp` -> **100.0%** Exposure
- `src/coreclr/gc/vxsort/machine_traits.avx2.h` -> **100.0%** Exposure
- `src/coreclr/gc/vxsort/machine_traits.avx512.h` -> **100.0%** Exposure
- `src/coreclr/inc/gcinfotypes.h` -> **100.0%** Exposure
- `src/coreclr/minipal/Windows/dn-u16.cpp` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `eng/pipelines/common/templates/pipeline-with-resources.yml` -> **100.0%** Exposure
- `eng/build.sh` -> **100.0%** Exposure
- `eng/common/SetupNugetSources.sh` -> **100.0%** Exposure
- `eng/common/build.sh` -> **100.0%** Exposure
- `eng/common/cibuild.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/libraries/System.Runtime/ref/System.Runtime.cs` -> **881** Orphaned Functions | **1962** Duplicates
- `src/libraries/System.Runtime.Intrinsics/ref/System.Runtime.Intrinsics.cs` -> **264** Orphaned Functions | **1929** Duplicates
- `src/libraries/System.Security.Cryptography/ref/System.Security.Cryptography.cs` -> **201** Orphaned Functions | **1033** Duplicates
- `src/libraries/System.Numerics.Vectors/tests/GenericVectorTests.cs` -> **1199** Orphaned Functions | **0** Duplicates
- `src/tests/JIT/opt/Vectorization/UnrollEqualsStartsWith_Tests.cs` -> **0** Orphaned Functions | **924** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/libraries/Common/tests/System/Security/Cryptography/AlgorithmImplementations/DSA/DSAKeyPemTests.cs` -> **100.0%** Exposure
- `src/libraries/Common/tests/System/Security/Cryptography/AlgorithmImplementations/EC/ECKeyPemTests.cs` -> **100.0%** Exposure
- `src/libraries/Common/tests/System/Security/Cryptography/AlgorithmImplementations/RSA/RSAKeyPemTests.cs` -> **100.0%** Exposure
- `src/libraries/Common/tests/System/Security/Cryptography/X509Certificates/MLKemCertTests.cs` -> **100.0%** Exposure
- `src/libraries/System.Security.Cryptography/tests/AsymmetricAlgorithmTests.cs` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `168` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `122929` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/tests/JIT/Regression/JitBlue/DevDiv_255294/DevDiv_255294.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.846)
- **Top Global Matches:** file_cluster_3: 10.846, file_cluster_8: 22.347, file_cluster_6: 34.603
- **Magnitude:** 190922.02 | **LOC:** 62379 | **CtrlFlow:** 100.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.01; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.8%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HugeMethod` **(Compute Cores)** (Impact: 2625.2)
  * `TestEntryPoint` **(Annotated & Test Methods)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62348 instances
* *State Mutation (weighted view):* 187045
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62348`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 62349`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` System, System.Runtime.CompilerServices, TestLibrary, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Regression/VS-ia64-JIT/V1.2-M01/b10827/MT_DEATH.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 11.365)
- **Top Global Matches:** file_cluster_1: 11.365, file_cluster_3: 48.375, file_cluster_8: 69.905
- **Magnitude:** 104280.16 | **LOC:** 20866 | **CtrlFlow:** 185.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.9%), Complexity Load (formerly Cognitive Load) (97.0%), Concurrency Surface (formerly Concurrency) (12.7%), Connectivity (formerly Api Exposure) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 83.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 21205 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 65459
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27685`, Structural Keywords (return/def/void/export) `structural_boundaries: 473`, Calls & Signatures With Arguments `args: 466`, Function Declarations `func_start: 466`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23049`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, System.Threading, TestLibrary, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Bool_And_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 11.38)
- **Top Global Matches:** file_cluster_1: 11.38, file_cluster_3: 48.377, file_cluster_8: 69.906
- **Magnitude:** 103271.26 | **LOC:** 20789 | **CtrlFlow:** 185.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.8%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 83.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20741 instances
* *State Mutation (weighted view):* 64524
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27650`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23042`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Bool_Or_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 11.38)
- **Top Global Matches:** file_cluster_1: 11.38, file_cluster_3: 48.377, file_cluster_8: 69.906
- **Magnitude:** 103271.26 | **LOC:** 20788 | **CtrlFlow:** 185.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.8%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 83.2)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 83.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20741 instances
* *State Mutation (weighted view):* 64524
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27650`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23042`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Bool_Xor_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 9.675)
- **Top Global Matches:** file_cluster_1: 9.675, file_cluster_3: 47.996, file_cluster_8: 69.636
- **Magnitude:** 94055.26 | **LOC:** 20788 | **CtrlFlow:** 139.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.8%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 63.2)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 63.2)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 63.2)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 63.2)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 63.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20741 instances
* *State Mutation (weighted view):* 64524
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27650`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23042`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Regression/CLR-x86-JIT/V2.0-Beta2/b399444/Repro.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.924)
- **Top Global Matches:** file_cluster_2: 7.924, file_cluster_16: 8.515, file_cluster_13: 8.802
- **Magnitude:** 66865.72 | **LOC:** 65618 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Complexity Load (formerly Cognitive Load) (5.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestEntryPoint` **(Annotated & Test Methods)** (Impact: 3.6)
  * `TestManyFieldsPlusTwo` **(Defensive Guards)** (Impact: 2.0)
  * `TestManyFields` **(Defensive Guards)** (Impact: 1.6)
  * `TestLdManyFields` **(Encapsulated Accessors)** (Impact: 1.2)
  * `TestLdManyFieldsPlusTwo` **(Encapsulated Accessors)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 65544`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` System, System.Reflection, System.Runtime.CompilerServices, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Int_And_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 57086.02 | **LOC:** 22171 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10721 instances
* *State Mutation (weighted view):* 36651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Int_Or_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 57086.02 | **LOC:** 22171 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Complexity Load (formerly Cognitive Load) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10721 instances
* *State Mutation (weighted view):* 36651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Double_And_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 56969.52 | **LOC:** 22171 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10662 instances
* *State Mutation (weighted view):* 36533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Double_Or_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 56969.52 | **LOC:** 22170 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10662 instances
* *State Mutation (weighted view):* 36533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Float_And_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 56927.52 | **LOC:** 22171 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10641 instances
* *State Mutation (weighted view):* 36491
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Float_Or_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_1: 8.463, file_cluster_3: 47.753, file_cluster_8: 69.459
- **Magnitude:** 56927.52 | **LOC:** 22171 | **CtrlFlow:** 86.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (96.9%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_1` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_2` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_3` **(Compute Cores)** (Impact: 43.4)
  * `Sub_Funclet_4` **(Compute Cores)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10641 instances
* *State Mutation (weighted view):* 36491
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Int_Xor_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.77)
- **Top Global Matches:** file_cluster_1: 7.77, file_cluster_3: 47.662, file_cluster_8: 69.391
- **Magnitude:** 47930.02 | **LOC:** 22171 | **CtrlFlow:** 43.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Complexity Load (formerly Cognitive Load) (93.5%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_1` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_2` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_3` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_4` **(I/O & Config Routines)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10751 instances
* *State Mutation (weighted view):* 36711
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Double_Xor_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.77)
- **Top Global Matches:** file_cluster_1: 7.77, file_cluster_3: 47.662, file_cluster_8: 69.391
- **Magnitude:** 47771.52 | **LOC:** 22171 | **CtrlFlow:** 43.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Complexity Load (formerly Cognitive Load) (93.5%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_1` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_2` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_3` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_4` **(I/O & Config Routines)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10671 instances
* *State Mutation (weighted view):* 36551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/Directed/cmov/Float_Xor_Op.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.77)
- **Top Global Matches:** file_cluster_1: 7.77, file_cluster_3: 47.662, file_cluster_8: 69.391
- **Magnitude:** 47753.52 | **LOC:** 22171 | **CtrlFlow:** 43.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Complexity Load (formerly Cognitive Load) (93.5%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sub_Funclet_0` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_1` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_2` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_3` **(I/O & Config Routines)** (Impact: 23.4)
  * `Sub_Funclet_4` **(I/O & Config Routines)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10662 instances
* *State Mutation (weighted view):* 36533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9218`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 465`, Function Declarations `func_start: 465`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tests/JIT/jit64/opt/cse/HugeArray1.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.999)
- **Top Global Matches:** file_cluster_9: 8.999, file_cluster_16: 9.4, file_cluster_2: 9.621
- **Magnitude:** 44498.22 | **LOC:** 85517 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (72.3%), Connectivity (formerly Api Exposure) (1.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestEntryPoint` **(I/O & Config Routines)** (Impact: 19.5)
  * `return_int` **(Stateful Encapsulated Methods)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10585 instances
* *State Mutation (weighted view):* 43183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10527`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22013`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` System, TestLibrary, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/libraries/System.Runtime.Intrinsics/ref/System.Runtime.Intrinsics.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.139)
- **Top Global Matches:** file_cluster_0: 9.139, file_cluster_13: 10.641, file_cluster_2: 12.476
- **Magnitude:** 30298.0 | **LOC:** 13502 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **279** in-repo importer(s); it depends on **1**; blast radius 1.457; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Create` **(Generic / Templated Code)** (Impact: 8.2)
  * `Create` **(Generic / Templated Code)** (Impact: 8.1)
  * `Create` **(Generic / Templated Code)** (Impact: 5.8)
  * `Create` **(Generic / Templated Code)** (Impact: 5.8)
  * `Create` **(Generic / Templated Code)** (Impact: 5.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 10620`, Function Declarations `func_start: 10584`, Class / Struct Declarations `class_start: 109`
* *Risk/State:* State Mutation `state_mutation: 34`, Commented-Out Code `dead_code: 55`, Duplicated Logic `duplicate_logic: 1929`, Unreferenced Definitions `unreferenced_by_name: 264`
* *Architecture:* Public / Exported Surface `api: 10822`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.457
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` System.Diagnostics.CodeAnalysis
  * `Imported By (In-Degree: 279):` (Excluded from Brief to save tokens)

### `src/tests/JIT/opt/virtualstubdispatch/bigvtbl/bigvtbl.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 61.477)
- **Top Global Matches:** file_cluster_4: 61.477, file_cluster_16: 61.912, file_cluster_12: 61.994
- **Magnitude:** 28676.46 | **LOC:** 15056 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 0.018; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (19.5%), Complexity Load (formerly Cognitive Load) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestEntryPoint` **(Compute Cores)** (Impact: 3177.9)
  * `f1` **(Interface Declarations)** (Impact: 1.1)
  * `f2` **(Interface Declarations)** (Impact: 1.1)
  * `f3` **(Interface Declarations)** (Impact: 1.1)
  * `f4` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3025`, Structural Keywords (return/def/void/export) `structural_boundaries: 15029`, Calls & Signatures With Arguments `args: 11997`, Function Declarations `func_start: 11997`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 12002`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` System, Xunit
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/coreclr/jit/gentree.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.903)
- **Top Global Matches:** file_cluster_6: 7.903, file_cluster_4: 12.757, file_cluster_8: 14.514
- **Magnitude:** 24983.66 | **LOC:** 35405 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 15.8%
- **Blast Radius:** changing it is visible to **100** in-repo importer(s); it depends on **6**; blast radius 0.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Compiler::gtFoldExprHWIntrinsic` **(Many-Argument Workhorses)** (Impact: 819.7)
  * `Compiler::gtSetEvalOrder` **(Many-Argument Workhorses)** (Impact: 652.7)
    * *Intent:* * * Given a tree, figure out the order in which its sub-operands should be * evaluated. If the secon...
  * `GenTreeHWIntrinsic::GetHWIntrinsicIdForBinOp` **(Many-Argument Workhorses)** (Impact: 573.7)
    * *Intent:* // GetHWIntrinsicIdForBinOp: Returns intrinsic ID based on the oper, base type, and simd size // // ...
  * `Compiler::gtDispTree` **(Many-Argument Workhorses)** (Impact: 558.9)
    * *Intent:* /*****************************************************************************/
  * `Compiler::gtSetMultiOpOrder` **(Many-Argument Workhorses)** (Impact: 524.6)
    * *Intent:* //------------------------------------------------------------------------ // gtSetMultiOpOrder: Cal...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2687 instances
* *State Mutation (weighted view):* 8439
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6675`, Structural Keywords (return/def/void/export) `structural_boundaries: 1625`, Calls & Signatures With Arguments `args: 1631`, Function Declarations `func_start: 534`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 3065`, Commented-Out Code `dead_code: 75`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 431`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1143`, Immutability (const/readonly/final) `immutability_locks: 262`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 67):` gtlist.h, gtstructs.h, handlekinds.h, hwintrinsic.h, jitpch.h, simd.h
  * `Imported By (In-Degree: 100):` (Excluded from Brief to save tokens)

### `src/libraries/System.Runtime/ref/System.Runtime.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 11.671)
- **Top Global Matches:** file_cluster_0: 11.671, file_cluster_13: 13.277, file_cluster_16: 13.977
- **Magnitude:** 24833.68 | **LOC:** 17405 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **7407** in-repo importer(s); blast radius 26.383; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (71.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MulticastDelegate` **(Encapsulated Accessors)** (Impact: 5.3)
  * `MulticastDelegate` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `Deconstruct` **(Generic / Templated Code)** (Impact: 4.9)
  * `Deconstruct` **(Generic / Templated Code)** (Impact: 4.8)
  * `Deconstruct` **(Generic / Templated Code)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Manual Memory Allocation (weighted view):* 355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 1417`, Calls & Signatures With Arguments `args: 8156`, Function Declarations `func_start: 8599`, Class / Struct Declarations `class_start: 886`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 111`, Duplicated Logic `duplicate_logic: 1962`, Unreferenced Definitions `unreferenced_by_name: 881`
* *Architecture:* Public / Exported Surface `api: 9835`, Async & Concurrency `concurrency: 640`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 156`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 421`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.383
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 7407):` (Excluded from Brief to save tokens)

### `src/coreclr/jit/emitarm64sve.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.575)
- **Top Global Matches:** file_cluster_8: 10.575, file_cluster_3: 15.612, file_cluster_6: 22.343
- **Magnitude:** 24042.8 | **LOC:** 20043 | **CtrlFlow:** 45.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 0.013; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitter::getInsSveExecutionCharacteristics` **(Many-Argument Workhorses)** (Impact: 2016.5)
    * *Intent:* //---------------------------------------------------------------------------------------- // getIns...
  * `emitter::emitInsSve_R_R_R_R` **(Many-Argument Workhorses)** (Impact: 1828.7)
    * *Intent:* /***************************************************************************** * * Add a SVE instruc...
  * `emitter::emitInsSve_R_R_R` **(Many-Argument Workhorses)** (Impact: 1713.0)
    * *Intent:* /***************************************************************************** * * Add a SVE instruc...
  * `emitter::emitInsSve_R_R_R_I` **(Many-Argument Workhorses)** (Impact: 1611.7)
    * *Intent:* /***************************************************************************** * * Add a SVE instruc...
  * `emitter::emitOutput_InstrSve` **(Many-Argument Workhorses)** (Impact: 1249.9)
    * *Intent:* /***************************************************************************** * * Append the machin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2242 instances
* *State Mutation (weighted view):* 6929
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7533`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 94`
* *Risk/State:* State Mutation `state_mutation: 2445`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2850`, Immutability (const/readonly/final) `immutability_locks: 167`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 16):` codegen.h, instr.h, instrsarm64sve.h, jitpch.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/tests/JIT/Methodical/fp/exgen/10w5d.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.339)
- **Top Global Matches:** file_cluster_11: 8.339, file_cluster_15: 8.905, file_cluster_2: 9.313
- **Magnitude:** 19120.14 | **LOC:** 36338 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.1%), Complexity Load (formerly Cognitive Load) (51.6%), Connectivity (formerly Api Exposure) (16.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Func_0_3_5_2_4` **(I/O & Config Routines)** (Impact: 22.4)
  * `Func_0_3_2_6_4` **(I/O & Config Routines)** (Impact: 19.1)
  * `Func_0_5_1_1` **(I/O & Config Routines)** (Impact: 17.7)
  * `Func_0_5_5_3` **(I/O & Config Routines)** (Impact: 16.9)
  * `Func_0_5_3_4_4` **(I/O & Config Routines)** (Impact: 16.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 891 instances
* *State Mutation (weighted view):* 6838
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1858`, Structural Keywords (return/def/void/export) `structural_boundaries: 3314`, Calls & Signatures With Arguments `args: 2011`, Function Declarations `func_start: 2239`, Class / Struct Declarations `class_start: 1370`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5056`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6315`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` System, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/coreclr/jit/emitarm64.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.986)
- **Top Global Matches:** file_cluster_8: 8.986, file_cluster_6: 10.796, file_cluster_4: 18.627
- **Magnitude:** 18406.44 | **LOC:** 18013 | **CtrlFlow:** 36.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **8**; blast radius 0.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitter::emitDispInsHelp` **(Many-Argument Workhorses)** (Impact: 1372.8)
    * *Intent:* // // Arguments: // id - The instruction // isNew - Whether the instruction is newly generated (befo...
  * `emitter::getInsExecutionCharacteristics` **(Many-Argument Workhorses)** (Impact: 1255.5)
    * *Intent:* // // Arguments: // id - The current instruction descriptor to be evaluated // // Return Value: // A...
  * `emitter::emitIns_R_R_R` **(Many-Argument Workhorses)** (Impact: 1068.9)
    * *Intent:* /***************************************************************************** * * Add an instructio...
  * `emitter::emitOutputInstr` **(Many-Argument Workhorses)** (Impact: 731.0)
    * *Intent:* /***************************************************************************** * * Append the machin...
  * `emitter::emitIns_R_R` **(Many-Argument Workhorses)** (Impact: 683.3)
    * *Intent:* /***************************************************************************** * * Add an instructio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1984 instances
* *State Mutation (weighted view):* 6241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4631`, Structural Keywords (return/def/void/export) `structural_boundaries: 406`, Calls & Signatures With Arguments `args: 272`, Function Declarations `func_start: 198`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2273`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 194`
* *Architecture:* Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1635`, Immutability (const/readonly/final) `immutability_locks: 112`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 40):` codegen.h, emit.h, emitjmps.h, instr.h, instrs.h, instrsarm64sve.h, jitpch.h, register.h
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/tests/JIT/jit64/regress/vsw/524070/test2.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.397)
- **Top Global Matches:** file_cluster_3: 10.397, file_cluster_8: 22.188, file_cluster_6: 34.548
- **Magnitude:** 17312.28 | **LOC:** 10529 | **CtrlFlow:** 83.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (68.8%), Connectivity (formerly Api Exposure) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func` **(Many-Argument Workhorses)** (Impact: 12877.0)
  * `TestEntryPoint` **(Annotated & Test Methods)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1406 instances
* *State Mutation (weighted view):* 4218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8735`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1406`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/coreclr/jit/emitxarch.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.402)
- **Top Global Matches:** file_cluster_6: 7.402, file_cluster_8: 11.43, file_cluster_4: 14.427
- **Magnitude:** 16352.16 | **LOC:** 21365 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 0.018; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitter::emitDispIns` **(Many-Argument Workhorses)** (Impact: 1436.5)
    * *Intent:* // // Arguments: // id - The instruction // isNew - Whether the instruction is newly generated (befo...
  * `emitter::emitOutputInstr` **(Many-Argument Workhorses)** (Impact: 928.8)
    * *Intent:* /***************************************************************************** * * Append the machin...
  * `emitter::emitOutputAM` **(Many-Argument Workhorses)** (Impact: 744.4)
    * *Intent:* /***************************************************************************** * * Output an instruc...
  * `emitter::getInsExecutionCharacteristics` **(Many-Argument Workhorses)** (Impact: 616.0)
    * *Intent:* // Returns the current instruction execution characteristics // // Arguments: // id - The current in...
  * `emitter::emitOutputSV` **(Many-Argument Workhorses)** (Impact: 386.1)
    * *Intent:* /***************************************************************************** * * Output an instruc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1645 instances
* *State Mutation (weighted view):* 5129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3860`, Structural Keywords (return/def/void/export) `structural_boundaries: 736`, Calls & Signatures With Arguments `args: 462`, Function Declarations `func_start: 298`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 1839`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 254`
* *Architecture:* Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 866`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 123`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 40):` codegen.h, emit.h, emitjmps.h, instr.h, instrs.h, jitpch.h, register.h
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/libraries/System.Resources.Extensions/tests/BinaryFormatTests/Legacy/BinaryFormatterHelpers.cs` (CSHARP) | Magnitude: 54.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Variable Declarations (core_var_decl: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 21), snake_case Names (design_snake_case: 15)
- `src/libraries/System.CodeDom/tests/System/CodeDom/CodeNamespaceTests.cs` (CSHARP) | Magnitude: 55.24 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Test Assertions (test: 40), Variable Declarations (core_var_decl: 28), State Mutation (state_mutation: 22)
- `src/libraries/System.ComponentModel.Composition/src/System/ComponentModel/Composition/Primitives/ContractBasedImportDefinition.cs` (CSHARP) | Magnitude: 68.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 202), Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 18)
- `src/libraries/Common/src/Roslyn/CSharpSyntaxHelper.cs` (CSHARP) | Magnitude: 85.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 19), Calls & Signatures With Arguments (args: 15)
- `src/libraries/System.Runtime.InteropServices/gen/LibraryImportGenerator/Analyzers/AddDisableRuntimeMarshallingAttributeFixer.cs` (CSHARP) | Magnitude: 30.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/libraries/System.Runtime/tests/System.Runtime.Extensions.Tests/System/AppDomainTests.cs` (CSHARP) | Magnitude: 374.62 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 863), Calls & Signatures With Arguments (args: 147), Test Assertions (test: 131), Variable Declarations (core_var_decl: 103)
- `src/tests/JIT/Performance/CodeQuality/SIMD/ConsoleMandel/VectorDoubleStrict.cs` (CSHARP) | Magnitude: 131.96 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Variable Declarations (core_var_decl: 98), snake_case Names (design_snake_case: 94), Explicit Casts & Conversions (explicit_casts: 32)
- `src/tools/ilasm/tests/ILAssembler.Tests/PreprocessedTokenSourceTests.cs` (CSHARP) | Magnitude: 0.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 332), Variable Declarations (core_var_decl: 81), snake_case Names (design_snake_case: 80), Test Assertions (test: 78)
- `src/libraries/System.Reflection.Metadata/tests/Metadata/Ecma335/Encoding/InstructionEncoderTests.cs` (CSHARP) | Magnitude: 76.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 477), Explicit Casts & Conversions (explicit_casts: 113), Test Assertions (test: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 49)
- `src/libraries/System.Security.Cryptography/tests/X509Certificates/CertificateCreation/PrivateKeyAssociationTests.cs` (CSHARP) | Magnitude: 110.36 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 587), Variable Declarations (core_var_decl: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 81), snake_case Names (design_snake_case: 81)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/tests/JIT/Regression/JitBlue/GitHub_20269/GitHub_20269.cs` (CSHARP) | Magnitude: 22.36 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 6), Public / Exported Surface (api: 5)
- `src/native/corehost/ijwhost/i386/bootstrap_thunk.cpp` (CPP) | Magnitude: 19.14 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Pointers & Addressing (pointers: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Function Declarations (func_start: 7)
- `src/tools/illink/test/Mono.Linker.Tests.Cases/Attributes.Debugger/DebuggerTypeProxyAttributeOnAssemblyUsingTarget.cs` (CSHARP) | Magnitude: 0.01 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 6), Decorators, Annotations & Attributes (decorators: 6)
- `src/tests/Regressions/coreclr/GitHub_49982/test49982.cs` (CSHARP) | Magnitude: 12.96 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 4)
- `src/libraries/System.Security.Permissions/src/System/Security/Policy/CodeGroup.cs` (CSHARP) | Magnitude: 46.7 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Public / Exported Surface (api: 21), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/native/external/libunwind/include/tdep-s390x/libunwind_i.h` (CPP) | Magnitude: 0.05 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 107), Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Preprocessor Directives & Macros (macros: 27)
- `src/libraries/System.Runtime/tests/System.Dynamic.Runtime.Tests/Dynamic.Context/Conformance.dynamic.context.property.autoproperty.regclass.cs` (CSHARP) | Magnitude: 473.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 981), Structural Keywords (return/def/void/export) (structural_boundaries: 145), Public / Exported Surface (api: 142), Variable Declarations (core_var_decl: 122)
- `src/mono/mono/utils/mono-threads-windows.c` (C) | Magnitude: 297.28 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 222), Pointers & Addressing (pointers: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Calls & Signatures With Arguments (args: 58)
- `src/native/public/mono/metadata/details/metadata-functions.h` (CPP) | Magnitude: 16.8 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 117), Calls & Signatures With Arguments (args: 75), Immutability (const/readonly/final) (immutability_locks: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `src/mono/browser/runtime/loader/logging.ts` (TYPESCRIPT) | Magnitude: 157.76 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Branches & Conditionals (branch: 30), Variable Declarations (core_var_decl: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/libraries/System.Security.Cryptography.Csp/tests/RSACryptoServiceProviderProvider.cs` (CSHARP) | Magnitude: 14.08 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 8)
- `src/libraries/System.Text.Encodings.Web/src/System/Text/Encodings/Web/ThrowHelper.cs` (CSHARP) | Magnitude: 9.92 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Private Scope (private/static/_name) (encapsulation: 5), Public / Exported Surface (api: 4)
- `src/libraries/Microsoft.Extensions.Logging/tests/Common/LoggerProviderConfigurationTests.cs` (CSHARP) | Magnitude: 20.88 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 16), Test Assertions (test: 12)
- `src/tests/JIT/Directed/StructPromote/Unsafe/ReadStructAsAnotherType.cs` (CSHARP) | Magnitude: 23.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Public / Exported Surface (api: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 9)
- `src/tests/JIT/Regression/CLR-x86-EJIT/V1-M09.5-PDC/b14426/b14426.cs` (CSHARP) | Magnitude: 49.46 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Variable Declarations (core_var_decl: 11), Branches & Conditionals (branch: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/libraries/System.Runtime/tests/System.Dynamic.Runtime.Tests/Dynamic.OverloadResolution/Conformance.dynamic.overloadResolution.Operators.basic.cs` (CSHARP) | Magnitude: 837.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1353), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 265), Variable Declarations (core_var_decl: 244), snake_case Names (design_snake_case: 244)
- `src/coreclr/nativeaot/Bootstrap/stdcppshim.cpp` (CPP) | Magnitude: 11.42 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 9), Pointers & Addressing (pointers: 8), Calls & Signatures With Arguments (args: 6)
- `src/tests/runtesttilstable.sh` (SHELL) | Magnitude: 66.82 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Print / Console Output (debug_prints: 31), Variable Declarations (core_var_decl: 21)
- `src/native/public/mono/metadata/details/mono-private-unstable-functions.h` (CPP) | Magnitude: 15.2 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 12), Calls & Signatures With Arguments (args: 7), Immutability (const/readonly/final) (immutability_locks: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `src/mono/browser/runtime/memory.ts` (TYPESCRIPT) | Magnitude: 324.2 | Delta: **0.176** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Structural Keywords (return/def/void/export) (structural_boundaries: 164), Calls & Signatures With Arguments (args: 83), Function Declarations (func_start: 72)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/libraries/System.Net.Http/src/System/Net/Http/Headers/HttpHeaderValueCollection.cs` (CSHARP) | Magnitude: 95.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Branches & Conditionals (branch: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Defensive Checks (assert/try/guards) (safety: 19)
- `src/coreclr/tools/Common/TypeSystem/Ecma/CachingMetadataStringDecoder.cs` (CSHARP) | Magnitude: 0.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 25)
- `src/coreclr/tools/aot/ILCompiler.Compiler/Compiler/DependencyAnalysis/GCStaticsNode.cs` (CSHARP) | Magnitude: 0.07 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Variable Declarations (core_var_decl: 18), Calls & Signatures With Arguments (args: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `src/libraries/Common/tests/TestUtilities/System/ThreadCultureChange.cs` (CSHARP) | Magnitude: 31.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 6), Public / Exported Surface (api: 5), Calls & Signatures With Arguments (args: 4)
- `src/tools/illink/src/linker/Linker.Dataflow/MethodReturnValue.cs` (CSHARP) | Magnitude: 0.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 9), Public / Exported Surface (api: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/libraries/System.Security.Cryptography/src/System/Security/Cryptography/X25519DiffieHellmanImplementation.Windows.cs` (CSHARP) | Magnitude: 162.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), Variable Declarations (core_var_decl: 54), Branches & Conditionals (branch: 34), snake_case Names (design_snake_case: 29)
- `src/libraries/System.Collections.NonGeneric/ref/System.Collections.NonGeneric.cs` (CSHARP) | Magnitude: 257.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Function Declarations (func_start: 106), Public / Exported Surface (api: 102), Calls & Signatures With Arguments (args: 94)
- `src/libraries/System.IO.FileSystem.AccessControl/src/System/Security/AccessControl/FileSecurity.cs` (CSHARP) | Magnitude: 9.4 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `src/libraries/System.Private.CoreLib/src/System/Text/CodePageDataItem.cs` (CSHARP) | Magnitude: 17.94 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Public / Exported Surface (api: 8), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `src/libraries/System.Private.Xml/src/System/Xml/Schema/XmlSchemaAnnotation.cs` (CSHARP) | Magnitude: 11.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 6), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/libraries/System.Private.CoreLib/src/System/Reflection/MethodInfo.Internal.cs` (CSHARP) | Magnitude: 15.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2)
- `src/native/external/brotli/c/enc/cluster_inc.h` (CPP) | Magnitude: 0.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 249), State Mutation (state_mutation: 94), Pointers & Addressing (pointers: 74), Branches & Conditionals (branch: 52)
- `src/tests/tracing/eventpipe/randomizedallocationsampling/manual/Allocate/AllocateDifferentTypes.cs` (CSHARP) | Magnitude: 27.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6)
- `src/native/managed/cdac/Microsoft.Diagnostics.DataContractReader.Abstractions/Contracts/IConditionalWeakTable.cs` (CSHARP) | Magnitude: 4.2 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 2), Public / Exported Surface (api: 2), Space Indentation (indent_spaces: 2)
- `src/libraries/System.Private.CoreLib/src/System/Diagnostics/CodeAnalysis/ExperimentalAttribute.cs` (CSHARP) | Magnitude: 7.2 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 33), Space Indentation (indent_spaces: 24), Bitwise Operations (bitwise_ops: 11), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/libraries/System.Private.CoreLib/src/System/Globalization/GlobalizationExtensions.cs` (CSHARP) | Magnitude: 8.38 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `src/coreclr/nativeaot/Runtime/yieldprocessornormalized.cpp` (CPP) | Magnitude: 15.32 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 16)
- `src/libraries/Common/tests/System/IO/Compression/FileData.cs` (CSHARP) | Magnitude: 174.14 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), State Mutation (state_mutation: 152), Variable Declarations (core_var_decl: 152), Time & Date Logic (time_date_logic: 151)
- `src/native/external/libunwind/src/coredump/_UCD_lib.h` (C) | Magnitude: 0.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 29), Preprocessor Directives & Macros (macros: 2), Defensive Checks (assert/try/guards) (safety: 1), Event Channels (emit/subscribe/poll) (events: 1)
- `src/libraries/System.Private.CoreLib/src/System/Runtime/InteropServices/CreateObjectFlags.cs` (CSHARP) | Magnitude: 16.28 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 19), Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 5), PascalCase Names (design_pascal_case: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_3
- `src/libraries/System.Private.CoreLib/src/System/Runtime/Intrinsics/Scalar.cs` (CSHARP) | Magnitude: 1408.34 | Delta: **0.452** (centroid distance) | Secondary Pull: `file_cluster_1`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1798), Branches & Conditionals (branch: 712), Structural Keywords (return/def/void/export) (structural_boundaries: 362), Pointers & Addressing (pointers: 186)
- `src/libraries/System.Net.Http/src/System/Net/Http/SocketsHttpHandler/WinInetProxyHelper.cs` (CSHARP) | Magnitude: 157.66 | Delta: **1.835** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Branches & Conditionals (branch: 31), Variable Declarations (core_var_decl: 30), State Mutation (state_mutation: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/tests/JIT/Directed/Convert/value_numbering_checked_casts_of_constants_int.cs` (CSHARP) | Magnitude: 3882.2 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5900), Branches & Conditionals (branch: 760), Defensive Checks (assert/try/guards) (safety: 680), State Mutation (state_mutation: 680)
- `src/libraries/System.Private.Xml/src/System/Xml/Serialization/XmlReflectionImporter.cs` (CSHARP) | Magnitude: 2794.0 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2078), Branches & Conditionals (branch: 520), State Mutation (state_mutation: 385), Variable Declarations (core_var_decl: 348)
- `src/coreclr/md/inc/metamodel.h` (CPP) | Magnitude: 1016.62 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1416), Pointers & Addressing (pointers: 326), Calls & Signatures With Arguments (args: 259), Branches & Conditionals (branch: 201)
- `src/libraries/System.Formats.Tar/tests/TarEntry/TarEntry.Conversion.Tests.Base.cs` (CSHARP) | Magnitude: 167.98 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Variable Declarations (core_var_decl: 38), camelCase Names (design_camel_case: 34), Branches & Conditionals (branch: 31)
- `src/tests/JIT/SIMD/ShiftOperations.cs` (CSHARP) | Magnitude: 194.4 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 255), Variable Declarations (core_var_decl: 84), camelCase Names (design_camel_case: 71), Branches & Conditionals (branch: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/libraries/System.Security.Cryptography/src/System/Security/Cryptography/Pbkdf2Implementation.Windows.cs` (CSHARP) | Magnitude: 112.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Variable Declarations (core_var_decl: 29), State Mutation (state_mutation: 24), Branches & Conditionals (branch: 23)
- `src/libraries/System.Runtime.InteropServices/src/System/Runtime/InteropServices/ComAwareEventInfo.cs` (CSHARP) | Magnitude: 65.6 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Calls & Signatures With Arguments (args: 18), Public / Exported Surface (api: 18), Variable Declarations (core_var_decl: 16)
- `src/libraries/System.Runtime/tests/System.Dynamic.Runtime.Tests/Dynamic.Declarations/Conformance.dynamic.declarations.returnType.methods.cs` (CSHARP) | Magnitude: 91.24 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Public / Exported Surface (api: 33), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 25)
- `src/libraries/Common/src/System/Security/Cryptography/CngHelpers.cs` (CSHARP) | Magnitude: 163.28 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 270), Variable Declarations (core_var_decl: 47), camelCase Names (design_camel_case: 31), State Mutation (state_mutation: 28)
- `src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/JsonElementTests.cs` (CSHARP) | Magnitude: 109.98 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Decorators, Annotations & Attributes (decorators: 115), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/tools/illink/src/linker/Linker/UnconditionalSuppressMessageAttributeState.cs` (CSHARP) | Magnitude: 0.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 284), Branches & Conditionals (branch: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 77), State Mutation (state_mutation: 38)
- `src/libraries/System.Net.NetworkInformation/src/System/Net/NetworkInformation/NetworkAddressChange.Windows.cs` (CSHARP) | Magnitude: 163.84 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 269), Branches & Conditionals (branch: 36), Variable Declarations (core_var_decl: 31), State Mutation (state_mutation: 21)
- `src/mono/wasm/host/DevServer/WebAssemblyNetDebugProxyAppBuilderExtensions.cs` (CSHARP) | Magnitude: 378.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 412), Structural Keywords (return/def/void/export) (structural_boundaries: 117), Variable Declarations (core_var_decl: 84), Branches & Conditionals (branch: 66)
- `src/mono/browser/debugger/BrowserDebugProxy/JObjectValueCreator.cs` (CSHARP) | Magnitude: 747.7 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 472), Variable Declarations (core_var_decl: 130), Branches & Conditionals (branch: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 89)
- `src/libraries/System.Net.Security/src/System/Net/Security/SslSessionsCache.cs` (CSHARP) | Magnitude: 213.62 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Variable Declarations (core_var_decl: 27), Branches & Conditionals (branch: 25), State Mutation (state_mutation: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/libraries/Microsoft.Extensions.Options/tests/SourceGenerationTests/TestClasses/NoNamespace.cs` (CSHARP) | Magnitude: 25.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 10), Decorators, Annotations & Attributes (decorators: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `src/libraries/System.Runtime/tests/System.Dynamic.Runtime.Tests/Dynamic.Variance/Conformance.dynamic.Variance.decl.cs` (CSHARP) | Magnitude: 194.76 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 465), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 70)
- `src/mono/browser/runtime/queue.ts` (TYPESCRIPT) | Magnitude: 35.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `src/native/libs/System.Runtime.InteropServices.JavaScript.Native/interop/queue.ts` (TYPESCRIPT) | Magnitude: 35.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `src/coreclr/hosts/coreshim/ComActivation.cpp` (CPP) | Magnitude: 13.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Pointers & Addressing (pointers: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `src/libraries/Microsoft.Extensions.DependencyModel/src/DependencyContextJsonReader.cs` (CSHARP) | Magnitude: 700.92 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 750), Branches & Conditionals (branch: 172), Variable Declarations (core_var_decl: 154), State Mutation (state_mutation: 103)
- `src/libraries/System.Private.CoreLib/src/System/SpanHelpers.Byte.cs` (CSHARP) | Magnitude: 1450.96 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1057), State Mutation (state_mutation: 316), Branches & Conditionals (branch: 239), Variable Declarations (core_var_decl: 205)
- `src/libraries/System.Private.CoreLib/src/System/Environment.iOS.cs` (CSHARP) | Magnitude: 82.66 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Branches & Conditionals (branch: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 7)
- `src/libraries/System.Net.Http/src/System/Net/Http/SocketsHttpHandler/HttpWindowsProxy.cs` (CSHARP) | Magnitude: 220.82 | Delta: **0.241** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 257), Branches & Conditionals (branch: 60), Variable Declarations (core_var_decl: 32), State Mutation (state_mutation: 28)
- `src/libraries/System.Private.CoreLib/src/System/Environment.GetFolderPathCore.Unix.cs` (CSHARP) | Magnitude: 167.98 | Delta: **0.318** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Branches & Conditionals (branch: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/libraries/System.Security.Cryptography.Pkcs/src/Internal/Cryptography/Pal/Windows/DecryptorPalWindows.Decrypt.cs` (CSHARP) | Magnitude: 168.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), State Mutation (state_mutation: 36), Variable Declarations (core_var_decl: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `src/tests/GC/Features/HeapExpansion/bestfit-threaded.cs` (CSHARP) | Magnitude: 106.36 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 27), Branches & Conditionals (branch: 26)
- `src/coreclr/nativeaot/System.Private.TypeLoader/src/Internal/Reflection/Execution/AssemblyBinderImplementation.cs` (CSHARP) | Magnitude: 100.72 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 25), Variable Declarations (core_var_decl: 15)
- `src/tests/JIT/HardwareIntrinsics/X86_Avx512/Avx512F/EmbeddedRounding.Single.cs` (CSHARP) | Magnitude: 247.58 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 685), Variable Declarations (core_var_decl: 127), Print / Console Output (debug_prints: 117), Branches & Conditionals (branch: 82)
- `src/tests/JIT/Generics/MemberAccess/interface_struct01.cs` (CSHARP) | Magnitude: 65.6 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/native/managed/cdac/Microsoft.Diagnostics.DataContractReader.Legacy/SOSDacImpl.cs` -> Churn: **89.82%** | Cog Load: 39.3401% | Debt: 68.4428%
- `src/coreclr/jit/codegenwasm.cpp` -> Churn: **87.5%** | Cog Load: 76.6518% | Debt: 92.0172%
- `src/coreclr/jit/gentree.cpp` -> Churn: **83.6%** | Cog Load: 92.3615% | Debt: 54.8137%
- `src/native/managed/cdac/Microsoft.Diagnostics.DataContractReader.Legacy/Dbi/DacDbiImpl.cs` -> Churn: **83.6%** | Cog Load: 34.0071% | Debt: 99.8128%
- `src/coreclr/jit/lower.cpp` -> Churn: **80.66%** | Cog Load: 37.4461% | Debt: 56.9001%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/coreclr/jit/emitarm64sve.cpp` -> **Yat Long Poon** (100.0% isolated ownership) | Magnitude: 24042.8
- `src/mono/mono/component/debugger-agent.c` -> **Thays Grazia** (100.0% isolated ownership) | Magnitude: 9887.5
- `src/coreclr/gc/plan_phase.cpp` -> **Jan Vorlicek** (100.0% isolated ownership) | Magnitude: 7747.02
- `src/coreclr/jit/emitarm.cpp` -> **Michal Strehovský** (100.0% isolated ownership) | Magnitude: 7744.44
- `src/libraries/System.Private.CoreLib/src/System/Runtime/Intrinsics/Arm/AdvSimd.cs` -> **Jan Jones** (100.0% isolated ownership) | Magnitude: 7462.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/coreclr/nativeaot/Runtime.Base/src/System/Diagnostics/Debug.cs` -> **Severity: 3624.4** (Blast Radius: 36.244 * Doc Risk: 100.0%)
- `src/coreclr/nativeaot/Runtime.Base/src/System/Runtime/ExceptionHandling.cs` -> **Severity: 2855.107** (Blast Radius: 29.766 * Doc Risk: 95.9184%)
- `src/libraries/System.Runtime/ref/System.Runtime.cs` -> **Severity: 2638.3** (Blast Radius: 26.383 * Doc Risk: 100.0%)
- `src/libraries/System.Console/ref/System.Console.cs` -> **Severity: 2032.1** (Blast Radius: 20.321 * Doc Risk: 100.0%)
- `src/libraries/Fuzzing/DotnetFuzzing/Assert.cs` -> **Severity: 1763.4** (Blast Radius: 17.634 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 71817 literal sites + 1396 sites through wrappers = 73213
- **`memory_alloc`:** 5272 literal sites + 1770 sites through wrappers = 7042
- **`panics_and_aborts`:** 99027 literal sites + 1544 sites through wrappers = 100571

- `g_new0` (macro, memory_alloc, primitive): 428 call sites in 99 files -- `src/mono/browser/runtime/driver.c`
- `d` (function, debug_prints, primitive): 278 call sites in 86 files -- `src/tests/JIT/jit64/gc/misc/struct2_5_2.cs`
- `CoreClrAlloc` (function, memory_alloc, primitive): 191 call sites in 25 files -- `src/tests/Common/Platform/platformdefines.h`
- `g_slist_prepend` (function, memory_alloc, via g_new): 124 call sites in 43 files -- `src/mono/mono/eglib/gslist.c`
- `g_new` (macro, memory_alloc, primitive): 69 call sites in 40 files -- `src/mono/browser/runtime/driver.c`
- `ThrowSrgsException` (function, panics_and_aborts, primitive): 64 call sites in 1 files -- `src/libraries/System.Speech/src/Internal/SrgsParser/XmlParser.cs`
- `ep_rt_object_alloc` (macro, memory_alloc, primitive): 57 call sites in 26 files -- `src/coreclr/nativeaot/Runtime/eventpipe/ep-rt-aot.h`
- `ThrowClosed` (function, panics_and_aborts, primitive): 52 call sites in 1 files -- `src/libraries/System.Private.DataContractSerialization/src/System/Xml/XmlBaseWriter.cs`
- `mono_add_unwind_op_def_cfa` (macro, memory_alloc, via g_slist_append): 44 call sites in 21 files -- `src/mono/mono/mini/mini-unwind.h`
- `Print` (function, debug_prints, primitive): 43 call sites in 1 files -- `docs/design/coreclr/profiling/davbr-blog-archive/samples/sigformat.cpp`
- `error` (function, debug_prints, primitive): 43 call sites in 1 files -- `src/mono/mono/tests/generics-sharing.2.cs`
- `_alloca` (macro, memory_alloc, primitive): 42 call sites in 22 files -- `src/coreclr/pal/inc/pal.h`
*(+1247 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1386181 call pairs -- scoped 57.1%, unique 3.0%, ambiguous 28.0%, external 12.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 1059576 | 60.5% | 0.6% | 33.6% | 5.2% |
| cpp | 216260 | 53.3% | 6.1% | 12.6% | 28.0% |
| c | 95052 | 31.2% | 22.5% | 3.0% | 43.2% |
| typescript | 5571 | 52.7% | 0.0% | 6.5% | 40.8% |
| python | 3626 | 21.7% | 0.0% | 4.5% | 73.8% |
| shell | 2105 | 12.8% | 0.9% | 0.2% | 86.1% |
| swift | 1137 | 78.6% | 0.0% | 0.4% | 20.9% |
| javascript | 811 | 12.3% | 0.0% | 20.5% | 67.2% |
| objective-c | 672 | 9.4% | 11.5% | 15.8% | 63.4% |
| powershell | 436 | 21.8% | 1.6% | 0.0% | 76.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 32034 source files by call graph, 2047 headers by include count, 7244 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/mono/mono/eglib/goutput.c` | 622 | 4438 | 8767 |
| `src/coreclr/jit/error.cpp` | 530 (+3 possible) | 3823 | 6042 |
| `src/coreclr/vm/object.cpp` | 470 (+6 possible) | 1231 | 1794 |
| `src/coreclr/pal/src/init/pal.cpp` | 403 (+1 possible) | 409 | 409 |
| `src/coreclr/jit/ee_il_dll.cpp` | 389 (+3 possible) | 2290 | 3668 |

| Header | Files that include it |
|---|---|
| `src/mono/mono/eglib/glib.h` | 277 |
| `src/coreclr/vm/common.h` | 254 |
| `src/native/external/libunwind/include/remote/win/unistd.h` | 178 |
| `src/coreclr/jit/jitpch.h` | 144 |
| `src/mono/mono/utils/mono-compiler.h` | 142 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| glib | 478 | 4771 | 86 |
| consts:wasmEnableThreads | 38 | 38 | 0 |
| openssl | 35 | 957 | 386 |
| consts:configuration | 21 | 21 | 0 |
| icu | 11 | 76 | 35 |
| consts:gitHash | 10 | 10 | 0 |
| AsmOffsets.inc | 6 | 6 | 0 |
| mono | 6 | 6 | 0 |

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
