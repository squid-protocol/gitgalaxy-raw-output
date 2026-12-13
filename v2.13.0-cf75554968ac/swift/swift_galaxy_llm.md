# ARCHITECTURAL_BRIEF: swift
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apple/swift` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 26639 analyzed artifact(s), 2120916 LOC.
- **Load-bearing artifact:** `stdlib/public/core/Assert.swift` -- 1021 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `benchmark/utils/main.swift` -- pulls in 197 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Sema/CSSimplify.cpp` at magnitude 12496.56 (structural weight, not risk).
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
| Total Artifacts | 30307 |
| Analyzed Artifacts (Scanned) | 26639 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3668 |
| Total LOC | 2120916 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 87.9% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5308 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1067 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 618 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| SWIFT | 21431 | 878093 | 80.4% |
| CPP | 3364 | 1134111 | 12.6% |
| OBJECTIVE-C | 471 | 16365 | 1.8% |
| PLAINTEXT | 470 | 6 | 1.8% |
| PYTHON | 287 | 35679 | 1.1% |
| MARKDOWN | 190 | 0 | 0.7% |
| MAKEFILE | 153 | 32425 | 0.6% |
| JSON | 97 | 4177 | 0.4% |
| C | 64 | 2925 | 0.2% |
| SHELL | 30 | 3357 | 0.1% |
| YAML | 28 | 1141 | 0.1% |
| YACC | 18 | 1810 | 0.1% |
| XML | 12 | 0 | 0.0% |
| ASSEMBLY | 5 | 372 | 0.0% |
| TD | 4 | 3293 | 0.0% |
| BATCH | 4 | 89 | 0.0% |
| HTML | 3 | 2482 | 0.0% |
| CSS | 2 | 407 | 0.0% |
| JAVASCRIPT | 2 | 124 | 0.0% |
| POWERSHELL | 2 | 3910 | 0.0% |
| PERL | 1 | 63 | 0.0% |
| RUBY | 1 | 87 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 5 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 26632 |
| cp1252 | cp1252-fallback | 3 |
| latin-1 | latin-1-fallback | 2 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Declarative / Non-Code 13%, Interface Declarations Files 11%, Parameter Forwarders Files 11%, Generic / Templated Code Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 25974 | 97.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 662 | 2.5% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3668*

**Composition by Extension & Reason:**
- `.sil`: 1293x Excluded (Unsupported Extension: '.sil'), 2x Unsupported Format (.sil)
- `.modulemap`: 243x Excluded (Unsupported Extension: '.modulemap'), 91x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 10x Unsupported Format (.modulemap)
- `.swift`: 48x Excluded (Machine-Generated Source Code Signature: 85 LOC), 25x Excluded (Machine-Generated Source Code Signature: 101 LOC), 25x Excluded (Machine-Generated Source Code Signature: 90 LOC)
- `.expected`: 306x Excluded (Unsupported Extension: '.expected'), 3x Unsupported Format (.expected)
- `.gyb`: 252x Unsupported Format (.gyb), 28x Excluded (Unsupported Extension: '.gyb')
- `no_extension`: 98x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 41x Unsupported Format (.undeterminable), 36x Excluded (Unsupported Extension: '.swiftoverlay')
- `.cmake`: 178x Excluded (ignored directory: caches), 1x Excluded (Machine-Generated Source Code Signature: 273 LOC), 1x Excluded (Machine-Generated Source Code Signature: 219 LOC)
- `.h`: 139x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 13x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (Embedded Hex Payload: 16950 hex tokens in 1728 LOC)
- `.response`: 100x Excluded (Unsupported Extension: '.response')
- `.apinotes`: 49x Excluded (Unsupported Extension: '.apinotes'), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 57x Excluded (Unsupported Extension: '.rst')
- `.test`: 53x Excluded (Unsupported Extension: '.test'), 1x Excluded (ignored directory: docs)
- `.cfg`: 46x Excluded (Unsupported Extension: '.cfg'), 2x Unsupported Format (.cfg)
- `.test-sh`: 41x Excluded (Unsupported Extension: '.test-sh')
- `.png`: 27x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 4.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 16.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 11.7 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.8 | 98.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 55236 | 3860 | 2 | `lib/AST/Decl.cpp` |
| cleanup | 1572 | 530 | 0 | `test/Interpreter/layout_string_witnesses_dynamic.swift` |
| guards | 134086 | 6486 | 7 | `include/swift/SIL/SILInstruction.h` |
| danger | 18227 | 2584 | 0 | `lib/AST/ASTVerifier.cpp` |
| concurrency | 22420 | 1670 | 0 | `test/Concurrency/transfernonsendable.swift` |
| connectivity | 76367 | 8370 | 6 | `stdlib/private/StdlibCollectionUnittest/MinimalCollections.swift` |
| io | 1825 | 298 | 0 | `docs/archive/LangRef.html` |
| crypto | 2 | 2 | 0 | `utils/bug_reducer/bug_reducer/subprocess_utils.py` |
| ipc | 344 | 93 | 0 | `utils/rth` |
| time | 406 | 97 | 0 | `test/stdlib/Duration.swift` |
| serialization | 156 | 70 | 0 | `test/stdlib/CodableTests.swift` |
| regex | 450 | 85 | 0 | `utils/analyze_code_size.py` |
| events | 1484 | 311 | 0 | `validation-test/StdlibUnittest/AtomicInt.swift` |
| tests | 6307 | 221 | 0 | `utils/build_swift/tests/build_swift/test_shell.py` |
| docs | 169274 | 3363 | 3 | `include/swift/AST/Decl.h` |
| debt | 36497 | 5763 | 3 | `utils/bug_reducer/tests/testfuncbugreducer_testbasic.swift` |
| mutation | 349447 | 14077 | 22 | `lib/Sema/CSSimplify.cpp` |
| dead_code | 62978 | 10578 | 4 | `test/Runtime/null_vtable_entry_ptrauth.swift` |
| credential | 614 | 201 | 0 | `test/SILGen/objc_async_from_swift.swift` |
| threat | 333 | 53 | 0 | `test/stdlib/StringIndex.swift` |
| ml_ai | 10106 | 1176 | 0 | `test/AutoDiff/Sema/derivative_attr_type_checking.swift` |
| ui | 1247 | 232 | 0 | `docs/archive/LangRef.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docs/archive/LangRef.html` (Hits: 547)
- `include/swift/AST/Builtins.def` (Hits: 218)
- `include/swift/AST/TypeCheckerTypeIDZone.def` (Hits: 51)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Assert.swift** (`stdlib/public/core/Assert.swift`) — 1021 inbound connections
2. **SmallVector.h** (`stdlib/include/llvm/ADT/SmallVector.h`) — 840 inbound connections
3. **Assertions.h** (`include/swift/Basic/Assertions.h`) — 741 inbound connections
4. **Type.h** (`include/swift/AST/Type.h`) — 713 inbound connections
5. **StringRef.h** (`stdlib/include/llvm/ADT/StringRef.h`) — 592 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.swift** (`benchmark/utils/main.swift`) — 197 outbound dependencies
2. **SwiftMusl.h** (`stdlib/public/Platform/SwiftMusl.h`) — 175 outbound dependencies
3. **SwiftAndroidNDK.h** (`stdlib/public/Platform/SwiftAndroidNDK.h`) — 123 outbound dependencies
4. **ClangImporter.cpp** (`lib/ClangImporter/ClangImporter.cpp`) — 105 outbound dependencies
5. **diags-with-many-imports.swift** (`test/ClangImporter/diags-with-many-imports.swift`) — 100 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `SILParser::parseSpecificSILInstruction` **(Many-Argument Workhorses)** (@ `lib/SIL/Parser/ParseSIL.cpp`) -> Impact: **3850.2** | LOC: 4206
- `NodePrinter::print` **(Many-Argument Workhorses)** (@ `lib/Demangling/NodePrinter.cpp`) -> Impact: **1400.5** | LOC: 2130
- `SILDeserializer::readSILInstruction` **(Many-Argument Workhorses)** (@ `lib/Serialization/DeserializeSIL.cpp`) -> Impact: **1371.7** | LOC: 2525
- `ConstraintSystem::repairFailures` **(Many-Argument Workhorses)** (@ `lib/Sema/CSSimplify.cpp`) -> Impact: **1365.5** | LOC: 1804
  * *Intent:* /// Attempt to repair typing failures and record fixes if needed. /// \return true if at least some of the failures has been repaired /// successfully...
