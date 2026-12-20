# ARCHITECTURAL_BRIEF: serenity
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/SerenityOS/serenity.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 13271 analyzed artifact(s), 1083920 LOC.
- **Load-bearing artifact:** `AK/StdShim.h` -- 1899 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Ports/AvailablePorts.md` -- pulls in 358 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Userland/Libraries/LibWeb/CSS/Parser/Parser.cpp` at magnitude 5629.18 (structural weight, not risk).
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
| Total Artifacts | 18572 |
| Analyzed Artifacts (Scanned) | 13271 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5301 |
| Total LOC | 1083920 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.5% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5176 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1099 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 27.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 114 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 7398 | 933402 | 55.7% |
| HTML | 1795 | 46463 | 13.5% |
| PLAINTEXT | 1560 | 16 | 11.8% |
| JAVASCRIPT | 1116 | 58202 | 8.4% |
| MARKDOWN | 604 | 0 | 4.6% |
| SHELL | 431 | 11394 | 3.2% |
| JSON | 168 | 20397 | 1.3% |
| OBJECTIVE-C | 45 | 6061 | 0.3% |
| XML | 37 | 0 | 0.3% |
| PYTHON | 34 | 3960 | 0.3% |
| ASSEMBLY | 21 | 1519 | 0.2% |
| YAML | 19 | 1044 | 0.1% |
| CSS | 19 | 1109 | 0.1% |
| GLSL | 10 | 46 | 0.1% |
| SQLITE | 6 | 110 | 0.0% |
| NIX | 3 | 107 | 0.0% |
| DOCKERFILE | 2 | 50 | 0.0% |
| LUA | 2 | 28 | 0.0% |
| MAKEFILE | 1 | 12 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 13266 |
| cp1252 | cp1252-fallback | 1 |
| latin-1 | latin-1-fallback | 1 |
| unknown | unknown | 1 |
| utf-16-be | utf-16-heuristic | 1 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Declarative / Non-Code 17%, Large Core Modules (3) 12%, Interface Declarations Files 8%, Parameter Forwarders Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 11106 | 83.7% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2160 | 16.3% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5301*

**Composition by Extension & Reason:**
- `.png`: 3035x Excluded (Explicitly Denied Extension: '.png')
- `.patch`: 472x Excluded (Unsupported Extension: '.patch'), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.idl`: 429x Excluded (Unsupported Extension: '.idl')
- `.txt`: 159x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2092 LOC)
- `.gn`: 138x Excluded (Unsupported Extension: '.gn'), 6x Excluded (ignored directory: build)
- `.gml`: 133x Excluded (Unsupported Extension: '.gml')
- `.jbig2`: 107x Excluded (Unsupported Extension: '.jbig2')
- `.af`: 71x Excluded (Unsupported Extension: '.af')
- `.ini`: 55x Excluded (Unsupported Extension: '.ini'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.font`: 51x Excluded (Unsupported Extension: '.font')
- `no_extension`: 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (Binary Format Detected), 8x Unsupported Format (.undeterminable)
- `.jp2`: 45x Excluded (Unsupported Extension: '.jp2')
- `.tiff`: 44x Excluded (Explicitly Denied Extension: '.tiff')
- `.ipc`: 36x Excluded (Unsupported Extension: '.ipc')
- `.pdf`: 32x Excluded (Explicitly Denied Extension: '.pdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.7 | 3.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.3 | 28.2 | 39.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 26.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 9.3 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24621 | 3301 | 4 | `Userland/Libraries/LibJS/Parser.cpp` |
| cleanup | 1380 | 622 | 0 | `Userland/Libraries/LibGUI/VimEditingEngine.cpp` |
| guards | 95404 | 6274 | 18 | `Userland/Libraries/LibJS/AST.h` |
| danger | 3831 | 1022 | 0 | `Kernel/API/Syscall.h` |
| concurrency | 2429 | 576 | 0 | `Userland/Libraries/LibC/pthread_integration.cpp` |
| connectivity | 16805 | 3757 | 3 | `Userland/Libraries/LibWeb/CSS/ComputedValues.h` |
| io | 4592 | 1634 | 1 | `Base/res/html/misc/welcome.html` |
| crypto | 1 | 1 | 0 | `Meta/download_file.py` |
| ipc | 590 | 183 | 0 | `Kernel/Bus/USB/xHCI/xHCIController.cpp` |
| time | 662 | 66 | 0 | `Userland/Libraries/LibJS/Tests/builtins/Date/Date.parse.js` |
| serialization | 174 | 66 | 0 | `Base/usr/share/Spreadsheet/runtime.js` |
| regex | 439 | 79 | 0 | `Userland/Libraries/LibJS/Tests/builtins/String/String.prototype.replace.js` |
| events | 2298 | 556 | 0 | `Userland/Libraries/LibJS/Bytecode/ASTCodegen.cpp` |
| tests | 33694 | 1976 | 2 | `Userland/Libraries/LibJS/Tests/builtins/Intl/NumberFormat/NumberFormat.prototype.format.js` |
| docs | 668 | 249 | 0 | `Userland/Libraries/LibGfx/ImageFormats/JPEGXLLoader.cpp` |
| debt | 8479 | 1921 | 1 | `Userland/Libraries/LibJS/Bytecode/Op.h` |
| mutation | 211802 | 8471 | 36 | `Userland/Libraries/LibWeb/CSS/Parser/Parser.cpp` |
| dead_code | 30838 | 3856 | 6 | `Userland/Libraries/LibShell/AST.cpp` |
| credential | 379 | 345 | 0 | `Ports/xash3d-fwgs/package.sh` |
| threat | 667 | 54 | 0 | `Userland/Libraries/LibJS/Tests/builtins/Intl/NumberFormat/NumberFormat.prototype.format.js` |
| ml_ai | 860 | 168 | 0 | `Tests/LibWeb/Screenshot/svg-stroke-styles.html` |
| ui | 1970 | 617 | 0 | `Base/res/html/misc/display-grid.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Base/res/html/misc/welcome.html` (Hits: 306)
- `Tests/LibCompress/brotli-test-files/happy3rd.html` (Hits: 208)
- `Kernel/Net/NetworkTask.cpp` (Hits: 132)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **StdShim.h** (`AK/StdShim.h`) — 1899 inbound connections
2. **WebPSharedLossless.h** (`Userland/Libraries/LibGfx/ImageFormats/WebPSharedLossless.h`) — 1648 inbound connections
3. **Format.h** (`AK/Format.h`) — 1488 inbound connections
4. **Error.h** (`AK/Error.h`) — 1399 inbound connections
5. **String.h** (`AK/String.h`) — 1019 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **AvailablePorts.md** (`Ports/AvailablePorts.md`) — 358 outbound dependencies
2. **Document.cpp** (`Userland/Libraries/LibWeb/DOM/Document.cpp`) — 130 outbound dependencies
3. **Intrinsics.cpp** (`Userland/Libraries/LibJS/Runtime/Intrinsics.cpp`) — 126 outbound dependencies
4. **ElementFactory.cpp** (`Userland/Libraries/LibWeb/DOM/ElementFactory.cpp`) — 109 outbound dependencies
5. **GlobalObject.cpp** (`Userland/Libraries/LibJS/Runtime/GlobalObject.cpp`) — 79 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `BytecodeInterpreter::interpret_instruction` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibWasm/AbstractMachine/BytecodeInterpreter.cpp`) -> Impact: **1036.5** | LOC: 1250
- `Parser::basic_parse` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibURL/Parser.cpp`) -> Impact: **885.2** | LOC: 950
  * *Intent:* // https://url.spec.whatwg.org/#concept-basic-url-parser