- `parseDeclSILOptional` **(Many-Argument Workhorses)** (@ `lib/SIL/Parser/ParseSIL.cpp`) -> Impact: **1203.0** | LOC: 338
- `foo` **(Compute Cores)** (@ `test/SourceKit/Misc/parser-cutoff.swift`) -> Impact: **1155.3** | LOC: 789
- `foo` **(Compute Cores)** (@ `validation-test/compiler_crashers_fixed/parser-cutoff.swift`) -> Impact: **1155.3** | LOC: 789
- `ConstraintSystem::matchTypes` **(Many-Argument Workhorses)** (@ `lib/Sema/CSSimplify.cpp`) -> Impact: **1099.0** | LOC: 1355
- `Parser::parseNewDeclAttribute` **(Many-Argument Workhorses)** (@ `lib/Parse/ParseDecl.cpp`) -> Impact: **888.0** | LOC: 1526
- `diagSyntacticUseRestrictions` **(Many-Argument Workhorses)** (@ `lib/Sema/MiscDiagnostics.cpp`) -> Impact: **842.6** | LOC: 1423
  * *Intent:* /// limitations. /// - "&" (aka InOutExpressions) may only exist directly in function call /// argument lists. /// - 'self.init' and 'super.init' cann...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Sema` | 107 | 112686.88 | 24.7% | 54.23% |
| `validation-test/compiler_crashers_fixed` | 6334 | 73507.21 | 0.79% | 7.96% |
| `lib/AST` | 114 | 66918.02 | 25.27% | 80.75% |
| `lib/IRGen` | 169 | 63439.22 | 11.97% | 40.24% |
| `lib/SILGen` | 71 | 36358.72 | 16.45% | 49.52% |
| `stdlib/public/core` | 226 | 30565.72 | 11.08% | 60.08% |
| `test/Concurrency` | 282 | 26515.6 | 7.63% | 0.0% |
| `include/swift/AST` | 245 | 25617.34 | 3.41% | 14.83% |
| `test/SILOptimizer` | 558 | 25576.14 | 3.71% | 0.0% |
| `lib/ClangImporter` | 41 | 25123.04 | 23.24% | 55.16% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `SwiftCompilerSources/Sources/SIL/Builder.swift` -> **100.0%** Exposure
- `benchmark/single-source/PolymorphicCalls.swift` -> **100.0%** Exposure
- `lib/ASTGen/Sources/ASTGen/EmbeddedSupport.swift` -> **100.0%** Exposure
- `stdlib/private/StdlibCollectionUnittest/MinimalCollections.swift` -> **100.0%** Exposure
- `stdlib/private/StdlibUnittest/OpaqueIdentityFunctions.swift` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmark/multi-source/Monoids/Trie.swift` -> **100.0%** Exposure
- `benchmark/single-source/DictTest3.swift` -> **100.0%** Exposure
- `benchmark/single-source/HTTP2StateMachine.swift` -> **100.0%** Exposure
- `benchmark/single-source/Hash.swift` -> **100.0%** Exposure
- `benchmark/utils/ArgParse.swift` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/Runtime/null_vtable_entry_ptrauth.swift` -> **1002** Orphaned Functions | **0** Duplicates
- `lib/AST/Decl.cpp` -> **676** Orphaned Functions | **2** Duplicates
- `lib/Demangling/Remangler.cpp` -> **393** Orphaned Functions | **0** Duplicates
- `lib/Demangling/OldRemangler.cpp` -> **383** Orphaned Functions | **0** Duplicates
- `test/SILOptimizer/moveonly_addresschecker_diagnostics.swift` -> **377** Orphaned Functions | **5** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `79` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `35848` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Sema/CSSimplify.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.704)
- **Top Global Matches:** file_cluster_8: 7.704, file_cluster_6: 11.446, file_cluster_4: 19.63
- **Magnitude:** 12496.56 | **LOC:** 16663 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **34**; blast radius 0.039; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.5%)
- **Documentation Coverage:** 83.5897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConstraintSystem::repairFailures` **(Many-Argument Workhorses)** (Impact: 1365.5)
    * *Intent:* /// Attempt to repair typing failures and record fixes if needed. /// \return true if at least some ...
  * `ConstraintSystem::matchTypes` **(Many-Argument Workhorses)** (Impact: 1099.0)
  * `ConstraintSystem::simplifyFixConstraint` **(Many-Argument Workhorses)** (Impact: 539.7)
  * `matchCallArgumentsImpl` **(Many-Argument Workhorses)** (Impact: 522.4)
  * `performMemberLookup` **(Many-Argument Workhorses)** (Impact: 508.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 588 instances
* *State Mutation (weighted view):* 1814
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3106`, Structural Keywords (return/def/void/export) `structural_boundaries: 2913`, Calls & Signatures With Arguments `args: 862`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 638`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 58`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`, Documentation Blocks `doc: 152`, Immutability (const/readonly/final) `immutability_locks: 104`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.039
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 111):` CSDiagnostics.h, OpenedExistentials.h, TypeCheckConcurrency.h, TypeCheckEffects.h, TypeChecker.h, ArrayRef.h, SetVector.h, Compiler.h...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `lib/SIL/Parser/ParseSIL.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_6: 7.061, file_cluster_8: 13.004, file_cluster_4: 13.169
- **Magnitude:** 9490.14 | **LOC:** 9066 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 23.1%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **38**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.5%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 52.381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SILParser::parseSpecificSILInstruction` **(Many-Argument Workhorses)** (Impact: 3850.2)
  * `parseDeclSILOptional` **(Many-Argument Workhorses)** (Impact: 1203.0)
  * `SILParser::parseKeyPathPatternComponent` **(Many-Argument Workhorses)** (Impact: 319.9)
  * `SILParser::parseCallInstruction` **(Many-Argument Workhorses)** (Impact: 183.6)
  * `parseSILWitnessTableEntry` **(Many-Argument Workhorses)** (Impact: 141.4)
    * *Intent:* /// Parser a single SIL wtable entry and add it to either \p witnessEntries /// or \c conditionalCon...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 678 instances
* *State Mutation (weighted view):* 2084
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2054`, Structural Keywords (return/def/void/export) `structural_boundaries: 1156`, Calls & Signatures With Arguments `args: 1404`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 728`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 230`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 129):` SILParser.h, SILParserFunctionBuilder.h, SILParserState.h, StringSwitch.h, CommandLine.h, SaveAndRestore.h, ASTWalker.h, ConformanceLookup.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Parse/ParseDecl.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.684)
- **Top Global Matches:** file_cluster_8: 7.684, file_cluster_6: 18.143, file_cluster_3: 19.53
- **Magnitude:** 7385.2 | **LOC:** 10979 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 36.8%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **41**; blast radius 0.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.8%), Guard Balance (formerly Safety Score) (58.4%)
- **Documentation Coverage:** 65.8385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parser::parseNewDeclAttribute` **(Many-Argument Workhorses)** (Impact: 888.0)
  * `Parser::parseDecl` **(Many-Argument Workhorses)** (Impact: 323.9)
    * *Intent:* /// /// \verbatim /// decl: /// decl-typealias /// decl-extension /// decl-let /// decl-var /// decl...
  * `Parser::parseTypeAttribute` **(Many-Argument Workhorses)** (Impact: 251.9)
    * *Intent:* /// \verbatim /// attribute-type: /// 'noreturn' /// \endverbatim /// /// \param justChecking - if t...
  * `Parser::parseDeclVar` **(Many-Argument Workhorses)** (Impact: 179.9)
    * *Intent:* /// Parse a 'var', 'let', or 'inout' declaration, doing no token skipping on error.
  * `Parser::parseExtendedAvailabilitySpecList` **(Many-Argument Workhorses)** (Impact: 132.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 530 instances
* *State Mutation (weighted view):* 1664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1998`, Structural Keywords (return/def/void/export) `structural_boundaries: 1111`, Calls & Signatures With Arguments `args: 1376`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 604`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 387`, Immutability (const/readonly/final) `immutability_locks: 45`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.034
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 103):` algorithm, initializer_list, PointerUnion.h, StringSwitch.h, Twine.h, Compiler.h, MemoryBuffer.h, Path.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lib/AST/Decl.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.691)
- **Top Global Matches:** file_cluster_4: 7.691, file_cluster_15: 9.336, file_cluster_16: 10.627
- **Magnitude:** 6853.68 | **LOC:** 13528 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **449** in-repo importer(s); it depends on **71**; blast radius 0.637; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.0%), Guard Balance (formerly Safety Score) (52.9%)
- **Documentation Coverage:** 92.8144% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `swift::conflicting` **(Many-Argument Workhorses)** (Impact: 103.8)
  * `checkAccess` **(Many-Argument Workhorses)** (Impact: 95.6)
    * *Intent:* /// Checks if \p VD may be used from \p useDC, taking \@testable and \@_spi /// imports into account...
  * `AbstractFunctionDecl::getObjCSelector` **(Many-Argument Workhorses)** (Impact: 89.9)
  * `Decl::getAttributeInsertionLoc` **(Compute Cores)** (Impact: 72.2)
  * `MacroDecl::getIntroducedNames` **(Many-Argument Workhorses)** (Impact: 72.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 298 instances
* *State Mutation (weighted view):* 1002
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2348`, Structural Keywords (return/def/void/export) `structural_boundaries: 3152`, Calls & Signatures With Arguments `args: 1066`, Function Declarations `func_start: 796`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 406`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 31`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 676`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 93`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 216`, Documentation Blocks `doc: 195`, Immutability (const/readonly/final) `immutability_locks: 769`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.637
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 150):` algorithm, Attr.h, DeclObjC.h, CharInfo.h, Module.h, TargetInfo.h, MacroInfo.h, DenseMap.h...
  * `Imported By (In-Degree: 449):` (Excluded from Brief to save tokens)