- `generate_to_cpp` **(Many-Argument Workhorses)** (@ `Meta/Lagom/Tools/CodeGenerators/LibWeb/BindingsGenerator/IDLGenerators.cpp`) -> Impact: **856.7** | LOC: 1053
- `Instruction::to_byte_string_internal` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibDisassembly/x86/Instruction.cpp`) -> Impact: **727.7** | LOC: 870
- `Instruction::parse` **(Compute Cores)** (@ `Userland/Libraries/LibWasm/Parser/Parser.cpp`) -> Impact: **666.4** | LOC: 629
- `Parser::parse_css_value` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibWeb/CSS/Parser/Parser.cpp`) -> Impact: **456.0** | LOC: 360
- `build_in_table` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibDisassembly/x86/Instruction.cpp`) -> Impact: **421.7** | LOC: 179
- `Lexer::lex_impl` **(Compute Cores)** (@ `Userland/Libraries/LibCpp/Lexer.cpp`) -> Impact: **407.9** | LOC: 578
- `Lexer::lex_impl` **(Compute Cores)** (@ `Userland/Libraries/LibGLSL/Lexer.cpp`) -> Impact: **395.2** | LOC: 551
- `Type1FontProgram::parse_glyph` **(Many-Argument Workhorses)** (@ `Userland/Libraries/LibPDF/Fonts/Type1FontProgram.cpp`) -> Impact: **390.1** | LOC: 600

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Userland/Libraries/LibGUI` | 256 | 23282.58 | 20.01% | 41.64% |
| `AK` | 231 | 23167.76 | 24.88% | 24.78% |
| `Userland/Libraries/LibGfx/ImageFormats` | 99 | 22264.34 | 30.5% | 32.11% |
| `Userland/Utilities` | 224 | 22040.3 | 29.02% | 33.48% |
| `Userland/Libraries/LibJS/Runtime` | 325 | 18746.46 | 13.39% | 41.22% |
| `Userland/Libraries/LibWeb/HTML` | 403 | 17502.48 | 8.13% | 47.59% |
| `Userland/Libraries/LibWeb/Layout` | 95 | 11387.56 | 15.06% | 41.65% |
| `Userland/Libraries/LibC` | 131 | 11367.42 | 19.89% | 32.95% |
| `Userland/Libraries/LibShell` | 26 | 11177.38 | 23.68% | 39.3% |
| `Userland/Libraries/LibWeb/CSS` | 150 | 11016.74 | 11.33% | 41.29% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `AK/BitStream.h` -> **100.0%** Exposure
- `AK/JsonObject.cpp` -> **100.0%** Exposure
- `AK/MemoryStream.cpp` -> **100.0%** Exposure
- `AK/NumericLimits.h` -> **100.0%** Exposure
- `AK/Result.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `AK/BigIntBase.h` -> **100.0%** Exposure
- `AK/BitmapView.h` -> **100.0%** Exposure
- `AK/MemMem.h` -> **100.0%** Exposure
- `AK/OptionParser.cpp` -> **100.0%** Exposure
- `AK/RedBlackTree.h` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Userland/Libraries/LibShell/AST.cpp` -> **296** Orphaned Functions | **0** Duplicates
- `Userland/Libraries/LibWeb/CSS/StyleValues/CSSMathValue.cpp` -> **277** Orphaned Functions | **0** Duplicates
- `Userland/Libraries/LibWeb/DOM/Document.cpp` -> **266** Orphaned Functions | **0** Duplicates
- `Userland/Libraries/LibJS/Bytecode/Op.h` -> **0** Orphaned Functions | **229** Duplicates
- `Userland/Libraries/LibJS/Bytecode/Interpreter.cpp` -> **206** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `Tests/LibCrypto/TestRSA.cpp` -> **99.9998%** Exposure
- `Userland/Libraries/LibCrypto/ASN1/PEM.cpp` -> **99.9925%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `372` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `41666` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Userland/Libraries/LibWeb/CSS/Parser/Parser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.722)
- **Top Global Matches:** file_cluster_6: 8.722, file_cluster_8: 10.036, file_cluster_4: 16.2
- **Magnitude:** 5629.18 | **LOC:** 9504 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **78**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.4%), Mutation Surface (formerly State Flux) (92.5%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (39.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parser::parse_css_value` **(Many-Argument Workhorses)** (Impact: 456.0)
  * `Parser::parse_css_value_for_properties` **(Compute Cores)** (Impact: 223.0)
  * `Parser::substitute_attr_function` **(Many-Argument Workhorses)** (Impact: 170.8)
    * *Intent:* // https://drafts.csswg.org/css-values-5/#attr-substitution
  * `Parser::convert_to_font_face_rule` **(Compute Cores)** (Impact: 151.9)
  * `Parser::parse_position_value` **(Many-Argument Workhorses)** (Impact: 126.9)
    * *Intent:* // https://www.w3.org/TR/css-values-4/#position
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 317 instances
* *State Mutation (weighted view):* 962
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2042`, Structural Keywords (return/def/void/export) `structural_boundaries: 2452`, Calls & Signatures With Arguments `args: 773`, Function Declarations `func_start: 208`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 328`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 54`, Unreferenced Definitions `unreferenced_by_name: 177`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 78`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 161`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 151):` CharacterTypes.h, Debug.h, GenericLexer.h, QuickSort.h, SourceLocation.h, TemporaryChange.h, CSSFontFaceRule.h, CSSImportRule.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `Base/etc/shadow` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Userland/Libraries/LibJS/Parser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.114)
- **Top Global Matches:** file_cluster_6: 8.114, file_cluster_8: 11.273, file_cluster_4: 15.028
- **Magnitude:** 3493.78 | **LOC:** 5193 | **CtrlFlow:** 37.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **9**; blast radius 0.05; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Debt Markers (formerly Tech Debt) (85.2%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (59.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parser::parse_class_expression` **(Compute Cores)** (Impact: 191.0)
  * `Parser::parse_secondary_expression` **(Many-Argument Workhorses)** (Impact: 156.7)
  * `Parser::parse_binding_pattern` **(Many-Argument Workhorses)** (Impact: 153.8)
  * `Parser::parse_export_statement` **(Compute Cores)** (Impact: 116.9)
  * `~ScopePusher` **(I/O & Config Routines)** (Impact: 84.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 242 instances
* *State Mutation (weighted view):* 784
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1145`, Structural Keywords (return/def/void/export) `structural_boundaries: 868`, Calls & Signatures With Arguments `args: 557`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 300`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 106`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 273`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 43):` Array.h, CharacterTypes.h, HashTable.h, ScopeGuard.h, StdLibExtras.h, TemporaryChange.h, RegExpObject.h, Regex.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGfx/ImageFormats/JPEGXLLoader.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.374)
- **Top Global Matches:** file_cluster_4: 5.374, file_cluster_15: 10.09, file_cluster_6: 11.219
- **Magnitude:** 2450.34 | **LOC:** 3882 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.9%), Complexity Load (formerly Cognitive Load) (50.7%)
- **Documentation Coverage:** 91.9118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_hf_coefficients` **(Many-Argument Workhorses)** (Impact: 83.0)
    * *Intent:* // I.4 - Decoding of quantized HF coefficients
  * `get_properties` **(Many-Argument Workhorses)** (Impact: 82.3)
  * `read_frame_header` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `read_modular_bitstream` **(Compute Cores)** (Impact: 67.0)
  * `dct_select_to_dct_size` **(Compute Cores)** (Impact: 45.1)
    * *Intent:* // NOTE: In the spec, DCT matrices use "matrices order" so DCT16x8 is actually // 16 rows and 8 colu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 304 instances
* *State Mutation (weighted view):* 994
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 502`, Structural Keywords (return/def/void/export) `structural_boundaries: 658`, Calls & Signatures With Arguments `args: 258`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 61`
* *Risk/State:* State Mutation `state_mutation: 386`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 218`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` BitStream.h, ConstrainedStream.h, Debug.h, Endian.h, Enumerate.h, FixedArray.h, String.h, Brotli.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibWeb/DOM/Document.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.12)
- **Top Global Matches:** file_cluster_15: 8.12, file_cluster_4: 9.22, file_cluster_11: 9.468
- **Magnitude:** 2400.84 | **LOC:** 5651 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **119** in-repo importer(s); it depends on **130**; blast radius 0.197; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Document::shared_declarative_refresh_steps` **(Many-Argument Workhorses)** (Impact: 70.1)
    * *Intent:* // https://html.spec.whatwg.org/multipage/semantics.html#shared-declarative-refresh-steps
  * `Document::create_event` **(Compute Cores)** (Impact: 60.2)
    * *Intent:* // https://dom.spec.whatwg.org/#dom-document-createevent
  * `Document::dispatch_events_for_animation_if_necessary` **(Compute Cores)** (Impact: 51.9)
    * *Intent:* // https://www.w3.org/TR/css-animations-2/#event-dispatch
  * `is_valid_name_start_character` **(Compute Cores)** (Impact: 43.4)
    * *Intent:* // https://www.w3.org/TR/xml/#NT-NameStartChar
  * `Document::update_for_history_step_application` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* // https://html.spec.whatwg.org/multipage/browsing-the-web.html#update-document-for-history-step-app...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 636`, Structural Keywords (return/def/void/export) `structural_boundaries: 967`, Calls & Signatures With Arguments `args: 320`, Function Declarations `func_start: 308`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 233`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 124`, Unreferenced Definitions `unreferenced_by_name: 266`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 130`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 200`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.197
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 280):` CharacterTypes.h, Debug.h, GenericLexer.h, InsertionSort.h, StringBuilder.h, Utf8View.h, Timer.h, Array.h...
  * `Imported By (In-Degree: 119):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGfx/Painter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.965)
- **Top Global Matches:** file_cluster_4: 5.965, file_cluster_15: 10.45, file_cluster_6: 11.455
- **Magnitude:** 2294.38 | **LOC:** 2546 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **193** in-repo importer(s); it depends on **25**; blast radius 0.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.2%), Complexity Load (formerly Cognitive Load) (91.1%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Painter::draw_line` **(Many-Argument Workhorses)** (Impact: 155.6)
  * `Painter::split_text_into_directional_runs` **(Many-Argument Workhorses)** (Impact: 98.9)
  * `do_draw_scaled_bitmap` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `draw_text_line` **(Many-Argument Workhorses)** (Impact: 69.3)
  * `Painter::draw_triangle` **(Many-Argument Workhorses)** (Impact: 56.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 731
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 450`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 267`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 28`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 25`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 232`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` Assertions.h, Debug.h, Function.h, Math.h, Memory.h, Queue.h, QuickSort.h, Stack.h...
  * `Imported By (In-Degree: 193):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibShell/AST.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.587)
- **Top Global Matches:** file_cluster_15: 7.587, file_cluster_4: 8.084, file_cluster_16: 9.483
- **Magnitude:** 2280.52 | **LOC:** 3973 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **15**; blast radius 0.072; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.9%), Guard Balance (formerly Safety Score) (55.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Execute::for_each_entry` **(Many-Argument Workhorses)** (Impact: 86.8)
  * `AK::Formatter::format` **(Compute Cores)** (Impact: 70.0)
  * `MatchExpr::run` **(Compute Cores)** (Impact: 59.0)
  * `Node::complete_for_editor` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `ForLoop::run` **(Compute Cores)** (Impact: 48.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 640`, Structural Keywords (return/def/void/export) `structural_boundaries: 837`, Calls & Signatures With Arguments `args: 464`, Function Declarations `func_start: 305`
* *Risk/State:* State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 296`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 138`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.072
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` Find.h, MemoryStream.h, ScopeGuard.h, ScopedValueRollback.h, String.h, StringBuilder.h, AST.h, Highlight.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGfx/ImageFormats/JBIG2Loader.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.539)
- **Top Global Matches:** file_cluster_6: 5.539, file_cluster_4: 11.936, file_cluster_8: 12.793
- **Magnitude:** 2256.88 | **LOC:** 3761 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 0.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `symbol_dictionary_decoding_procedure` **(Many-Argument Workhorses)** (Impact: 141.0)
    * *Intent:* // 6.5 Symbol Dictionary Decoding Procedure
  * `text_region_decoding_procedure` **(Many-Argument Workhorses)** (Impact: 109.0)
    * *Intent:* // 6.4 Text Region Decoding Procedure
  * `decode_text_region` **(Many-Argument Workhorses)** (Impact: 86.8)
  * `decode_data` **(Compute Cores)** (Impact: 76.4)
  * `generic_refinement_region_decoding_procedure` **(Many-Argument Workhorses)** (Impact: 76.2)
    * *Intent:* // 6.3 Generic Refinement Region Decoding Procedure
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 217 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 555`, Structural Keywords (return/def/void/export) `structural_boundaries: 496`, Calls & Signatures With Arguments `args: 237`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* State Mutation `state_mutation: 415`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 116`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.034
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 35):` BitStream.h, Debug.h, Enumerate.h, GenericShorthands.h, IntegralMath.h, Utf16View.h, BilevelImage.h, CCITTDecoder.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibWeb/HTML/Parser/HTMLParser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.922)
- **Top Global Matches:** file_cluster_8: 8.922, file_cluster_6: 9.879, file_cluster_4: 17.702
- **Magnitude:** 2207.56 | **LOC:** 4972 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **38**; blast radius 0.052; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.8%), Mutation Surface (formerly State Flux) (95.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HTMLParser::handle_in_body` **(Compute Cores)** (Impact: 362.1)
    * *Intent:* // https://html.spec.whatwg.org/multipage/parsing.html#parsing-main-inbody
  * `HTMLParser::process_using_the_rules_for` **(Compute Cores)** (Impact: 88.7)
  * `HTMLParser::handle_in_head` **(Compute Cores)** (Impact: 79.6)
  * `HTMLParser::serialize_html_fragment` **(Many-Argument Workhorses)** (Impact: 78.7)
    * *Intent:* // https://html.spec.whatwg.org/multipage/parsing.html#html-fragment-serialisation-algorithm
  * `HTMLParser::handle_in_select` **(Compute Cores)** (Impact: 66.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 138 instances
* *State Mutation (weighted view):* 451
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 647`, Structural Keywords (return/def/void/export) `structural_boundaries: 693`, Calls & Signatures With Arguments `args: 336`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 175`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 41`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Imports & Includes `import: 38`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.052
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 94):` Debug.h, SourceLocation.h, Utf32View.h, Decoder.h, ExceptionOrUtils.h, MainThreadVM.h, LengthStyleValue.h, PercentageStyleValue.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `Userland/Utilities/jbig2-from-json.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.076)
- **Top Global Matches:** file_cluster_6: 8.076, file_cluster_8: 9.225, file_cluster_4: 16.022
- **Magnitude:** 2172.94 | **LOC:** 2962 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (60.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jbig2_pattern_dictionary_from_json` **(Many-Argument Workhorses)** (Impact: 150.1)
  * `jbig2_text_region_flags_from_json` **(Compute Cores)** (Impact: 76.8)
  * `jbig2_segment_from_json` **(Compute Cores)** (Impact: 75.6)
  * `jbig2_symbol_dictionary_from_json` **(Many-Argument Workhorses)** (Impact: 61.6)
  * `jbig2_halftone_region_from_json` **(Many-Argument Workhorses)** (Impact: 56.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 240 instances
* *State Mutation (weighted view):* 746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 637`, Structural Keywords (return/def/void/export) `structural_boundaries: 797`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 266`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 182`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 41):` Enumerate.h, IntegralMath.h, JsonObject.h, JsonValue.h, LexicalPath.h, MemoryStream.h, ArgsParser.h, File.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Userland/Libraries/LibWeb/CSS/StyleComputer.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.846)
- **Top Global Matches:** file_cluster_6: 6.846, file_cluster_4: 12.283, file_cluster_8: 13.792
- **Magnitude:** 2093.64 | **LOC:** 2886 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **75**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.3%), Mutation Surface (formerly State Flux) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `StyleComputer::compute_font_for_style_values` **(Many-Argument Workhorses)** (Impact: 270.2)
  * `StyleComputer::for_each_property_expanding_shorthands` **(Many-Argument Workhorses)** (Impact: 194.9)
  * `StyleComputer::collect_matching_rules` **(Many-Argument Workhorses)** (Impact: 122.6)
  * `StyleComputer::make_rule_cache_for_cascade_origin` **(Compute Cores)** (Impact: 84.2)
  * `StyleComputer::compute_cascaded_values` **(Many-Argument Workhorses)** (Impact: 81.7)
    * *Intent:* // https://www.w3.org/TR/css-cascade/#cascading // https://drafts.csswg.org/css-cascade-5/#layering
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 587`, Structural Keywords (return/def/void/export) `structural_boundaries: 596`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 145`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 28`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* Imports & Includes `import: 75`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 237`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 147):` BinarySearch.h, Debug.h, Error.h, Find.h, Function.h, HashMap.h, Math.h, QuickSort.h...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibWeb/Layout/GridFormattingContext.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.561)
- **Top Global Matches:** file_cluster_8: 8.561, file_cluster_6: 9.14, file_cluster_4: 17.172
- **Magnitude:** 2020.48 | **LOC:** 2510 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GridFormattingContext::layout_absolutely_positioned_element` **(Compute Cores)** (Impact: 72.8)
  * `GridFormattingContext::resolve_grid_position` **(Compute Cores)** (Impact: 66.1)
  * `GridFormattingContext::distribute_extra_space_across_spanned_tracks_base_size` **(Many-Argument Workhorses)** (Impact: 63.3)
  * `GridFormattingContext::resolve_track_spacing` **(Compute Cores)** (Impact: 61.3)
  * `GridFormattingContext::increase_sizes_to_accommodate_spanning_items_crossing_content_sized_tracks` **(Compute Cores)** (Impact: 59.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 254 instances
* *State Mutation (weighted view):* 793
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 584`, Structural Keywords (return/def/void/export) `structural_boundaries: 501`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 285`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 188`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 31):` Node.h, Box.h, GridFormattingContext.h, ReplacedBox.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Userland/Libraries/LibLine/Editor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.985)
- **Top Global Matches:** file_cluster_6: 5.985, file_cluster_4: 9.573, file_cluster_8: 15.796
- **Magnitude:** 1904.64 | **LOC:** 2401 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **27**; blast radius 0.058; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Debt Markers (formerly Tech Debt) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Editor::handle_read_event` **(I/O & Config Routines)** (Impact: 170.8)
  * `actual_rendered_string_length_step` **(Many-Argument Workhorses)** (Impact: 112.9)
  * `Editor::refresh_display` **(I/O & Config Routines)** (Impact: 67.5)
  * `merge` **(Many-Argument Workhorses)** (Impact: 60.3)
  * `Editor::vt_dsr` **(I/O & Config Routines)** (Impact: 58.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 245 instances
* *State Mutation (weighted view):* 792
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 528`, Structural Keywords (return/def/void/export) `structural_boundaries: 359`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 302`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* File & Network I/O `io: 9`, Imports & Includes `import: 27`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 44`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.058
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 64):` CharacterTypes.h, Debug.h, GenericLexer.h, JsonObject.h, MemoryStream.h, RedBlackTree.h, ScopeGuard.h, ScopedValueRollback.h...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibRegex/RegexParser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.295)
- **Top Global Matches:** file_cluster_6: 7.295, file_cluster_8: 9.809, file_cluster_4: 15.116
- **Magnitude:** 1888.52 | **LOC:** 2795 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ECMA262Parser::parse_nonempty_class_ranges` **(Compute Cores)** (Impact: 136.9)
  * `PosixExtendedParser::parse_sub_expression` **(Many-Argument Workhorses)** (Impact: 136.6)
  * `AbstractPosixParser::parse_bracket_expression` **(Compute Cores)** (Impact: 117.7)
    * *Intent:* // ============================= // Abstract Posix Parser // =============================
  * `ECMA262Parser::parse_character_escape` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `ECMA262Parser::read_capture_group_specifier` **(Compute Cores)** (Impact: 57.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 480
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 589`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 349`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 180`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 34):` AnyOf.h, ByteString.h, CharacterTypes.h, Debug.h, GenericLexer.h, ScopeGuard.h, StringBuilder.h, StringUtils.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibJS/Bytecode/Interpreter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.853)
- **Top Global Matches:** file_cluster_15: 6.853, file_cluster_4: 8.148, file_cluster_16: 8.865
- **Magnitude:** 1861.04 | **LOC:** 3676 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **31**; blast radius 0.051; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.9%), Mutation Surface (formerly State Flux) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `put_by_property_key` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `put_by_value` **(Many-Argument Workhorses)** (Impact: 83.4)
  * `get_by_value` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `format_operand` **(Compute Cores)** (Impact: 60.2)
  * `get_by_id` **(Many-Argument Workhorses)** (Impact: 51.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 903`, Calls & Signatures With Arguments `args: 462`, Function Declarations `func_start: 248`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 140`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 206`