### `lib/ClangImporter/ImportDecl.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.993)
- **Top Global Matches:** file_cluster_6: 5.993, file_cluster_4: 11.545, file_cluster_8: 13.822
- **Magnitude:** 6649.06 | **LOC:** 11207 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 38.1%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **82**; blast radius 0.035; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Debt Markers (formerly Tech Debt) (83.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%)
- **Documentation Coverage:** 75.1174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `importFunctionDecl` **(Many-Argument Workhorses)** (Impact: 270.4)
  * `getSwiftStdlibType` **(Many-Argument Workhorses)** (Impact: 254.9)
    * *Intent:* /// Map a well-known C type to a swift type from the standard library. /// /// \param IsError set to...
  * `VisitRecordDecl` **(Compute Cores)** (Impact: 237.0)
  * `validateForeignReferenceType` **(Many-Argument Workhorses)** (Impact: 169.1)
  * `ClangImporter::Implementation::importAttributes` **(Many-Argument Workhorses)** (Impact: 163.2)
    * *Intent:* /// Import Clang attributes as Swift attributes.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 411 instances
* *State Mutation (weighted view):* 1298
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1849`, Structural Keywords (return/def/void/export) `structural_boundaries: 1770`, Calls & Signatures With Arguments `args: 661`, Function Declarations `func_start: 210`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 476`, TODO / Stub Markers `planned_debt: 39`, FIXME / HACK Markers `fragile_debt: 63`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 256`, Immutability (const/readonly/final) `immutability_locks: 320`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 129):` CFTypeInfo.h, CXXMethodBridging.h, ClangDerivedConformances.h, ImporterImpl.h, InferredAttributes.def, MappedTypes.def, SwiftDeclSynthesizer.h, algorithm...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lib/Sema/MiscDiagnostics.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.085)
- **Top Global Matches:** file_cluster_6: 8.085, file_cluster_8: 13.141, file_cluster_4: 13.969
- **Magnitude:** 5577.34 | **LOC:** 6989 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 18.8%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **40**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.4%)
- **Documentation Coverage:** 73.5751% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diagSyntacticUseRestrictions` **(Many-Argument Workhorses)** (Impact: 842.6)
    * *Intent:* /// limitations. /// - "&" (aka InOutExpressions) may only exist directly in function call /// argum...
  * `checkForSuspiciousBitCasts` **(Many-Argument Workhorses)** (Impact: 270.8)
  * `diagnoseUnintendedOptionalBehavior` **(Many-Argument Workhorses)** (Impact: 153.7)
  * `walkToExprPre` **(Compute Cores)** (Impact: 132.4)
  * `swift::diagnoseArgumentLabelError` **(Many-Argument Workhorses)** (Impact: 125.8)
    * *Intent:* /// Diagnose an argument labeling issue, returning true if we successfully /// diagnosed the issue.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 333 instances
* *State Mutation (weighted view):* 1023
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1256`, Structural Keywords (return/def/void/export) `structural_boundaries: 1200`, Calls & Signatures With Arguments `args: 815`, Function Declarations `func_start: 185`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 357`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 196`, Immutability (const/readonly/final) `immutability_locks: 179`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 98):` MiscDiagnostics.h, TypeCheckAvailability.h, TypeCheckConcurrency.h, TypeCheckEmbedded.h, TypeCheckInvertible.h, TypeChecker.h, DeclObjC.h, MapVector.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib/ClangImporter/ClangImporter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.531)
- **Top Global Matches:** file_cluster_4: 5.531, file_cluster_6: 9.675, file_cluster_15: 11.754
- **Magnitude:** 5467.48 | **LOC:** 9269 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 25.5%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **105**; blast radius 0.092; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Debt Markers (formerly Tech Debt) (98.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.1%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 97.0674% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `importer::getNormalInvocationArguments` **(Many-Argument Workhorses)** (Impact: 140.4)
  * `ClangImporter::create` **(Many-Argument Workhorses)** (Impact: 139.6)
  * `importer::addCommonInvocationArguments` **(Many-Argument Workhorses)** (Impact: 121.7)
  * `ClangImporter::Implementation::lookupValue` **(Many-Argument Workhorses)** (Impact: 112.0)
  * `ClangImporter::Implementation::loadNamedMembers` **(Many-Argument Workhorses)** (Impact: 93.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 417 instances
* *Manual Memory Allocation (weighted view):* 44
* *State Mutation (weighted view):* 1334
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1390`, Structural Keywords (return/def/void/export) `structural_boundaries: 1688`, Calls & Signatures With Arguments `args: 602`, Function Declarations `func_start: 341`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 500`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 52`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 221`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 105`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 363`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.092
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 143):` CFTypeInfo.h, ClangDerivedConformances.h, ClangDiagnosticConsumer.h, ClangIncludePaths.h, ImporterImpl.h, SwiftDeclSynthesizer.h, algorithm, ASTContext.h...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `lib/AST/ASTPrinter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_4: 6.831, file_cluster_15: 10.473, file_cluster_16: 11.752
- **Magnitude:** 5463.56 | **LOC:** 9031 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 14.3%
- **Blast Radius:** changing it is visible to **102** in-repo importer(s); it depends on **70**; blast radius 0.374; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.0%)
- **Documentation Coverage:** 93.4426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PrintAST::printSingleDepthOfGenericSignature` **(Many-Argument Workhorses)** (Impact: 198.1)
  * `PrintAST::printAccessors` **(Compute Cores)** (Impact: 182.4)
  * `PrintOptions::printSwiftInterfaceFile` **(Many-Argument Workhorses)** (Impact: 172.3)
  * `ShouldPrintChecker::shouldPrint` **(Compute Cores)** (Impact: 153.1)
  * `printFunctionExtInfo` **(Compute Cores)** (Impact: 132.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 236 instances
* *State Mutation (weighted view):* 760
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1659`, Structural Keywords (return/def/void/export) `structural_boundaries: 1409`, Calls & Signatures With Arguments `args: 1267`, Function Declarations `func_start: 473`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 288`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 25`, Unreferenced Definitions `unreferenced_by_name: 322`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 72`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 121`, Immutability (const/readonly/final) `immutability_locks: 245`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.374
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 141):` FeatureSet.h, algorithm, ASTContext.h, Attr.h, Decl.h, DeclObjC.h, Module.h, SourceManager.h...
  * `Imported By (In-Degree: 102):` (Excluded from Brief to save tokens)

### `lib/Sema/TypeCheckConcurrency.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.545)
- **Top Global Matches:** file_cluster_6: 7.545, file_cluster_8: 10.689, file_cluster_4: 14.922
- **Magnitude:** 5289.14 | **LOC:** 9034 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 47.5%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **35**; blast radius 0.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (86.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (58.4%)
- **Documentation Coverage:** 59.596% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `computeActorIsolation` **(Many-Argument Workhorses)** (Impact: 197.2)
  * `checkFunctionConversion` **(Many-Argument Workhorses)** (Impact: 135.2)
    * *Intent:* /// Some function conversions synthesized by the constraint solver may not /// be correct AND the so...
  * `checkReference` **(Many-Argument Workhorses)** (Impact: 132.6)
    * *Intent:* /// Check a reference to the given declaration. /// /// \param base For a reference to a member, the...
  * `swift::tryDiagnoseExecutorConformance` **(Many-Argument Workhorses)** (Impact: 114.5)
  * `checkApply` **(Compute Cores)** (Impact: 98.5)
    * *Intent:* /// Check actor isolation for a particular application.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 250 instances
* *State Mutation (weighted view):* 764
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1761`, Structural Keywords (return/def/void/export) `structural_boundaries: 1578`, Calls & Signatures With Arguments `args: 353`, Function Declarations `func_start: 198`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 264`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 28`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 298`, Immutability (const/readonly/final) `immutability_locks: 169`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 106):` MiscDiagnostics.h, NonisolatedNonsendingByDefaultMigration.h, TypeCheckConcurrency.h, TypeCheckDistributed.h, TypeCheckInvertible.h, TypeCheckProtocol.h, TypeCheckType.h, TypeChecker.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib/Sema/CSApply.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.949)
- **Top Global Matches:** file_cluster_4: 7.949, file_cluster_15: 12.335, file_cluster_6: 12.636
- **Magnitude:** 5266.82 | **LOC:** 9896 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 27.8%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **43**; blast radius 0.04; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Debt Markers (formerly Tech Debt) (88.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.5%)
- **Documentation Coverage:** 73.6264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ExprRewriter::coerceToType` **(Many-Argument Workhorses)** (Impact: 555.7)
  * `buildMemberRef` **(Many-Argument Workhorses)** (Impact: 186.1)
    * *Intent:* /// Build a new member reference with the given base and member.
  * `ExprRewriter::coerceCallArguments` **(Many-Argument Workhorses)** (Impact: 145.3)
  * `ExprWalker::rewriteTarget` **(Compute Cores)** (Impact: 139.0)
  * `visitObjCSelectorExpr` **(Compute Cores)** (Impact: 98.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 414 instances
* *State Mutation (weighted view):* 1339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1271`, Structural Keywords (return/def/void/export) `structural_boundaries: 1718`, Calls & Signatures With Arguments `args: 567`, Function Declarations `func_start: 260`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 511`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 32`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 137`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 156`, Documentation Blocks `doc: 413`, Immutability (const/readonly/final) `immutability_locks: 104`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 118):` CSDiagnostics.h, CodeSynthesis.h, MiscDiagnostics.h, OpenedExistentials.h, TypeCheckConcurrency.h, TypeCheckEmbedded.h, TypeCheckMacros.h, TypeCheckProtocol.h...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `lib/SILGen/SILGenApply.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_4: 6.669, file_cluster_15: 9.982, file_cluster_16: 11.267
- **Magnitude:** 4793.16 | **LOC:** 8479 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **45**; blast radius 0.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.3%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 80.7074% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SILGenFunction::emitApply` **(Many-Argument Workhorses)** (Impact: 290.8)
    * *Intent:* //===----------------------------------------------------------------------===// // Top Level Entryp...
  * `emitRawApply` **(Many-Argument Workhorses)** (Impact: 140.5)
    * *Intent:* /// Emit a raw apply operation, performing no additional lowering of /// either the arguments or the...
  * `SILGenFunction::findStorageReferenceExprForMoveOnly` **(Many-Argument Workhorses)** (Impact: 90.6)
  * `SILGenFunction::tryEmitAddressableParameterAsAddress` **(Many-Argument Workhorses)** (Impact: 81.0)
  * `emitEnumElementPayloads` **(Many-Argument Workhorses)** (Impact: 81.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 385 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 958`, Structural Keywords (return/def/void/export) `structural_boundaries: 1171`, Calls & Signatures With Arguments `args: 838`, Function Declarations `func_start: 306`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 486`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 31`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 95`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 188`, Documentation Blocks `doc: 224`, Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.034
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 143):` ArgumentScope.h, ArgumentSource.h, Callee.h, Conversion.h, ExecutorBreadcrumb.h, FormalEvaluation.h, Initialization.h, LValue.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `lib/Sema/TypeCheckAttr.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_6: 5.925, file_cluster_4: 11.044, file_cluster_8: 14.36
- **Magnitude:** 4685.54 | **LOC:** 9168 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 21.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **44**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.6%), Debt Markers (formerly Tech Debt) (82.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.1%)
- **Documentation Coverage:** 84.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findAutoDiffOriginalFunctionDecl` **(Many-Argument Workhorses)** (Impact: 144.5)
    * *Intent:* /// function name, lookup context, and the expected original function type. /// /// If the base type...
  * `typeCheckDerivativeAttr` **(Compute Cores)** (Impact: 109.5)
    * *Intent:* /// Type-checks the given `@derivative` attribute `attr` on declaration `D`. /// /// Effects are: //...
  * `AttributeChecker::visitObjCAttr` **(Compute Cores)** (Impact: 94.6)
  * `suggestAnyAppleOSAvailability` **(Many-Argument Workhorses)** (Impact: 93.2)
    * *Intent:* /// Check for platform availability attributes that could be consolidated using /// a single `@avail...
  * `AttributeChecker::visitNonisolatedAttr` **(Compute Cores)** (Impact: 82.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 245 instances
* *State Mutation (weighted view):* 766
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1540`, Structural Keywords (return/def/void/export) `structural_boundaries: 1693`, Calls & Signatures With Arguments `args: 925`, Function Declarations `func_start: 224`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 276`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 145`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 135`, Immutability (const/readonly/final) `immutability_locks: 86`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 132):` MiscDiagnostics.h, TypeCheckAvailability.h, TypeCheckConcurrency.h, TypeCheckDistributed.h, TypeCheckEmbedded.h, TypeCheckMacros.h, TypeCheckObjC.h, TypeCheckType.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/Sema/TypeCheckProtocol.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.677)
- **Top Global Matches:** file_cluster_8: 8.677, file_cluster_6: 9.451, file_cluster_4: 17.439
- **Magnitude:** 4655.68 | **LOC:** 7702 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 23.5%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **56**; blast radius 0.049; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.4%), Guard Balance (formerly Safety Score) (56.3%)
- **Documentation Coverage:** 56.1151% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TypeChecker::checkConformancesInContext` **(Compute Cores)** (Impact: 235.1)
  * `diagnoseMatch` **(Many-Argument Workhorses)** (Impact: 217.6)
    * *Intent:* /// Diagnose a requirement match, describing what went wrong (or not).
  * `swift::matchWitness` **(Many-Argument Workhorses)** (Impact: 158.4)
  * `WitnessChecker::findBestWitness` **(Many-Argument Workhorses)** (Impact: 144.1)
  * `checkIndividualConformance` **(Compute Cores)** (Impact: 126.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 877
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1415`, Structural Keywords (return/def/void/export) `structural_boundaries: 1240`, Calls & Signatures With Arguments `args: 462`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 319`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 32`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 154`, Immutability (const/readonly/final) `immutability_locks: 127`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 154):` DerivedConformance.h, MiscDiagnostics.h, OpenedExistentials.h, TypeAccessScopeChecker.h, TypeCheckAccess.h, TypeCheckAvailability.h, TypeCheckBitwise.h, TypeCheckConcurrency.h...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `lib/Sema/TypeCheckType.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.33)
- **Top Global Matches:** file_cluster_6: 6.33, file_cluster_8: 12.258, file_cluster_4: 12.926
- **Magnitude:** 4598.18 | **LOC:** 7468 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 17.2%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **59**; blast radius 0.032; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Debt Markers (formerly Tech Debt) (80.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.3%)
- **Documentation Coverage:** 82.5843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TypeResolver::resolveASTFunctionType` **(Many-Argument Workhorses)** (Impact: 219.2)
  * `TypeResolver::resolveAttributedType` **(Many-Argument Workhorses)** (Impact: 196.0)
  * `TypeResolver::resolveSILFunctionType` **(Many-Argument Workhorses)** (Impact: 145.4)
  * `TypeResolver::resolveType` **(Many-Argument Workhorses)** (Impact: 142.0)
  * `TypeResolver::resolveImplicitlyUnwrappedOptionalType` **(Many-Argument Workhorses)** (Impact: 108.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 316 instances
* *State Mutation (weighted view):* 981
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1292`, Structural Keywords (return/def/void/export) `structural_boundaries: 1226`, Calls & Signatures With Arguments `args: 509`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 349`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 34`, Unreferenced Definitions `unreferenced_by_name: 86`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 106`, Immutability (const/readonly/final) `immutability_locks: 122`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.032
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 117):` LiteralExpressionFolding.h, MiscDiagnostics.h, NonisolatedNonsendingByDefaultMigration.h, TypeCheckAccess.h, TypeCheckAvailability.h, TypeCheckConcurrency.h, TypeCheckInvertible.h, TypeCheckProtocol.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `lib/Frontend/CompilerInvocation.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.641)
- **Top Global Matches:** file_cluster_6: 5.641, file_cluster_4: 9.676, file_cluster_8: 15.428
- **Magnitude:** 4573.48 | **LOC:** 4569 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 19.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **32**; blast radius 0.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.4%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseIRGenArgs` **(Many-Argument Workhorses)** (Impact: 624.2)
  * `ParseLangArgs` **(Many-Argument Workhorses)** (Impact: 524.7)
  * `ParseSILArgs` **(Many-Argument Workhorses)** (Impact: 319.4)
  * `ParseSearchPathArgs` **(Many-Argument Workhorses)** (Impact: 189.8)
  * `ParseEnabledFeatureArgs` **(Many-Argument Workhorses)** (Impact: 166.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 526 instances
* *State Mutation (weighted view):* 1738
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 838`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 1085`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 686`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 171`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 62):` ArgsToFrontendOptionsConverter.h, Driver.h, STLExtras.h, Arg.h, ArgList.h, Option.h, FileSystem.h, LineIterator.h...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `lib/Sema/CSDiagnostics.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_4: 7.796, file_cluster_6: 8.536, file_cluster_15: 14.719
- **Magnitude:** 4517.46 | **LOC:** 9761 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 18.8%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **39**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.2%), Mutation Surface (formerly State Flux) (97.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.2%)
- **Documentation Coverage:** 95.6081% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ContextualFailure::diagnoseAsError` **(I/O & Config Routines)** (Impact: 93.8)
  * `AllowTypeOrInstanceMemberFailure::diagnoseAsError` **(Compute Cores)** (Impact: 86.8)
  * `MissingMemberFailure::diagnoseUnsafeCxxMethod` **(Many-Argument Workhorses)** (Impact: 86.5)
  * `ContextualFailure::getDiagnosticFor` **(Compute Cores)** (Impact: 80.5)
  * `GenericArgumentsMismatchFailure::diagnoseAsError` **(I/O & Config Routines)** (Impact: 73.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 387 instances
* *State Mutation (weighted view):* 1173
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1771`, Structural Keywords (return/def/void/export) `structural_boundaries: 2282`, Calls & Signatures With Arguments `args: 416`, Function Declarations `func_start: 294`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 399`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 15`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 259`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 211`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 108):` CSDiagnostics.h, MiscDiagnostics.h, TypeCheckAvailability.h, TypeCheckConcurrency.h, TypeCheckProtocol.h, TypeCheckType.h, TypoCorrection.h, ArrayRef.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Serialization/DeserializeSIL.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.639)
- **Top Global Matches:** file_cluster_6: 7.639, file_cluster_4: 8.323, file_cluster_15: 15.799
- **Magnitude:** 4319.62 | **LOC:** 5555 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 27.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 0.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (60.2%)
- **Documentation Coverage:** 84.6939% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SILDeserializer::readSILInstruction` **(Many-Argument Workhorses)** (Impact: 1371.7)
  * `SILDeserializer::readSILFunctionChecked` **(Many-Argument Workhorses)** (Impact: 457.8)
  * `SILDeserializer::SILDeserializer` **(Many-Argument Workhorses)** (Impact: 144.1)
  * `SILDeserializer::readGlobalVar` **(Many-Argument Workhorses)** (Impact: 96.6)
  * `SILDeserializer::readWitnessTableEntries` **(Many-Argument Workhorses)** (Impact: 54.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 409 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 1323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1007`, Structural Keywords (return/def/void/export) `structural_boundaries: 703`, Calls & Signatures With Arguments `args: 1141`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 505`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 179`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 87):` BCReadingExtras.h, DeserializationErrors.h, DeserializeSIL.h, ModuleFile.h, SILFormat.h, SILSerializationFunctionBuilder.h, SerializationFormat.h, Statistic.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Serialization/Deserialization.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.51)