* *Architecture:* Imports & Includes `import: 31`
* *Defense:* Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 414`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.051
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 90):` Debug.h, HashTable.h, TemporaryChange.h, AST.h, BasicBlock.h, Generator.h, Instruction.h, Interpreter.h...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibJS/Bytecode/ASTCodegen.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.43)
- **Top Global Matches:** file_cluster_6: 7.43, file_cluster_4: 9.303, file_cluster_15: 16.516
- **Magnitude:** 1859.94 | **LOC:** 3561 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.4%), Mutation Surface (formerly State Flux) (84.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AssignmentExpression::generate_bytecode` **(Many-Argument Workhorses)** (Impact: 141.1)
  * `BinaryExpression::generate_bytecode` **(Compute Cores)** (Impact: 138.8)
  * `for_in_of_body_evaluation` **(Many-Argument Workhorses)** (Impact: 104.1)
    * *Intent:* // 14.7.5.7 ForIn/OfBodyEvaluation ( lhs, stmt, iteratorRecord, iterationKind, lhsKind, labelSet [ ,...
  * `generate_object_binding_pattern_bytecode` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `constant_fold_binary_expression` **(Compute Cores)** (Impact: 58.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 376
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 551`, Structural Keywords (return/def/void/export) `structural_boundaries: 595`, Calls & Signatures With Arguments `args: 242`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 132`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 222`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 36):` Find.h, Queue.h, AST.h, Generator.h, Instruction.h, Op.h, Register.h, StringTable.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Userland/Libraries/LibDisassembly/x86/Instruction.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.771)
- **Top Global Matches:** file_cluster_6: 7.771, file_cluster_4: 8.603, file_cluster_15: 15.736
- **Magnitude:** 1808.14 | **LOC:** 2541 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (93.5%), Mutation Surface (formerly State Flux) (86.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Instruction::to_byte_string_internal` **(Many-Argument Workhorses)** (Impact: 727.7)
  * `build_in_table` **(Many-Argument Workhorses)** (Impact: 421.7)
  * `Instruction::to_byte_string` **(Compute Cores)** (Impact: 41.8)
  * `MemoryOrRegisterReference::sib_to_byte_string` **(Compute Cores)** (Impact: 36.1)
  * `MemoryOrRegisterReference::to_byte_string_a16` **(I/O & Config Routines)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 599`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 57`
* *Risk/State:* State Mutation `state_mutation: 99`, FIXME / HACK Markers `fragile_debt: 36`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 6):` StringBuilder.h, Instruction.h, Interpreter.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibURL/Parser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.479)
- **Top Global Matches:** file_cluster_6: 5.479, file_cluster_4: 11.522, file_cluster_8: 13.388
- **Magnitude:** 1763.06 | **LOC:** 1772 | **CtrlFlow:** 46.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 0.054; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.0%), Guard Balance (formerly Safety Score) (73.5%), Debt Markers (formerly Tech Debt) (13.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parser::basic_parse` **(Many-Argument Workhorses)** (Impact: 885.2)
    * *Intent:* // https://url.spec.whatwg.org/#concept-basic-url-parser
  * `parse_ipv6_address` **(Compute Cores)** (Impact: 73.6)
    * *Intent:* // https://url.spec.whatwg.org/#concept-ipv6-parser
  * `parse_ipv4_number` **(Compute Cores)** (Impact: 38.9)
    * *Intent:* // https://url.spec.whatwg.org/#ipv4-number-parser
  * `serialize_ipv6_address` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* // https://url.spec.whatwg.org/#concept-ipv6-serializer
  * `domain_to_ascii` **(Compute Cores)** (Impact: 21.3)
    * *Intent:* // https://url.spec.whatwg.org/#concept-domain-to-ascii
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 181 instances
* *State Mutation (weighted view):* 553
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 191`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 32):` ByteString.h, CharacterTypes.h, Debug.h, IntegralMath.h, Optional.h, SourceLocation.h, StringBuilder.h, StringUtils.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGfx/ImageFormats/JBIG2Writer.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.349)
- **Top Global Matches:** file_cluster_8: 7.349, file_cluster_6: 11.474, file_cluster_4: 19.799
- **Magnitude:** 1752.84 | **LOC:** 2759 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `symbol_dictionary_encoding_procedure` **(Many-Argument Workhorses)** (Impact: 165.5)
    * *Intent:* // 6.5 Symbol Dictionary Decoding Procedure, but in reverse.
  * `text_region_encoding_procedure` **(Many-Argument Workhorses)** (Impact: 124.2)
    * *Intent:* // 6.4 Text Region Decoding Procedure, but in reverse.
  * `encode_text_region` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `generic_refinement_region_encoding_procedure` **(Many-Argument Workhorses)** (Impact: 82.8)
    * *Intent:* // 6.3 Generic Refinement Region Decoding Procedure, but in reverse.
  * `generic_region_encoding_procedure` **(Many-Argument Workhorses)** (Impact: 73.4)
    * *Intent:* // 6.2 Generic region decoding procedure, but in reverse.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 738
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* State Mutation `state_mutation: 346`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Imports & Includes `import: 17`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 181`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 42):` BitStream.h, Enumerate.h, HashMap.h, IntegralMath.h, MemoryStream.h, NonnullOwnPtr.h, StdLibExtras.h, Stream.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibShell/Shell.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.304)
- **Top Global Matches:** file_cluster_4: 6.304, file_cluster_6: 8.831, file_cluster_15: 12.951
- **Magnitude:** 1735.32 | **LOC:** 2734 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **42**; blast radius 0.037; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.1%), Debt Markers (formerly Tech Debt) (91.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Shell::run_command` **(Compute Cores)** (Impact: 131.8)
  * `Shell::complete_via_program_itself` **(Many-Argument Workhorses)** (Impact: 112.0)
  * `do_escape` **(Many-Argument Workhorses)** (Impact: 74.4)
  * `Shell::complete_path` **(Many-Argument Workhorses)** (Impact: 72.2)
  * `Shell::prompt` **(Compute Cores)** (Impact: 69.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 336
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 619`, Structural Keywords (return/def/void/export) `structural_boundaries: 537`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Immutability (const/readonly/final) `immutability_locks: 97`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.037
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 84):` CharacterTypes.h, Debug.h, Function.h, GenericLexer.h, JsonParser.h, LexicalPath.h, QuickSort.h, ScopeGuard.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibMedia/Video/VP9/Parser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.326)
- **Top Global Matches:** file_cluster_4: 5.326, file_cluster_15: 8.283, file_cluster_16: 9.751
- **Magnitude:** 1723.78 | **LOC:** 1783 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (81.6%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parser::residual` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `Parser::uncompressed_header` **(Compute Cores)** (Impact: 44.8)
    * *Intent:* /* (6.2) */
  * `Parser::find_reference_motion_vectors` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* // 6.5.1 Find MV refs syntax // find_mv_refs( refFrame, block ) in the spec.
  * `Parser::decode_partition` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `Parser::inter_block_mode_info` **(Many-Argument Workhorses)** (Impact: 34.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 247 instances
* *State Mutation (weighted view):* 802
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 332`, Structural Keywords (return/def/void/export) `structural_boundaries: 415`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 308`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 27):` MemoryStream.h, Context.h, Decoder.h, Point.h, Size.h, WorkerThread.h, Parser.h, Utilities.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Kernel/Arch/aarch64/CPUID.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.192)
- **Top Global Matches:** file_cluster_3: 7.192, file_cluster_8: 21.043, file_cluster_6: 33.857
- **Magnitude:** 1685.98 | **LOC:** 1495 | **CtrlFlow:** 50.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cpu_feature_to_name` **(Compute Cores)** (Impact: 357.9)
    * *Intent:* // https://developer.arm.com/downloads/-/exploration-tools/feature-names-for-a-profile
  * `cpu_feature_to_description` **(Compute Cores)** (Impact: 356.4)
    * *Intent:* // https://developer.arm.com/downloads/-/exploration-tools/feature-names-for-a-profile
  * `detect_cpu_features` **(I/O & Config Routines)** (Impact: 268.8)
  * `detect_physical_address_bit_width` **(I/O & Config Routines)** (Impact: 12.2)
  * `build_cpu_feature_names` **(Compute Cores)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 214 instances