- **Top Global Matches:** file_cluster_4: 6.51, file_cluster_6: 10.644, file_cluster_15: 12.263
- **Magnitude:** 4293.94 | **LOC:** 9639 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 27.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **48**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (64.9%), Guard Balance (formerly Safety Score) (56.7%)
- **Documentation Coverage:** 82.7434% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ModuleFile::resolveCrossReference` **(Many-Argument Workhorses)** (Impact: 365.6)
  * `DeclDeserializer::deserializeDeclCommon` **(I/O & Config Routines)** (Impact: 193.9)
  * `ModuleFile::finishNormalConformance` **(Many-Argument Workhorses)** (Impact: 134.7)
  * `deserializeAnyFunc` **(Many-Argument Workhorses)** (Impact: 115.7)
  * `filterValues` **(Many-Argument Workhorses)** (Impact: 83.8)
    * *Intent:* /// Remove values from \p values that don't match the expected type or module. /// /// Any of \p exp...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 417 instances
* *State Mutation (weighted view):* 1302
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1372`, Structural Keywords (return/def/void/export) `structural_boundaries: 1511`, Calls & Signatures With Arguments `args: 871`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 468`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 122`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`, Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 77`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 110):` BCReadingExtras.h, DeclTypeRecordNodes.def, DeserializationErrors.h, ModuleFile.h, ModuleFormat.h, Attr.h, DeclTemplate.h, AttributeCommonInfo.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/IRGen/GenCall.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.873)
- **Top Global Matches:** file_cluster_4: 5.873, file_cluster_15: 10.973, file_cluster_6: 11.096
- **Magnitude:** 4232.28 | **LOC:** 7072 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **58**; blast radius 0.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (93.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.1%)
- **Documentation Coverage:** 88.2759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CallEmission::externalizeArguments` **(Many-Argument Workhorses)** (Impact: 131.1)
  * `NativeConventionSchema::mapIntoNative` **(Many-Argument Workhorses)** (Impact: 119.3)
  * `SignatureExpansion::expandExternalSignatureTypes` **(Compute Cores)** (Impact: 97.7)
    * *Intent:* /// Expand the result and parameter types to the appropriate LLVM IR /// types for C, C++ and Object...
  * `irgen::emitAsyncReturn` **(Many-Argument Workhorses)** (Impact: 89.4)
  * `setArgs` **(Many-Argument Workhorses)** (Impact: 84.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 370 instances
* *State Mutation (weighted view):* 1230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 980`, Structural Keywords (return/def/void/export) `structural_boundaries: 1142`, Calls & Signatures With Arguments `args: 851`, Function Declarations `func_start: 273`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 490`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 154`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 241`, Documentation Blocks `doc: 67`, Immutability (const/readonly/final) `immutability_locks: 117`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.056
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 88):` CallEmission.h, ConstantBuilder.h, EntryPointArgumentEmission.h, Explosion.h, GenCall.h, GenCoro.h, GenFunc.h, GenHeap.h...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `lib/IRGen/IRGenSIL.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_4: 7.645, file_cluster_15: 8.133, file_cluster_16: 9.856
- **Magnitude:** 4197.58 | **LOC:** 8722 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 43.8%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **87**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (94.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.0%)
- **Documentation Coverage:** 89.4988% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitEntryPointArgumentsNativeCC` **(Many-Argument Workhorses)** (Impact: 111.3)
    * *Intent:* /// Emit entry point arguments for a SILFunction with the Swift calling /// convention.
  * `IRGenSILFunction::visitFullApplySite` **(Compute Cores)** (Impact: 106.6)
  * `IRGenSILFunction::emitDebugInfoAfterAllocStack` **(Many-Argument Workhorses)** (Impact: 73.2)
    * *Intent:* /// Do not instantiate type metadata in here, since this may allocate on-stack /// packs which will ...
  * `isSafeForMemCpyPeephole` **(Many-Argument Workhorses)** (Impact: 71.6)
  * `LoweredValue::getCallee` **(Many-Argument Workhorses)** (Impact: 70.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 289 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 927
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 978`, Structural Keywords (return/def/void/export) `structural_boundaries: 1610`, Calls & Signatures With Arguments `args: 957`, Function Declarations `func_start: 419`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 349`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 20`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 241`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 89`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 177`, Documentation Blocks `doc: 148`, Immutability (const/readonly/final) `immutability_locks: 111`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 159):` CallEmission.h, EntryPointArgumentEmission.h, Explosion.h, GenArchetype.h, GenBorrow.h, GenBuiltin.h, GenCall.h, GenCast.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/SILGen/SILGenExpr.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_4: 7.296, file_cluster_15: 8.63, file_cluster_16: 10.182
- **Magnitude:** 4026.0 | **LOC:** 7793 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 52.4%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **54**; blast radius 0.047; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Debt Markers (formerly Tech Debt) (91.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.0%)
- **Documentation Coverage:** 89.4161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SILGenModule::emitKeyPathComponentForDecl` **(Many-Argument Workhorses)** (Impact: 271.4)
  * `RValueEmitter::visitKeyPathExpr` **(Many-Argument Workhorses)** (Impact: 92.5)
  * `SILGenFunction::emitOptionalEvaluation` **(Many-Argument Workhorses)** (Impact: 91.0)
  * `convertFunctionRepresentation` **(Many-Argument Workhorses)** (Impact: 87.5)
    * *Intent:* // Change the representation without changing the signature or // abstraction level.
  * `getOrCreateKeyPathEqualsAndHash` **(Many-Argument Workhorses)** (Impact: 78.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 1022
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 774`, Structural Keywords (return/def/void/export) `structural_boundaries: 1221`, Calls & Signatures With Arguments `args: 1232`, Function Declarations `func_start: 272`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 400`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 148`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 190`, Documentation Blocks `doc: 110`, Immutability (const/readonly/final) `immutability_locks: 50`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.047
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 145):` ArgumentScope.h, ArgumentSource.h, Callee.h, Condition.h, Conversion.h, Initialization.h, LValue.h, RValue.h...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `lib/AST/ASTContext.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.379)
- **Top Global Matches:** file_cluster_4: 8.379, file_cluster_12: 8.483, file_cluster_15: 8.927
- **Magnitude:** 3983.26 | **LOC:** 7562 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **435** in-repo importer(s); it depends on **92**; blast radius 0.904; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Mutation Surface (formerly State Flux) (88.5%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.2%)
- **Documentation Coverage:** 89.2583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SILFunctionType::SILFunctionType` **(Many-Argument Workhorses)** (Impact: 249.0)
  * `ASTContext::canImportModuleImpl` **(Many-Argument Workhorses)** (Impact: 100.5)
  * `swift::computeSelfParam` **(Many-Argument Workhorses)** (Impact: 94.2)
  * `SILFunctionType::get` **(Many-Argument Workhorses)** (Impact: 87.5)
  * `ASTContext::getProtocol` **(Compute Cores)** (Impact: 87.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 235 instances
* *Manual Memory Allocation (weighted view):* 91
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 942`, Structural Keywords (return/def/void/export) `structural_boundaries: 1494`, Calls & Signatures With Arguments `args: 811`, Function Declarations `func_start: 376`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 304`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 272`
* *Architecture:* Imports & Includes `import: 102`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 187`, Documentation Blocks `doc: 203`, Immutability (const/readonly/final) `immutability_locks: 288`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.904
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 149):` AbstractConformance.h, ClangTypeConverter.h, ForeignRepresentationInfo.h, RewriteContext.h, SubstitutionMapStorage.h, algorithm, Type.h, dlfcn.h...
  * `Imported By (In-Degree: 435):` (Excluded from Brief to save tokens)

### `lib/IRGen/GenEnum.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.112)
- **Top Global Matches:** file_cluster_15: 7.112, file_cluster_16: 8.745, file_cluster_4: 9.063
- **Magnitude:** 3939.7 | **LOC:** 7879 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **35**; blast radius 0.033; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.2%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 88.5167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EnumImplStrategy::get` **(Many-Argument Workhorses)** (Impact: 79.5)
  * `emitIndirectInitialize` **(Many-Argument Workhorses)** (Impact: 78.1)
  * `MultiPayloadEnumImplStrategy::completeFixedLayout` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `emitValueSwitch` **(Many-Argument Workhorses)** (Impact: 77.7)
  * `MultiPayloadEnumImplStrategy` **(Many-Argument Workhorses)** (Impact: 66.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 775
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 708`, Structural Keywords (return/def/void/export) `structural_boundaries: 1129`, Calls & Signatures With Arguments `args: 1432`, Function Declarations `func_start: 418`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 301`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 15`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 379`, Documentation Blocks `doc: 115`, Immutability (const/readonly/final) `immutability_locks: 417`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 76):` BitPatternBuilder.h, ClassTypeInfo.h, GenDecl.h, GenEnum.h, GenMeta.h, GenProto.h, GenType.h, IRGenDebugInfo.h...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `stdlib/public/runtime/Metadata.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.993)
- **Top Global Matches:** file_cluster_12: 7.993, file_cluster_15: 10.068, file_cluster_4: 10.469
- **Magnitude:** 3784.9 | **LOC:** 8514 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **44**; blast radius 0.048; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (81.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%)
- **Documentation Coverage:** 83.4764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TupleCacheEntry::tryInitialize` **(Many-Argument Workhorses)** (Impact: 84.9)
  * `swift::_swift_addRefCountStringForMetatype` **(Many-Argument Workhorses)** (Impact: 73.7)
  * `findAnyTransitiveMetadata` **(Many-Argument Workhorses)** (Impact: 60.3)
    * *Intent:* /// Search all the metadata that the given type has transitive completeness /// requirements on for ...
  * `swift_cvw_initStructMetadataWithLayoutStringImpl` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `_swift_initClassMetadataImpl` **(Many-Argument Workhorses)** (Impact: 42.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 297 instances
* *State Mutation (weighted view):* 1044
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 698`, Structural Keywords (return/def/void/export) `structural_boundaries: 1565`, Calls & Signatures With Arguments `args: 704`, Function Declarations `func_start: 440`, Class / Struct Declarations `class_start: 57`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 144`, State Mutation `state_mutation: 450`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 59`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 175`, Documentation Blocks `doc: 182`, Immutability (const/readonly/final) `immutability_locks: 901`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.048
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 72):` CompatibilityOverride.h, CompatibilityOverrideIncludePath.h, BytecodeLayouts.h, ErrorObject.h, ExistentialMetadataImpl.h, GenericCacheEntry.h, MetadataCache.h, ObjCRuntimeGetImageNameFromClass.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `lib/SIL/IR/SILFunctionType.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.643)
- **Top Global Matches:** file_cluster_4: 5.643, file_cluster_6: 9.807, file_cluster_15: 11.713
- **Magnitude:** 3693.42 | **LOC:** 5658 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **32**; blast radius 0.103; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.9%)
- **Documentation Coverage:** 77.4869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSILFunctionType` **(Many-Argument Workhorses)** (Impact: 276.1)
    * *Intent:* /// reabstracted to the most general type, which means that we'd /// expect the wrong abstraction co...
  * `getAutoDiffPullbackType` **(Many-Argument Workhorses)** (Impact: 128.1)
    * *Intent:* /// Returns the pullback type for the given original function type, parameter /// indices, and resul...
  * `getNativeSILFunctionType` **(Many-Argument Workhorses)** (Impact: 121.5)
  * `swift::buildSILFunctionThunkType` **(Many-Argument Workhorses)** (Impact: 118.8)
    * *Intent:* /// Build the type of a function transformation thunk.
  * `areABICompatibleParamsOrReturns` **(Many-Argument Workhorses)** (Impact: 118.5)
    * *Intent:* // TODO: We should compare generic signatures. Class and witness methods // allow variance in "self"...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 230 instances
* *State Mutation (weighted view):* 753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 894`, Structural Keywords (return/def/void/export) `structural_boundaries: 903`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 189`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 293`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 14`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 161`, Documentation Blocks `doc: 159`, Immutability (const/readonly/final) `immutability_locks: 209`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.103
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 83):` ASTContext.h, Attr.h, DeclCXX.h, DeclObjC.h, CocoaConventions.h, CommandLine.h, Compiler.h, Debug.h...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `stdlib/public/core/StringIndexValidation.swift` (SWIFT) | Magnitude: 95.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Documentation Blocks (doc: 62), Calls & Signatures With Arguments (args: 23)
- `test/SILGen/objc_thunks.swift` (SWIFT) | Magnitude: 61.2 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Calls & Signatures With Arguments (args: 33), Function Declarations (func_start: 27)
- `utils/swift-dev-utils/Sources/CrashReduce/Cleanup.swift` (SWIFT) | Magnitude: 72.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 20), Branches & Conditionals (branch: 18)
- `test/Serialization/Inputs/def_explicit_lifetime_dependence.swift` (SWIFT) | Magnitude: 61.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Public / Exported Surface (api: 23), Decorators, Annotations & Attributes (decorators: 22)
- `test/SILOptimizer/definite_init_actor.swift` (SWIFT) | Magnitude: 263.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Async & Concurrency (concurrency: 41), Calls & Signatures With Arguments (args: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `validation-test/SILOptimizer/issue-71495.swift` (SWIFT) | Magnitude: 7.06 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 5), Variable Declarations (core_var_decl: 5)
- `benchmark/single-source/DictionaryRemove.swift` (SWIFT) | Magnitude: 25.34 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 9)
- `unittests/Basic/DemangleTest.cpp` (CPP) | Magnitude: 17.14 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `unittests/Basic/TransformRangeTest.cpp` (CPP) | Magnitude: 74.44 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), State Mutation (state_mutation: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 21)
- `test/embedded/concurrency-discardingtaskgroup.swift` (SWIFT) | Magnitude: 22.68 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 12), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/SILOptimizer/SemanticARC/Context.h` (CPP) | Magnitude: 35.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Documentation Blocks (doc: 38), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `test/attr/accessibility_proto.swift` (SWIFT) | Magnitude: 85.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 118), Space Indentation (indent_spaces: 70), Class / Struct Declarations (class_start: 52), Public / Exported Surface (api: 51)
- `include/swift/AST/ASTBridgingImpl.h` (CPP) | Magnitude: 537.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 219), Function Declarations (func_start: 217), Public / Exported Surface (api: 204)
- `include/swift/AST/TypeExpansionContext.h` (CPP) | Magnitude: 57.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Pointers & Addressing (pointers: 27), Function Declarations (func_start: 20)
- `test/IRGen/trap-function.swift` (SWIFT) | Magnitude: 10.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/decl/var/lazy_properties.swift` (SWIFT) | Magnitude: 31.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 113), Space Indentation (indent_spaces: 113), Variable Declarations (core_var_decl: 56), snake_case Names (design_snake_case: 27)
- `include/swift/Markup/AST.h` (CPP) | Magnitude: 213.1 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Structural Keywords (return/def/void/export) (structural_boundaries: 178), Calls & Signatures With Arguments (args: 154), Immutability (const/readonly/final) (immutability_locks: 131)
- `include/swift/SIL/Test.h` (CPP) | Magnitude: 12.34 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Space Indentation (indent_spaces: 33), Pointers & Addressing (pointers: 22)
- `test/SourceKit/CodeFormat/indent-closure.swift` (SWIFT) | Magnitude: 22.86 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 13)
- `lib/Sema/DerivedConformance/DerivedConformanceCaseIterable.cpp` (CPP) | Magnitude: 30.72 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Pointers & Addressing (pointers: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Calls & Signatures With Arguments (args: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/AutoDiff/validation-test/closure_specialization/multi_bb_bte.swift` (SWIFT) | Magnitude: 29.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Math & Scientific Calls (scientific: 15), Variable Declarations (core_var_decl: 11)
- `test/IRGen/typed_allocation.swift` (SWIFT) | Magnitude: 20.76 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 5), State Mutation (state_mutation: 5)
- `benchmark/single-source/CountAlgo.swift` (SWIFT) | Magnitude: 11.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `test/NameLookup/member_import_visibility_public_module_name.swift` (SWIFT) | Magnitude: 3.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Imports & Includes (import: 3), Public / Exported Surface (api: 2)
- `stdlib/public/core/Equatable.swift` (SWIFT) | Magnitude: 23.74 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 225), Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `include/swift/SIL/SILAllocated.h` (CPP) | Magnitude: 3.66 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 10), Pointers & Addressing (pointers: 8), Documentation Blocks (doc: 7)
- `test/multifile/Inputs/objc-escape/Escaper.h` (OBJECTIVE-C) | Magnitude: 3.2 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `stdlib/private/StdlibUnittestFoundationExtras/UnavailableFoundationMethodThunks.mm` (OBJECTIVE-C) | Magnitude: 7.32 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Pointers & Addressing (pointers: 3), Calls & Signatures With Arguments (args: 2)
- `test/Sema/diag_unowned_immediate_deallocation.swift` (SWIFT) | Magnitude: 154.62 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 126), State Mutation (state_mutation: 106), Variable Declarations (core_var_decl: 95)
- `test/stdlib/Inputs/ObjCEvilClassInitialization/EvilClass.m` (OBJECTIVE-C) | Magnitude: 4.3 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Function Declarations (func_start: 2), Public / Exported Surface (api: 2), Pointers & Addressing (pointers: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `stdlib/private/SwiftPrivateThreadExtras/ThreadBarriers.swift` (SWIFT) | Magnitude: 76.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Pointers & Addressing (pointers: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Locks & Synchronization (sync_locks: 25)
- `validation-test/SILOptimizer/gh70234.swift` (SWIFT) | Magnitude: 3.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `validation-test/SILOptimizer/rdar162922634.swift` (SWIFT) | Magnitude: 1.68 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `lib/SILGen/Scope.cpp` (CPP) | Magnitude: 53.28 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 11), Pointers & Addressing (pointers: 10)
- `test/Interop/Cxx/foreign-reference/member-inheritance.swift` (SWIFT) | Magnitude: 11.36 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 23), Pointers & Addressing (pointers: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `benchmark/single-source/RangeContains.swift` (SWIFT) | Magnitude: 50.54 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Branches & Conditionals (branch: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 9)
- `SwiftCompilerSources/Sources/Optimizer/FunctionPasses/EmbeddedWitnessCallSpecialization.swift` (SWIFT) | Magnitude: 15.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Documentation Blocks (doc: 34), Space Indentation (indent_spaces: 34), Variable Declarations (core_var_decl: 7), Branches & Conditionals (branch: 6)
- `stdlib/public/RuntimeModule/Context.swift` (SWIFT) | Magnitude: 601.2 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 969), Structural Keywords (return/def/void/export) (structural_boundaries: 358), State Mutation (state_mutation: 117), Calls & Signatures With Arguments (args: 113)
- `SwiftCompilerSources/Sources/Optimizer/Utilities/ControlFlowUtils.swift` (SWIFT) | Magnitude: 49.42 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Documentation Blocks (doc: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 18)
- `stdlib/public/core/DictionaryVariant.swift` (SWIFT) | Magnitude: 139.84 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 368), Structural Keywords (return/def/void/export) (structural_boundaries: 169), Decorators, Annotations & Attributes (decorators: 65), Variable Declarations (core_var_decl: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `lib/IRGen/BitPatternReader.h` (CPP) | Magnitude: 17.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 27), Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 5)
- `validation-test/compiler_crashers_fixed/28064-swift-stmtconditionelement-walk.swift` (SWIFT) | Magnitude: 10.52 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1), Class / Struct Declarations (class_start: 1)
- `test/Interop/Cxx/enum/Inputs/nested-enums.h` (CPP) | Magnitude: 17.94 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 16), Class / Struct Declarations (class_start: 6), Variable Declarations (core_var_decl: 5)
- `validation-test/compiler_crashers_fixed/28377-swift-expr-walk.swift` (SWIFT) | Magnitude: 10.52 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Branches & Conditionals (branch: 1), Class / Struct Declarations (class_start: 1)
- `include/swift/ABI/ObjectFile.h` (CPP) | Magnitude: 34.36 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Defensive Checks (assert/try/guards) (safety: 14), Documentation Blocks (doc: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tools/SourceKit/tools/sourcekitd-test/TestOptions.h` (CPP) | Magnitude: 0.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Variable Declarations (core_var_decl: 24), PascalCase Names (design_pascal_case: 20), Documentation Blocks (doc: 9)
- `unittests/Sema/SolutionFilteringTests.cpp` (CPP) | Magnitude: 32.84 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), State Mutation (state_mutation: 24), Test Assertions (test: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `test/IRGen/enum_function_payload.swift` (SWIFT) | Magnitude: 17.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 4), State Mutation (state_mutation: 2)
- `test/Interop/Cxx/templates/member-templates.swift` (SWIFT) | Magnitude: 16.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 9), Pointers & Addressing (pointers: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `validation-test/compiler_crashers_fixed/00791-swift-type-walk.swift` (SWIFT) | Magnitude: 30.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Class / Struct Declarations (class_start: 10), Variable Declarations (core_var_decl: 4), Short Names (design_short_vars: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/Sema/TypeOfReference.cpp` (CPP) | Magnitude: 2004.0 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2171), Pointers & Addressing (pointers: 772), Structural Keywords (return/def/void/export) (structural_boundaries: 525), Branches & Conditionals (branch: 469)
- `lib/Macros/Sources/ObservationMacros/Extensions.swift` (SWIFT) | Magnitude: 109.7 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Branches & Conditionals (branch: 72), Defensive Checks (assert/try/guards) (safety: 22)
- `lib/Driver/Action.cpp` (CPP) | Magnitude: 40.88 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 33), Space Indentation (indent_spaces: 17), Function Declarations (func_start: 16), Unreferenced Definitions (unreferenced_by_name: 16)
- `lib/ASTGen/Sources/ASTGen/Types.swift` (SWIFT) | Magnitude: 262.02 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 492), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Branches & Conditionals (branch: 80), Variable Declarations (core_var_decl: 70)
- `include/swift/Basic/SuccessorMap.h` (CPP) | Magnitude: 261.28 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Pointers & Addressing (pointers: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 59), State Mutation (state_mutation: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `test/stdlib/Inputs/NSSlowString/NSSlowString.m` (OBJECTIVE-C) | Magnitude: 25.26 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Explicit Casts & Conversions (explicit_casts: 10), Public / Exported Surface (api: 7), Tab Indentation (indent_tabs: 7)
- `stdlib/include/llvm/Support/PointerLikeTypeTraits.h` (CPP) | Magnitude: 22.06 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 93), Space Indentation (indent_spaces: 48), Pointers & Addressing (pointers: 27), Calls & Signatures With Arguments (args: 25)
- `validation-test/compiler_crashers_fixed/00417-swift-constraints-constraintsystem-gettypeofmemberreference.swift` (SWIFT) | Magnitude: 3.16 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Class / Struct Declarations (class_start: 5), Variable Declarations (core_var_decl: 4), Short Names (design_short_vars: 4)
- `include/swift/Threading/ThreadLocalStorage.h` (CPP) | Magnitude: 43.22 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Pointers & Addressing (pointers: 28), Calls & Signatures With Arguments (args: 23)
- `test/IRGen/Inputs/objc_protocol_sendable.h` (OBJECTIVE-C) | Magnitude: 13.08 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Generics & Type Parameters (generics: 2), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/SIL/IR/SILDeclRef.cpp` (CPP) | Magnitude: 1006.88 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1266), Structural Keywords (return/def/void/export) (structural_boundaries: 499), Branches & Conditionals (branch: 471), Pointers & Addressing (pointers: 393)
- `lib/IDE/CodeCompletionResultBuilder.cpp` (CPP) | Magnitude: 150.02 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Pointers & Addressing (pointers: 59), Calls & Signatures With Arguments (args: 55), Branches & Conditionals (branch: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `include/swift/Demangling/TypeLookupError.h` (CPP) | Magnitude: 79.3 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Documentation Blocks (doc: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Pointers & Addressing (pointers: 37)
- `validation-test/compiler_crashers_fixed/01824-swift-typebase-getcanonicaltype.swift` (SWIFT) | Magnitude: 14.68 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Generics & Type Parameters (generics: 1)
- `test/expr/closure/implicit_weak_to_strong_captures.swift` (SWIFT) | Magnitude: 61.64 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Calls & Signatures With Arguments (args: 65), Variable Declarations (core_var_decl: 57), Closures & Lambdas (closures: 40)
- `stdlib/public/Concurrency/AsyncStream.cpp` (CPP) | Magnitude: 7.3 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Locks & Synchronization (sync_locks: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 6), Calls & Signatures With Arguments (args: 5)
- `stdlib/public/SwiftShims/swift/shims/LibcOverlayShims.h` (CPP) | Magnitude: 32.8 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Preprocessor Directives & Macros (macros: 29), Space Indentation (indent_spaces: 23), Function Declarations (func_start: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `lib/Sema/TypeCheckGeneric.cpp` (CPP) | Magnitude: 814.62 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 871), Pointers & Addressing (pointers: 330), Branches & Conditionals (branch: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 206)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `test/ModuleInterface/Inputs/existential-any-ignore-missing-in-interface.swiftinterface` (SWIFT) | Magnitude: 23.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 10), Branches & Conditionals (branch: 7), Space Indentation (indent_spaces: 6)
- `lib/SILOptimizer/Mandatory/MoveOnlyTempAllocationFromLetTester.cpp` (CPP) | Magnitude: 12.74 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Pointers & Addressing (pointers: 6)
- `stdlib/public/Concurrency/AsyncFlatMapSequence.swift` (SWIFT) | Magnitude: 203.42 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Documentation Blocks (doc: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Async & Concurrency (concurrency: 38)
- `lib/SILOptimizer/UtilityPasses/RCIdentityDumper.cpp` (CPP) | Magnitude: 31.8 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Pointers & Addressing (pointers: 12), Documentation Blocks (doc: 8)
- `lib/SILOptimizer/UtilityPasses/EpilogueRetainReleaseMatcherDumper.cpp` (CPP) | Magnitude: 10.24 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `lib/Sema/CSBindings.cpp` -> Churn: **93.02%** | Cog Load: 43.9588% | Debt: 94.8506%
- `lib/ClangImporter/ClangImporter.cpp` -> Churn: **92.09%** | Cog Load: 58.09% | Debt: 98.5523%
- `utils/build.ps1` -> Churn: **92.09%** | Cog Load: 65.6745% | Debt: 10.4912%
- `lib/Sema/CSSimplify.cpp` -> Churn: **88.72%** | Cog Load: 58.4905% | Debt: 52.888%
- `lib/Sema/TypeCheckConcurrency.cpp` -> Churn: **86.55%** | Cog Load: 17.6598% | Debt: 58.4322%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/Parse/Lexer.cpp` -> **Rintaro Ishizaki** (100.0% isolated ownership) | Magnitude: 2892.06
- `lib/ClangImporter/ImportName.cpp` -> **Gabor Horvath** (83.3% isolated ownership) | Magnitude: 2308.32
- `test/Concurrency/transfernonsendable.swift` -> **Michael Gottesman** (83.3% isolated ownership) | Magnitude: 2226.04
- `test/SILOptimizer/moveonly_objectchecker_diagnostics.swift` -> **Aidan Hall** (100.0% isolated ownership) | Magnitude: 2040.58
- `lib/IRGen/TypeLayout.cpp` -> **Dario Rexin** (100.0% isolated ownership) | Magnitude: 1942.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `stdlib/public/core/Assert.swift` -> **Severity: 1628.49** (Blast Radius: 29.696 * Doc Risk: 54.8387%)
- `stdlib/public/core/Builtin.swift` -> **Severity: 572.689** (Blast Radius: 11.63 * Doc Risk: 49.2424%)
- `stdlib/public/core/Availability.swift` -> **Severity: 529.125** (Blast Radius: 8.466 * Doc Risk: 62.5%)
- `stdlib/public/core/StringCreate.swift` -> **Severity: 458.0** (Blast Radius: 4.58 * Doc Risk: 100.0%)
- `stdlib/public/core/EmbeddedRuntime.swift` -> **Severity: 453.004** (Blast Radius: 4.844 * Doc Risk: 93.5185%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14163 literal sites + 1259 sites through wrappers = 15422
- **`memory_alloc`:** 4584 literal sites + 273 sites through wrappers = 4857
- **`panics_and_aborts`:** 6920 literal sites + 546 sites through wrappers = 7466

- `dump` (function, debug_prints, primitive): 258 call sites in 1 files -- `validation-test/Runtime/enum-multipayload-emptycase-storetag.swift`
- `B` (function, debug_prints, primitive): 123 call sites in 57 files -- `test/IRGen/Inputs/single-module-num-threads-2.swift`
- `expectCrashLater` (function, debug_prints, primitive): 115 call sites in 23 files -- `stdlib/private/StdlibUnittest/StdlibUnittest.swift`
- `_abstract` (function, panics_and_aborts, primitive): 45 call sites in 1 files -- `stdlib/public/core/ExistentialCollection.swift`
- `printOffset` (function, debug_prints, primitive): 43 call sites in 1 files -- `test/SILOptimizer/keypath_offset.swift`
- `throwingFn` (function, panics_and_aborts, primitive): 41 call sites in 1 files -- `test/Profiler/coverage_errors_exec.swift`
- `genericPrintFunction` (function, debug_prints, primitive): 35 call sites in 2 files -- `test/Interop/SwiftToCxx/generics/generic-function-in-cxx.swift`
- `readFile` (function, panics_and_aborts, primitive): 33 call sites in 14 files -- `utils/gen-unicode-data/Sources/GenUtils/Files.swift`
- `LOG` (macro, memory_alloc, via LOG_SECTION): 32 call sites in 2 files -- `stdlib/public/runtime/GenericMetadataBuilder.cpp`
- `SWIFT_LAZY_CONSTANT` (macro, memory_alloc, primitive): 28 call sites in 12 files -- `include/swift/Basic/Lazy.h`
- `p` (function, debug_prints, primitive): 27 call sites in 1 files -- `test/Concurrency/async_task_escalate_priority.swift`
- `useP` (function, debug_prints, primitive): 27 call sites in 1 files -- `test/SILOptimizer/specialize_opaque_type_archetypes.swift`
*(+584 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 464814 call pairs -- scoped 53.7%, unique 2.3%, ambiguous 26.8%, external 17.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 354799 | 57.3% | 0.7% | 25.1% | 16.9% |
| swift | 98207 | 43.7% | 8.0% | 34.8% | 13.5% |
| python | 8486 | 29.0% | 0.0% | 12.8% | 58.2% |
| objective-c | 1658 | 29.2% | 9.7% | 20.3% | 40.9% |
| shell | 524 | 21.2% | 0.0% | 0.0% | 78.8% |
| powershell | 501 | 55.3% | 0.0% | 0.0% | 44.7% |
| c | 420 | 32.9% | 19.8% | 5.0% | 42.4% |
| yacc | 173 | 0.0% | 33.5% | 17.3% | 49.1% |
| javascript | 23 | 13.0% | 0.0% | 0.0% | 87.0% |
| ruby | 23 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 13967 source files by call graph, 2396 headers by include count, 10276 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/AST/Decl.cpp` | 386 (+83 possible) | 2271 | 3255 |
| `lib/AST/ASTContext.cpp` | 254 (+200 possible) | 801 | 1503 |
| `lib/Basic/Assertions.cpp` | 251 (+11 possible) | 856 | 2311 |
| `lib/AST/DeclContext.cpp` | 224 (+122 possible) | 1101 | 2027 |
| `lib/AST/Type.cpp` | 195 (+82 possible) | 651 | 1146 |

| Header | Files that include it |
|---|---|
| `include/swift/Basic/Assertions.h` | 741 |
| `include/swift/AST/ASTContext.h` | 313 |
| `include/swift/AST/Decl.h` | 305 |
| `include/swift/Basic/LLVM.h` | 247 |
| `include/swift/RemoteInspection/RuntimeHeaders/llvm/Support/raw_ostream.h` | 240 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| llvm | 649 | 1516 | 0 |
| clang | 148 | 410 | 0 |
| Foundation | 134 | 134 | 0 |
| swift | 20 | 20 | 0 |
| ObjectiveC | 16 | 16 | 0 |
| SourceKit | 6 | 6 | 0 |
| CoreFoundation | 4 | 4 | 0 |
| Categories_A | 3 | 3 | 0 |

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