* *State Mutation (weighted view):* 642
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 699`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 214`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` CPUID.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGUI/TextEditor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.122)
- **Top Global Matches:** file_cluster_15: 8.122, file_cluster_4: 8.414, file_cluster_11: 9.47
- **Magnitude:** 1685.54 | **LOC:** 2661 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **79** in-repo importer(s); it depends on **29**; blast radius 0.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TextEditor::paint_event` **(Compute Cores)** (Impact: 203.0)
  * `TextEditor::keydown_event` **(Compute Cores)** (Impact: 161.3)
  * `TextEditor::text_position_at_content_position` **(Compute Cores)** (Impact: 41.8)
  * `TextEditor::mousedown_event` **(Compute Cores)** (Impact: 40.9)
  * `TextEditor::recompute_visual_lines` **(Compute Cores)** (Impact: 40.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 521
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 474`, Structural Keywords (return/def/void/export) `structural_boundaries: 438`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 146`
* *Risk/State:* State Mutation `state_mutation: 197`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 140`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 29`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 85`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.115
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 87):` CharacterTypes.h, Debug.h, ScopeGuard.h, StringBuilder.h, TemporaryChange.h, Timer.h, Action.h, AutocompleteProvider.h...
  * `Imported By (In-Degree: 79):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibVT/Terminal.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.792)
- **Top Global Matches:** file_cluster_4: 5.792, file_cluster_6: 9.883, file_cluster_15: 11.471
- **Magnitude:** 1668.72 | **LOC:** 1803 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.033; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (92.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Terminal::handle_key_press` **(Many-Argument Workhorses)** (Impact: 154.8)
  * `Terminal::SGR` **(Compute Cores)** (Impact: 126.0)
  * `Terminal::execute_csi_sequence` **(Many-Argument Workhorses)** (Impact: 123.3)
  * `Terminal::set_size` **(Many-Argument Workhorses)** (Impact: 88.8)
  * `Terminal::execute_escape_sequence` **(Many-Argument Workhorses)** (Impact: 74.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 506`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 82`
* *Risk/State:* State Mutation `state_mutation: 180`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 25):` Debug.h, Queue.h, StringBuilder.h, StringView.h, TemporaryChange.h, VirtualConsole.h, Color.h, Terminal.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Userland/Libraries/LibGfx/ImageFormats/JPEG2000Loader.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.17)
- **Top Global Matches:** file_cluster_6: 6.17, file_cluster_4: 10.692, file_cluster_8: 14.839
- **Magnitude:** 1655.04 | **LOC:** 2735 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 0.032; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert_to_bitmap` **(Compute Cores)** (Impact: 125.9)
  * `read_one_packet_header` **(Many-Argument Workhorses)** (Impact: 105.0)
  * `decode_jpeg2000_header` **(Many-Argument Workhorses)** (Impact: 75.2)
  * `parse_codestream_main_header` **(Compute Cores)** (Impact: 72.5)
  * `parse_codestream_tile_header` **(Compute Cores)** (Impact: 68.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 186 instances
* *State Mutation (weighted view):* 638
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 447`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* State Mutation `state_mutation: 266`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 101`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.032
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 41):` BitStream.h, Debug.h, Enumerate.h, MemoryStream.h, Profile.h, JPEG2000Boxes.h, Reader.h, JPEG2000BitplaneDecoding.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `AK/MemoryStream.h` (CPP) | Magnitude: 11.9 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 16), Defensive Checks (assert/try/guards) (safety: 16)
- `Userland/Libraries/LibWeb/DOM/NonElementParentNode.h` (CPP) | Magnitude: 8.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Explicit Casts & Conversions (explicit_casts: 3)
- `Userland/Libraries/LibRIFF/Details.h` (CPP) | Magnitude: 12.88 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Immutability (const/readonly/final) (immutability_locks: 9), Calls & Signatures With Arguments (args: 8)
- `AK/Userspace.h` (CPP) | Magnitude: 23.84 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Immutability (const/readonly/final) (immutability_locks: 17), Preprocessor Directives & Macros (macros: 10)
- `Userland/Libraries/LibMedia/Subsampling.h` (CPP) | Magnitude: 9.62 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Function Declarations (func_start: 5), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `Tests/LibSQL/TestSqlDatabase.cpp` (CPP) | Magnitude: 58.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Pointers & Addressing (pointers: 36), Variable Declarations (core_var_decl: 33)
- `Tests/LibWeb/Text/input/HTML/get-innerHTML.html` (HTML) | Magnitude: 0.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Function Declarations (func_start: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `Tests/LibWeb/Text/input/HTML/HTMLOptionElement-form.html` (HTML) | Magnitude: 0.07 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Calls & Signatures With Arguments (args: 15), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `Userland/Libraries/LibJS/Tests/builtins/Proxy/Proxy.handler-defineProperty.js` (JAVASCRIPT) | Magnitude: 20.34 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Test Assertions (test: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 24)
- `Kernel/Syscalls/purge.cpp` (CPP) | Magnitude: 28.12 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Kernel/FileSystem/RAMFS/FileSystem.cpp` (CPP) | Magnitude: 15.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Function Declarations (func_start: 6), Unreferenced Definitions (unreferenced_by_name: 6)
- `Userland/Services/WebContent/PageHost.cpp` (CPP) | Magnitude: 8.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 4)
- `Ports/poppler/package.sh` (SHELL) | Magnitude: 12.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8), State Mutation (state_mutation: 7)
- `AK/AtomicRefCounted.h` (CPP) | Magnitude: 21.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 7), Immutability (const/readonly/final) (immutability_locks: 7)
- `Userland/Libraries/LibWeb/CSS/Screen.cpp` (CPP) | Magnitude: 18.68 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 9), Function Declarations (func_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `Kernel/Tasks/DeprecatedWaitQueue.cpp` (CPP) | Magnitude: 43.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16)
- `Userland/Libraries/LibDNS/PacketHeader.h` (CPP) | Magnitude: 91.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Function Declarations (func_start: 34), Public / Exported Surface (api: 32)
- `Tests/LibWeb/Text/input/element-scrollby-event.html` (HTML) | Magnitude: 34.0 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `Meta/check-newlines-at-eof.py` (PYTHON) | Magnitude: 67.92 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 19), State Mutation (state_mutation: 12)
- `Meta/serenity_gdb.py` (PYTHON) | Magnitude: 516.26 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 352), Structural Keywords (return/def/void/export) (structural_boundaries: 261), State Mutation (state_mutation: 98), Calls & Signatures With Arguments (args: 84)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Tests/LibWeb/Layout/input/block-and-inline/float-should-avoid-inline-block.html` (HTML) | Magnitude: 1.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Decorators, Annotations & Attributes (decorators: 3), Variable Declarations (core_var_decl: 2)
- `Userland/Libraries/LibWeb/Bindings/PlatformObject.h` (CPP) | Magnitude: 5.9 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Immutability (const/readonly/final) (immutability_locks: 29), Calls & Signatures With Arguments (args: 20)
- `Userland/Libraries/LibJS/Runtime/Array.h` (CPP) | Magnitude: 11.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Immutability (const/readonly/final) (immutability_locks: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 13)
- `Tests/LibWeb/Layout/input/table/in-auto-height-flex-item.html` (HTML) | Magnitude: 1.5 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Decorators, Annotations & Attributes (decorators: 2), Function Declarations (func_start: 1)
- `AK/CircularBuffer.h` (CPP) | Magnitude: 18.26 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Pointers & Addressing (pointers: 39), Calls & Signatures With Arguments (args: 25), Immutability (const/readonly/final) (immutability_locks: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `Base/usr/share/Shell/completion/builtin.sh` (SHELL) | Magnitude: 110.5 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 31), State Mutation (state_mutation: 27)
- `Userland/Libraries/LibC/sys/mman.cpp` (CPP) | Magnitude: 55.64 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 21), Pointers & Addressing (pointers: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Tests/LibAudio/TestPlaybackStream.cpp` (CPP) | Magnitude: 9.08 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Preprocessor Directives & Macros (macros: 9), Imports & Includes (import: 8), Calls & Signatures With Arguments (args: 7)
- `Userland/Libraries/LibVT/Range.h` (CPP) | Magnitude: 53.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Immutability (const/readonly/final) (immutability_locks: 18), Function Declarations (func_start: 16)
- `Userland/Utilities/pmemdump.cpp` (CPP) | Magnitude: 52.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16)
- `Userland/Libraries/LibMedia/Containers/Matroska/Document.h` (CPP) | Magnitude: 162.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Function Declarations (func_start: 61), Variable Declarations (core_var_decl: 53)
- `AK/MemMem.h` (CPP) | Magnitude: 148.62 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 36), Branches & Conditionals (branch: 35)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `Userland/Libraries/LibSSH/KeyExchangeData.cpp` (CPP) | Magnitude: 2.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 3), Immutability (const/readonly/final) (immutability_locks: 3)
- `Kernel/FileSystem/FATFS/Definitions.h` (CPP) | Magnitude: 17.12 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 7), PascalCase Names (design_pascal_case: 7)
- `Userland/Applications/PixelPaint/IconBag.h` (CPP) | Magnitude: 15.84 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `AK/JsonParser.h` (CPP) | Magnitude: 3.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Preprocessor Directives & Macros (macros: 3), Imports & Includes (import: 2)
- `Userland/Libraries/LibAudio/QOALoader.h` (CPP) | Magnitude: 17.44 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Defensive Checks (assert/try/guards) (safety: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Kernel/Arch/x86_64/SIMDState.h` (CPP) | Magnitude: 16.94 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Bitwise Operations (bitwise_ops: 16), Variable Declarations (core_var_decl: 16), UPPER_CASE Names (design_upper_case: 14)
- `Tests/LibWeb/Layout/input/grid/grid-placement-shorthand-single-custom-ident.html` (HTML) | Magnitude: 15.68 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Decorators, Annotations & Attributes (decorators: 4), Variable Declarations (core_var_decl: 4)
- `Userland/Libraries/LibGPU/Light.h` (CPP) | Magnitude: 15.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `Tests/Kernel/elf-symbolication-kernel-read-exploit.cpp` (CPP) | Magnitude: 55.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), State Mutation (state_mutation: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 11)
- `Tests/LibWeb/Layout/input/flex/box-baseline-with-inline-flex-empty-child.html` (HTML) | Magnitude: 1.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Decorators, Annotations & Attributes (decorators: 2), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Userland/Libraries/LibWeb/HTML/StructuredSerialize.cpp` (CPP) | Magnitude: 635.9 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 699), Structural Keywords (return/def/void/export) (structural_boundaries: 214), Branches & Conditionals (branch: 183), Variable Declarations (core_var_decl: 164)
- `AK/RedBlackTree.h` (CPP) | Magnitude: 594.08 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 479), Pointers & Addressing (pointers: 240), State Mutation (state_mutation: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 110)
- `Userland/DevTools/HackStudio/Editor.cpp` (CPP) | Magnitude: 383.92 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 513), Structural Keywords (return/def/void/export) (structural_boundaries: 144), Branches & Conditionals (branch: 127), Pointers & Addressing (pointers: 81)
- `Userland/Libraries/LibGfx/Color.h` (CPP) | Magnitude: 444.82 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 497), Variable Declarations (core_var_decl: 155), snake_case Names (design_snake_case: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 112)
- `Userland/Libraries/LibHTTP/Http11Connection.cpp` (CPP) | Magnitude: 107.62 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Branches & Conditionals (branch: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `AK/Weakable.h` (CPP) | Magnitude: 20.74 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Generics & Type Parameters (generics: 11), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `Userland/DevTools/Profiler/ProfileModel.cpp` (CPP) | Magnitude: 114.9 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Branches & Conditionals (branch: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Pointers & Addressing (pointers: 33)
- `Userland/Libraries/LibWeb/Layout/InlineFormattingContext.cpp` (CPP) | Magnitude: 260.32 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 302), Variable Declarations (core_var_decl: 89), snake_case Names (design_snake_case: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Meta/lint-prettier.sh` (SHELL) | Magnitude: 43.08 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 25), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 5)
- `Userland/Libraries/LibJS/Tests/builtins/Array/Array.prototype.toReversed.js` (JAVASCRIPT) | Magnitude: 15.68 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Test Assertions (test: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 10)
- `Tests/LibWeb/Screenshot/text-shadow.html` (HTML) | Magnitude: 15.82 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Decorators, Annotations & Attributes (decorators: 10), Variable Declarations (core_var_decl: 6)
- `Kernel/API/POSIX/net/if.h` (CPP) | Magnitude: 16.52 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 31), Space Indentation (indent_spaces: 31), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `Userland/Libraries/LibJS/Runtime/Intl/Collator.cpp` (CPP) | Magnitude: 83.3 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Branches & Conditionals (branch: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 9)
- `Userland/Utilities/pkg/AvailablePortDatabase.cpp` (CPP) | Magnitude: 76.9 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 33)
- `Userland/Libraries/LibWeb/Painting/ShadowPainting.cpp` (CPP) | Magnitude: 129.88 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 444), Structural Keywords (return/def/void/export) (structural_boundaries: 164), Variable Declarations (core_var_decl: 153), snake_case Names (design_snake_case: 153)
- `Userland/Libraries/LibC/arpa/inet.cpp` (CPP) | Magnitude: 74.94 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `Userland/Libraries/LibWeb/Layout/TableGrid.cpp` (CPP) | Magnitude: 94.64 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), State Mutation (state_mutation: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 19)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `Userland/Services/SSHServer/SSHClient.cpp` -> Churn: **100.0%** | Cog Load: 18.485% | Debt: 99.9992%
- `AK/Math.h` -> Churn: **81.07%** | Cog Load: 45.0957% | Debt: 64.6232%
- `Userland/Libraries/LibSSH/Peer.cpp` -> Churn: **73.59%** | Cog Load: 16.3432% | Debt: 99.9997%
- `Userland/Services/SSHServer/TCPClient.cpp` -> Churn: **60.63%** | Cog Load: 18.5427% | Debt: 99.593%
- `Userland/Libraries/LibGfx/ImageFormats/JBIG2Writer.cpp` -> Churn: **56.52%** | Cog Load: 69.7856% | Debt: 44.8457%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Userland/Libraries/LibGfx/ImageFormats/JPEGXLLoader.cpp` -> **Nico Weber** (100.0% isolated ownership) | Magnitude: 2450.34
- `Userland/Libraries/LibGfx/ImageFormats/JBIG2Loader.cpp` -> **Nico Weber** (100.0% isolated ownership) | Magnitude: 2256.88
- `Userland/Utilities/jbig2-from-json.cpp` -> **Nico Weber** (100.0% isolated ownership) | Magnitude: 2172.94
- `Userland/Libraries/LibLine/Editor.cpp` -> **Ali Mohammad Pur** (100.0% isolated ownership) | Magnitude: 1904.64
- `Userland/Libraries/LibGfx/ImageFormats/JBIG2Writer.cpp` -> **Nico Weber** (100.0% isolated ownership) | Magnitude: 1752.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `AK/Types.h` -> **Severity: 3400.8** (Blast Radius: 34.008 * Doc Risk: 100.0%)
- `AK/StdShim.h` -> **Severity: 2231.9** (Blast Radius: 22.319 * Doc Risk: 100.0%)
- `Tests/LibWeb/Text/input/include.js` -> **Severity: 1552.2** (Blast Radius: 15.522 * Doc Risk: 100.0%)
- `AK/StdLibExtras.h` -> **Severity: 1490.0** (Blast Radius: 14.9 * Doc Risk: 100.0%)
- `AK/StdLibExtraDetails.h` -> **Severity: 1198.8** (Blast Radius: 11.988 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1062 literal sites + 157 sites through wrappers = 1219
- **`memory_alloc`:** 2210 literal sites + 128 sites through wrappers = 2338
- **`panics_and_aborts`:** 592 literal sites + 8 sites through wrappers = 600

- `printf` (function, debug_prints, primitive): 137 call sites in 30 files -- `Userland/Libraries/LibC/stdio.cpp`
- `pthread_exit` (function, memory_alloc, via pthread_exit_without_cleanup_handlers): 17 call sites in 9 files -- `Userland/Libraries/LibC/pthread.cpp`
- `strdup` (function, memory_alloc, primitive): 16 call sites in 6 files -- `Userland/Libraries/LibC/string.cpp`
- `report` (function, debug_prints, primitive): 13 call sites in 1 files -- `Meta/lint-keymaps.py`
- `emit` (function, memory_alloc, primitive): 10 call sites in 1 files -- `Userland/Libraries/LibJS/Bytecode/Generator.h`
- `dlsym` (function, memory_alloc, via store_error): 8 call sites in 2 files -- `Userland/Libraries/LibC/dlfcn.cpp`
- `fdopendir` (function, memory_alloc, primitive): 6 call sites in 3 files -- `Userland/Libraries/LibC/dirent.cpp`
- `mem_chunk` (function, memory_alloc, primitive): 5 call sites in 1 files -- `Tests/Kernel/TestMemoryDeviceMmap.cpp`
- `dlopen` (function, memory_alloc, via store_error): 4 call sites in 2 files -- `Userland/Libraries/LibC/dlfcn.cpp`
- `store_error` (function, memory_alloc, via strdup): 4 call sites in 1 files -- `Userland/Libraries/LibC/dlfcn.cpp`
- `fail` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `Userland/Utilities/printf.cpp`
- `gen_pretty_expect` (function, debug_prints, primitive): 3 call sites in 1 files -- `Meta/generate-libwasm-spec-test.py`
*(+50 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 299903 call pairs -- scoped 50.3%, unique 4.3%, ambiguous 27.2%, external 18.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 280639 | 53.2% | 4.5% | 26.8% | 15.5% |
| javascript | 10233 | 6.0% | 0.0% | 46.4% | 47.6% |
| html | 4782 | 5.9% | 0.4% | 25.2% | 68.5% |
| objective-c | 1647 | 21.4% | 6.9% | 23.4% | 48.4% |
| shell | 1583 | 11.1% | 0.1% | 0.2% | 88.6% |
| python | 998 | 23.5% | 0.0% | 2.6% | 73.8% |
| lua | 11 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 10 | 10.0% | 20.0% | 10.0% | 60.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4802 source files by call graph, 3706 headers by include count, 4763 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Userland/Libraries/LibJS/Tests/test-common.js` | 1033 | 160 | 195 |
| `Userland/Libraries/LibJS/Runtime/Object.cpp` | 418 (+23 possible) | 579 | 471 |
| `Base/usr/share/Spreadsheet/runtime.js` | 194 (+28 possible) | 22 | 74 |
| `AK/String.cpp` | 170 (+195 possible) | 226 | 277 |
| `Userland/Libraries/LibGUI/Widget.cpp` | 170 (+131 possible) | 286 | 208 |

| Header | Files that include it |
|---|---|
| `AK/Types.h` | 642 |
| `AK/Vector.h` | 551 |
| `AK/ByteString.h` | 427 |
| `AK/StringView.h` | 418 |
| `AK/String.h` | 369 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| QTimer | 6 | 6 | 0 |
| QLineEdit | 5 | 5 | 0 |
| QMenu | 5 | 5 | 0 |
| QPushButton | 5 | 5 | 0 |
| QApplication | 4 | 4 | 0 |
| QGuiApplication | 4 | 4 | 0 |
| QWidget | 4 | 4 | 0 |
| QEvent | 3 | 3 | 0 |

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
