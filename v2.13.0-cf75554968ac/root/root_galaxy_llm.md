# ARCHITECTURAL_BRIEF: root
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/root-project/root.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 14085 analyzed artifact(s), 1959795 LOC.
- **Load-bearing artifact:** `core/base/inc/TString.h` -- 1295 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `roottest/root/io/prefetching/atlasFlushed/atlasFlushedProjectHeaders.h` -- pulls in 255 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `builtins/glew/src/glew.c` at magnitude 19090.26 (structural weight, not risk).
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
| Total Artifacts | 31167 |
| Analyzed Artifacts (Scanned) | 14085 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17082 |
| Total LOC | 1959795 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 45.2% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6124 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0764 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 18.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 545 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 8114 | 1527552 | 57.6% |
| C | 2710 | 307408 | 19.2% |
| XML | 911 | 0 | 6.5% |
| PLAINTEXT | 792 | 0 | 5.6% |
| PYTHON | 677 | 50588 | 4.8% |
| MARKDOWN | 276 | 0 | 2.0% |
| HTML | 150 | 12660 | 1.1% |
| BINARY_THREAT | 122 | 122 | 0.9% |
| SHELL | 71 | 2868 | 0.5% |
| MAKEFILE | 59 | 9235 | 0.4% |
| JAVASCRIPT | 54 | 15463 | 0.4% |
| YAML | 40 | 2249 | 0.3% |
| OBJECTIVE-C | 38 | 13909 | 0.3% |
| M4 | 23 | 2641 | 0.2% |
| JSON | 20 | 977 | 0.1% |
| CSV | 9 | 150 | 0.1% |
| CSS | 8 | 1100 | 0.1% |
| BATCH | 4 | 275 | 0.0% |
| FORTRAN | 4 | 12570 | 0.0% |
| R | 1 | 8 | 0.0% |
| POWERSHELL | 1 | 6 | 0.0% |
| SQLITE | 1 | 14 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 4 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 13959 |
| unknown | unknown | 122 |
| cp1252 | cp1252-fallback | 4 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Declarative / Non-Code 15%, Large Core Modules (3) 13%, Large Core Modules 11%, Interface Declarations Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 12895 | 91.6% |
| Unknown | 122 | 0.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1068 | 7.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17082*

**Composition by Extension & Reason:**
- `.h`: 4579x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2619 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 23687 LOC)
- `.cpp`: 4415x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 1350x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.rst')
- `.ref`: 1046x Excluded (Unsupported Extension: '.ref')
- `.png`: 892x Excluded (Explicitly Denied Extension: '.png')
- `.txt`: 673x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 3357 LOC)
- `.td`: 668x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.c`: 394x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 401 LOC), 1x Excluded (Machine-Generated Source Code Signature: 342 LOC)
- `.xpm`: 383x Excluded (Unsupported Extension: '.xpm'), 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.root`: 323x Excluded (Unsupported Extension: '.root')
- `.py`: 263x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 115 LOC)
- `.jpg`: 191x Excluded (Explicitly Denied Extension: '.jpg')
- `no_extension`: 139x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 14x Unsupported Format (.undeterminable), 2x Unresolved Ambiguity (No Retainable Structure)
- `.def`: 146x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 351, Signals: 0), 1x Zero-Density Threshold (LOC: 72, Signals: 0)
- `.mjs`: 97x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.1 | 2.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.0 | 35.1 | 49.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.9 | 1.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 34.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 7.3 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 82.6 | 1.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 46.5 | 33.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 48777 | 3790 | 6 | `roottest/root/io/prefetching/atlasFlushed/atlasFlushedProjectSource.cxx` |
| cleanup | 2744 | 791 | 0 | `roofit/roofitcore/src/BidirMMapPipe.cxx` |
| guards | 189454 | 7862 | 33 | `builtins/glew/src/glew.c` |
| danger | 15742 | 2398 | 2 | `misc/minicern/src/zebra.f` |
| concurrency | 1810 | 291 | 0 | `gui/webdisplay/src/RWebWindow.cxx` |
| connectivity | 40017 | 6828 | 8 | `roottest/cling/template/typedef/cmspb_orig.C` |
| io | 3805 | 661 | 0 | `roottest/scripts/Rules.mk` |
| crypto | 3 | 3 | 0 | `.github/workflows/root-ci-config/build_utils.py` |
| ipc | 400 | 105 | 0 | `roofit/roofitcore/src/BidirMMapPipe.cxx` |
| time | 190 | 61 | 0 | `math/mathcore/test/fit/testLogLExecPolicy.cxx` |
| serialization | 400 | 93 | 0 | `main/src/g2root.f` |
| regex | 456 | 95 | 0 | `gui/webdisplay/src/RWebDisplayHandle.cxx` |
| events | 1691 | 248 | 0 | `tree/dataframe/inc/ROOT/RDF/ActionHelpers.hxx` |
| tests | 21658 | 592 | 0 | `bindings/pyroot/pythonizations/test/ml_dataloader.py` |
| docs | 151019 | 5328 | 23 | `tree/tree/src/TTree.cxx` |
| debt | 20764 | 2820 | 3 | `test/stressLinear.cxx` |
| mutation | 644118 | 9393 | 87 | `tutorials/legacy/g3d/na49.C` |
| dead_code | 53806 | 5949 | 10 | `roofit/xroofit/src/xRooNode.cxx` |
| credential | 142 | 45 | 0 | `roottest/cling/template/typedef/cmspb_orig.C` |
| threat | 21 | 7 | 0 | `tree/ntuple/test/ntuple_endian.cxx` |
| ml_ai | 2356 | 310 | 0 | `roottest/cling/dict/runalgebra.C` |
| ui | 688 | 99 | 0 | `graf2d/cocoa/src/X11Events.mm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `roottest/scripts/Rules.mk` (Hits: 115)
- `etc/html/HELP.html` (Hits: 106)
- `main/src/g2root.f` (Hits: 105)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TString.h** (`core/base/inc/TString.h`) — 1295 inbound connections
2. **TNamed.h** (`core/base/inc/TNamed.h`) — 1137 inbound connections
3. **TString.cxx** (`core/base/src/TString.cxx`) — 1066 inbound connections
4. **TObject.cxx** (`core/base/src/TObject.cxx`) — 928 inbound connections
5. **TObject.h** (`core/base/inc/TObject.h`) — 921 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **atlasFlushedProjectHeaders.h** (`roottest/root/io/prefetching/atlasFlushed/atlasFlushedProjectHeaders.h`) — 255 outbound dependencies
2. **converters.h** (`graf2d/win32gdk/gdk/src/iconv/converters.h`) — 146 outbound dependencies
3. **TCling.cxx** (`core/metacling/src/TCling.cxx`) — 134 outbound dependencies
4. **TestCustomModelsFromONNX.cxx** (`tmva/sofie/test/TestCustomModelsFromONNX.cxx`) — 99 outbound dependencies
5. **Spectrum.md** (`documentation/spectrum/Spectrum.md`) — 88 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `TSpectrum2Painter::Paint` **(Many-Argument Workhorses)** (@ `hist/spectrumpainter/src/TSpectrum2Painter.cxx`) -> Impact: **2464.7** | LOC: 5481
  * *Intent:* /// ~~~ /// root > .x VisA.C /// ~~~ /// ~~~ {.cpp} /// #include "TSpectrum2Painter.h" /// /// void VisA() { /// TFile *f = new TFile("TSpectrum2.root...
- `TGaxis::PaintAxis` **(Many-Argument Workhorses)** (@ `graf2d/graf/src/TGaxis.cxx`) -> Impact: **2093.9** | LOC: 1481
  * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Control function to draw an axis. /// Original authors: O.Couet C...
- `TFormula::Analyze` **(Many-Argument Workhorses)** (@ `hist/hist/src/TFormula_v5.cxx`) -> Impact: **1802.8** | LOC: 1457
  * *Intent:* /// /// and write your own constructor /// /// ~~~ {.cpp} /// MyClass::MyClass(const char *name,const char *expression) : TFormula() /// ~~~ /// /// w...
- `glewIsSupported` **(Many-Argument Workhorses)** (@ `builtins/glew/src/glew.c`) -> Impact: **1477.4** | LOC: 5732
- `TTreeFormula::ParseWithLeaf` **(Many-Argument Workhorses)** (@ `tree/treeplayer/src/TTreeFormula.cxx`) -> Impact: **1469.2** | LOC: 1440
  * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Decompose 'expression' as pointing to something inside the leaf /...
- `TSpectrum3::SearchHighRes` **(Many-Argument Workhorses)** (@ `hist/spectrum/src/TSpectrum3.cxx`) -> Impact: **1439.0** | LOC: 1205
  * *Intent:* /// } /// } /// Double_t *PosX = new Double_t[nfound]; /// Double_t *PosY = new Double_t[nfound]; /// Double_t *PosZ = new Double_t[nfound]; /// PosX ...
- `RpdCheckHostsEquiv` **(Many-Argument Workhorses)** (@ `net/rpdutils/src/rpdutils.cxx`) -> Impact: **1319.0** | LOC: 2588
  * *Intent:* /// /// remote.host.dom auser /// /// (allowing user named 'auser' from host 'remote.host.dom' to /// login to any non-root local account without spec...
- `TLatex::Analyse` **(Many-Argument Workhorses)** (@ `graf2d/graf/src/TLatex.cxx`) -> Impact: **1304.2** | LOC: 1393
  * *Intent:* /// /// ~~~ {.cpp} /// width = max(width_arg1, width_arg2) /// up = up_arg1 + down_arg1 /// down = up_arg2 + down_arg2 /// ~~~ /// /// so, when the us...
- `TStreamerInfo::ReadBuffer` **(Many-Argument Workhorses)** (@ `io/io/src/TStreamerInfoReadBuffer.cxx`) -> Impact: **1291.2** | LOC: 983
  * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Deserialize information from buffer b into object at pointer /// ...
- `TSpectrum3::SearchFast` **(Many-Argument Workhorses)** (@ `hist/spectrum/src/TSpectrum3.cxx`) -> Impact: **1221.9** | LOC: 1164
  * *Intent:* /// - source-pointer to the matrix of source spectrum /// - ssizex-x length of source spectrum /// - ssizey-y length of source spectrum /// - ssizez-z...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `hist/hist/src` | 73 | 74235.64 | 38.26% | 65.39% |
| `tmva/sofie/test/input_models` | 122 | 61000.0 | 0.0% | 0.0% |
| `geom/geom/src` | 53 | 55530.38 | 35.81% | 82.86% |
| `gui/gui/src` | 92 | 54648.44 | 33.54% | 82.58% |
| `tmva/tmva/src` | 159 | 48373.12 | 29.16% | 74.02% |
| `roofit/roofitcore/src` | 223 | 44217.18 | 19.17% | 66.6% |
| `hist/spectrum/src` | 7 | 42427.18 | 46.21% | 16.84% |
| `io/io/src` | 37 | 36336.0 | 41.67% | 73.56% |
| `graf2d/asimage/src/libAfterImage` | 53 | 34112.34 | 27.04% | 16.74% |
| `hist/histpainter/src` | 6 | 32111.4 | 43.69% | 23.45% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ui5/browser/model/BrowserListBinding.js` -> **100.0%** Exposure
- `ui5/eve7/lib/GlViewer.js` -> **100.0%** Exposure
- `ui5/panel/Controller.js` -> **100.0%** Exposure
- `bindings/pyroot/pythonizations/python/ROOT/_pythonization/_roofit/_roodecays.py` -> **100.0%** Exposure
- `geom/gdml/writer.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `etc/html/ROOT.js` -> **100.0%** Exposure
- `tutorials/http/httptextlog.mjs` -> **100.0%** Exposure
- `tutorials/visualisation/webcanv/triangle.mjs` -> **100.0%** Exposure
- `ui5/browser/model/BrowserModel.js` -> **100.0%** Exposure
- `ui5/canv/controller/CanvasPanel.controller.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `core/metacling/src/TCling.cxx` -> **312** Orphaned Functions | **0** Duplicates
- `gui/ged/src/TStyleManager.cxx` -> **277** Orphaned Functions | **0** Duplicates
- `roottest/root/io/prefetching/atlasFlushed/atlasFlushedProjectSource.cxx` -> **270** Orphaned Functions | **0** Duplicates
- `roottest/cling/template/typedef/cmspb_orig.C` -> **56** Orphaned Functions | **187** Duplicates
- `graf2d/win32gdk/src/TGWin32.cxx` -> **216** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `127` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `54249` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `builtins/glew/src/glew.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.368)
- **Top Global Matches:** file_cluster_4: 10.368, file_cluster_6: 13.44, file_cluster_16: 14.11
- **Magnitude:** 19090.26 | **LOC:** 28582 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `glewIsSupported` **(Many-Argument Workhorses)** (Impact: 1477.4)
  * `glewContextInit` **(I/O & Config Routines)** (Impact: 837.0)
  * `eglewIsSupported` **(Many-Argument Workhorses)** (Impact: 254.5)
  * `_glewInit_GL_EXT_direct_state_access` **(Compute Cores)** (Impact: 226.1)
  * `eglewInit` **(Many-Argument Workhorses)** (Impact: 182.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1763 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 11371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1718`, Structural Keywords (return/def/void/export) `structural_boundaries: 1620`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 496`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7845`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4218`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` AvailabilityMacros.h, eglew.h, glew.h, glxew.h, osmesa.h, wglew.h, dlfcn.h, dyld.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tutorials/legacy/g3d/na49.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.266)
- **Top Global Matches:** file_cluster_2: 6.266, file_cluster_17: 7.983, file_cluster_15: 8.151
- **Magnitude:** 14401.52 | **LOC:** 19312 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (2.3%), Connectivity (formerly Api Exposure) (1.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `na49` **(I/O & Config Routines)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14013`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 11):` TBRIK.h, TBenchmark.h, TGeometry.h, TMaterial.h, TMixture.h, TNode.h, TRotMatrix.h, TTRAP.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `hist/spectrumpainter/src/TSpectrum2Painter.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.34)
- **Top Global Matches:** file_cluster_6: 7.34, file_cluster_8: 12.08, file_cluster_4: 13.952
- **Magnitude:** 13871.16 | **LOC:** 7820 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TSpectrum2Painter::Paint` **(Many-Argument Workhorses)** (Impact: 2464.7)
    * *Intent:* /// ~~~ /// root > .x VisA.C /// ~~~ /// ~~~ {.cpp} /// #include "TSpectrum2Painter.h" /// /// void ...
  * `TSpectrum2Painter::ColorModel` **(Many-Argument Workhorses)** (Impact: 205.9)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// This function c...
  * `TSpectrum2Painter::ColorCalculation` **(Many-Argument Workhorses)** (Impact: 190.2)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Calculates and ...
  * `TSpectrum2Painter::PaintSpectrum` **(Many-Argument Workhorses)** (Impact: 105.4)
    * *Intent:* /// - 7 = Triangle. /// /// cg(enable,color) channel grid. /// In addition to the surface drawn usin...
  * `TSpectrum2Painter::Envelope` **(Many-Argument Workhorses)** (Impact: 97.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Ensures hidden ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2953 instances
* *State Mutation (weighted view):* 10197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1473`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 44`
* *Risk/State:* State Mutation `state_mutation: 4291`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 762`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 33):` TBox.h, TColor.h, TEllipse.h, TF1.h, TGaxis.h, TH2.h, THLimitsFinder.h, TLine.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `hist/histpainter/src/TPainter3dAlgorithms.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.89)
- **Top Global Matches:** file_cluster_3: 8.89, file_cluster_8: 15.314, file_cluster_6: 28.204
- **Magnitude:** 11018.86 | **LOC:** 5780 | **CtrlFlow:** 31.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 1.4925% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TPainter3dAlgorithms::IsoSurface` **(Many-Argument Workhorses)** (Impact: 334.4)
    * *Intent:* /// /// \param[in] ns number of iso-surfaces /// \param[in] s iso-surface values /// \param[in] nx n...
  * `TPainter3dAlgorithms::ImplicitFunction` **(Many-Argument Workhorses)** (Impact: 217.7)
    * *Intent:* /// Draw implicit function FUN(X,Y,Z) = 0 in cartesian coordinates using /// hidden surface removal ...
  * `TPainter3dAlgorithms::LegoSpherical` **(Many-Argument Workhorses)** (Impact: 213.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Draw stack of l...
  * `TPainter3dAlgorithms::MarchingCube` **(Many-Argument Workhorses)** (Impact: 202.0)
    * *Intent:* /// Topological decider for "Marching Cubes" algorithm Find set of triangles /// approximating the i...
  * `TPainter3dAlgorithms::ZDepth` **(Many-Argument Workhorses)** (Impact: 183.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Z-depth algorit...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2259 instances
* *State Mutation (weighted view):* 7004
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1317`, Structural Keywords (return/def/void/export) `structural_boundaries: 386`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 67`
* *Risk/State:* State Mutation `state_mutation: 2486`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 65`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 378`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 30):` Hoption.h, Hparam.h, TColor.h, TF3.h, TH1.h, THLimitsFinder.h, THistPainter.h, TMath.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `math/minuit/src/TMinuit.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.943)
- **Top Global Matches:** file_cluster_8: 10.943, file_cluster_3: 13.959, file_cluster_6: 23.222
- **Magnitude:** 10878.32 | **LOC:** 7899 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 0.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (36.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TMinuit::mnexcm` **(Many-Argument Workhorses)** (Impact: 316.9)
    * *Intent:* /// IERFLG is now (94.5) defined the same as ICONDN in MNCOMD = /// - 0: command executed normally /...
  * `TMinuit::mnline` **(Many-Argument Workhorses)** (Impact: 202.3)
    * *Intent:* /// Perform a line search from position START /// /// along direction STEP, where the length of vect...
  * `TMinuit::mncros` **(Many-Argument Workhorses)** (Impact: 177.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Find point wher...
  * `TMinuit::mncont` **(Many-Argument Workhorses)** (Impact: 137.8)
    * *Intent:* /// /// FMIN (X(KE1),X(KE2)) = AMIN+UP /// /// where FMIN is the minimum of FCN with respect to all ...
  * `TMinuit::mnset` **(I/O & Config Routines)** (Impact: 137.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Interprets the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2497 instances
* *State Mutation (weighted view):* 7826
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1318`, Structural Keywords (return/def/void/export) `structural_boundaries: 640`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`
* *Risk/State:* State Mutation `state_mutation: 2832`, Commented-Out Code `dead_code: 22`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 500`, Immutability (const/readonly/final) `immutability_locks: 132`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 20):` TClass.h, TError.h, TList.h, TMath.h, TMinuit.h, TPluginManager.h, TROOT.h, atomic...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `hist/histpainter/src/THistPainter.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 13.841)
- **Top Global Matches:** file_cluster_3: 13.841, file_cluster_8: 34.972, file_cluster_1: 35.522
- **Magnitude:** 10212.16 | **LOC:** 11904 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **55**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 1.4085% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `THistPainter::MakeChopt` **(Compute Cores)** (Impact: 260.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Decode string `...
  * `THistPainter::ShowProjection3` **(Many-Argument Workhorses)** (Impact: 199.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Show projection...
  * `THistPainter::PaintContour` **(Compute Cores)** (Impact: 195.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Control functi...
  * `THistPainter::PaintSurface` **(Compute Cores)** (Impact: 190.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Control functi...
  * `THistPainter::PaintErrors` **(Compute Cores)** (Impact: 173.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Draw 1D histog...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1873 instances
* *State Mutation (weighted view):* 5882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2160`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 231`, Function Declarations `func_start: 71`
* *Risk/State:* State Mutation `state_mutation: 2136`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 154`, Immutability (const/readonly/final) `immutability_locks: 39`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 118):` Hoption.h, Hparam.h, TArrow.h, TCandle.h, TCanvas.h, TColor.h, TCrown.h, TCutG.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hist/spectrum/src/TSpectrum3.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.154)
- **Top Global Matches:** file_cluster_8: 10.154, file_cluster_3: 15.194, file_cluster_6: 22.198
- **Magnitude:** 10210.46 | **LOC:** 4422 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (98.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TSpectrum3::SearchHighRes` **(Many-Argument Workhorses)** (Impact: 1439.0)
    * *Intent:* /// } /// } /// Double_t *PosX = new Double_t[nfound]; /// Double_t *PosY = new Double_t[nfound]; //...
  * `TSpectrum3::SearchFast` **(Many-Argument Workhorses)** (Impact: 1221.9)
    * *Intent:* /// - source-pointer to the matrix of source spectrum /// - ssizex-x length of source spectrum /// -...
  * `TSpectrum3::SmoothMarkov` **(Many-Argument Workhorses)** (Impact: 368.0)
    * *Intent:* /// } /// } /// s->SmoothMarkov(source,nbinsx,nbinsy,nbinsz,3); /// for (i = 0; i < nbinsx; i++){ //...
  * `TSpectrum3::Background` **(Many-Argument Workhorses)** (Impact: 325.9)
    * *Intent:* /// } /// } /// strcpy(PATH,"spectra3/back_peaks_5ds.spe"); /// out=fopen(PATH,"wb"); /// for(i=0;i<...
  * `TSpectrum3::Deconvolution` **(Many-Argument Workhorses)** (Impact: 250.4)
    * *Intent:* /// } /// } /// s->Deconvolution(source,resp,nbinsx,nbinsy,nbinsz,10,10,2); /// for (i = 0; i < nbin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2050 instances
* *State Mutation (weighted view):* 6458
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1001`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 2358`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 632`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` TH3.h, TMath.h, TSpectrum3.h, TVirtualPad.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `roofit/xroofit/src/xRooNode.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.875)
- **Top Global Matches:** file_cluster_8: 7.875, file_cluster_6: 15.97, file_cluster_3: 22.601
- **Magnitude:** 10094.26 | **LOC:** 12616 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **80**; blast radius 0.026; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Test Surface (formerly Verification) (80.0%), Dead Code Surface (formerly Dead Code) (74.0%)
- **Documentation Coverage:** 91.5033% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xRooNode::BuildHistogram` **(Many-Argument Workhorses)** (Impact: 1149.9)
  * `xRooNode::Draw` **(Many-Argument Workhorses)** (Impact: 928.3)
  * `xRooNode::Add` **(Many-Argument Workhorses)** (Impact: 522.6)
  * `xRooNode::Multiply` **(Many-Argument Workhorses)** (Impact: 305.3)
  * `xRooNode::SetBinContent` **(Many-Argument Workhorses)** (Impact: 185.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 948 instances
* *Manual Memory Allocation (weighted view):* 63
* *State Mutation (weighted view):* 2901
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2942`, Structural Keywords (return/def/void/export) `structural_boundaries: 1640`, Calls & Signatures With Arguments `args: 589`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1005`, Commented-Out Code `dead_code: 512`, TODO / Stub Markers `planned_debt: 32`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 99`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 96`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 183`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 222`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 216):` RVersion.h, RooAbsArg.h, RooAbsData.h, RooAddPdf.h, RooAddition.h, RooBinSamplingPdf.h, RooBinning.h, RooCategory.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `misc/minicern/src/zebra.f` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 14.468)
- **Top Global Matches:** file_cluster_3: 14.468, file_cluster_8: 19.02, file_cluster_6: 30.272
- **Magnitude:** 9750.22 | **LOC:** 7291 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.039; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.2%), Complexity Load (formerly Cognitive Load) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MZLIFT` **(Many-Argument Workhorses)** (Impact: 204.8)
    * *Intent:* *-------------------------------------------------------------------------------
  * `RZOPEN` **(Many-Argument Workhorses)** (Impact: 167.9)
    * *Intent:* *-------------------------------------------------------------------------------
  * `MZPUSH` **(Many-Argument Workhorses)** (Impact: 163.7)
    * *Intent:* *-------------------------------------------------------------------------------
  * `RZREAD` **(Many-Argument Workhorses)** (Impact: 155.3)
    * *Intent:* *-------------------------------------------------------------------------------
  * `MZIOCH` **(Many-Argument Workhorses)** (Impact: 150.9)
    * *Intent:* *-------------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2124 instances
* *State Mutation (weighted view):* 6869
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1161`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 759`, Process Exit, Eval & Shell Execution `high_risk_execution: 41`, State Mutation `state_mutation: 2621`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 89`, Public / Exported Surface `api: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Immutability (const/readonly/final) `immutability_locks: 89`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.039
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hist/spectrum/src/TSpectrum2Fit.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.835)
- **Top Global Matches:** file_cluster_6: 6.835, file_cluster_4: 8.131, file_cluster_15: 15.703
- **Magnitude:** 8879.0 | **LOC:** 5877 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TSpectrum2Fit::FitAwmi` **(Many-Argument Workhorses)** (Impact: 778.4)
    * *Intent:* /// FixPosX, PosY, (Bool_t *) FixPosY, PosX, (Bool_t *) FixPosX, PosY, (Bool_t *) /// FixPosY, Amp, ...
  * `TSpectrum2Fit::FitStiefel` **(Many-Argument Workhorses)** (Impact: 603.2)
    * *Intent:* /// FixPosX, PosY, (Bool_t *) FixPosY, PosX, (Bool_t *) FixPosX, PosY, (Bool_t *) /// FixPosY, Amp, ...
  * `TSpectrum2Fit::Shape2` **(Many-Argument Workhorses)** (Impact: 100.4)
    * *Intent:* /// This function calculates 2D peaks shape function (see manual) /// /// Function parameters: /// -...
  * `TSpectrum2Fit::SetPeakParameters` **(Many-Argument Workhorses)** (Impact: 85.4)
    * *Intent:* /// - fixSigmaY - logical value of sigma y parameter, which allows to fix the parameter (not to fit)...
  * `TSpectrum2Fit::SetFitParameters` **(Many-Argument Workhorses)** (Impact: 71.5)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// This function s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2067 instances
* *State Mutation (weighted view):* 6519
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 982`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 51`
* *Risk/State:* State Mutation `state_mutation: 2385`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 709`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` TMath.h, TSpectrum2Fit.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `graf2d/gpad/src/TPad.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.77)
- **Top Global Matches:** file_cluster_6: 6.77, file_cluster_4: 10.724, file_cluster_8: 15.452
- **Magnitude:** 8652.96 | **LOC:** 7683 | **CtrlFlow:** 35.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **119** in-repo importer(s); it depends on **51**; blast radius 0.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (63.0%)
- **Documentation Coverage:** 3.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TPad::ExecuteEvent` **(Many-Argument Workhorses)** (Impact: 534.0)
    * *Intent:* /// the pad is resized with the rubber rectangle. /// /// If the mouse is clicked inside the pad, th...
  * `TPad::ShowGuidelines` **(Many-Argument Workhorses)** (Impact: 300.6)
    * *Intent:* /// Shows lines to indicate if a TAttBBox2D object is aligned to /// the center or to another object...
  * `TPad::Print` **(Many-Argument Workhorses)** (Impact: 258.2)
    * *Intent:* /// similar to the following one: /// ~~~ {.cpp} /// for (int i=0; i<10; ++i) { /// // fill canvas f...
  * `TPad::ExecuteEventAxis` **(Many-Argument Workhorses)** (Impact: 256.2)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Execute action ...
  * `TPad::BuildLegend` **(Many-Argument Workhorses)** (Impact: 140.4)
    * *Intent:* /// \param[in] option The TLegend option /// /// The caller program owns the returned TLegend. /// /...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1357 instances
* *State Mutation (weighted view):* 4351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1526`, Structural Keywords (return/def/void/export) `structural_boundaries: 388`, Calls & Signatures With Arguments `args: 319`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1637`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 160`
* *Architecture:* Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1017`, Immutability (const/readonly/final) `immutability_locks: 104`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.501
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 104):` TAtt3D.h, TBaseClass.h, TBrowser.h, TBuffer.h, TCanvas.h, TClass.h, TClassTable.h, TColor.h...
  * `Imported By (In-Degree: 119):` (Excluded from Brief to save tokens)

### `graf2d/win32gdk/src/TGWin32.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.49)
- **Top Global Matches:** file_cluster_4: 5.49, file_cluster_15: 9.975, file_cluster_16: 11.214
- **Magnitude:** 8500.82 | **LOC:** 7848 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.024; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.1%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 3.5019% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TGWin32::MapGCValues` **(Many-Argument Workhorses)** (Impact: 248.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Map a GCValues_...
  * `TGWin32::MapEvent` **(Many-Argument Workhorses)** (Impact: 211.9)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Map Event_t str...
  * `TGWin32::RequestString` **(Many-Argument Workhorses)** (Impact: 181.4)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Request a strin...
  * `TGWin32::RequestLocator` **(Many-Argument Workhorses)** (Impact: 105.6)
    * *Intent:* /// mode=1 sample /// /// Request locator: /// return button number 1 = left is pressed /// 2 = midd...
  * `TGWin32::UpdateMarkerStyle` **(I/O & Config Routines)** (Impact: 102.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// ///
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 1491 instances
* *Manual Memory Allocation (weighted view):* 21
* *State Mutation (weighted view):* 5072
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1213`, Structural Keywords (return/def/void/export) `structural_boundaries: 443`, Calls & Signatures With Arguments `args: 353`, Function Declarations `func_start: 256`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 2090`, Commented-Out Code `dead_code: 14`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 216`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Imports & Includes `import: 34`
* *Defense:* Documentation Blocks `doc: 524`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 74):` GuiTypes.h, KeySymbols.h, RStipples.h, TApplication.h, TClassTable.h, TColor.h, TEnv.h, TError.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hist/hist/src/TH1.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.942)
- **Top Global Matches:** file_cluster_4: 6.942, file_cluster_6: 10.281, file_cluster_15: 12.882
- **Magnitude:** 8280.64 | **LOC:** 10696 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **349** in-repo importer(s); it depends on **45**; blast radius 0.834; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (80.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 0.6897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TH1::Chi2TestX` **(Many-Argument Workhorses)** (Impact: 336.1)
    * *Intent:* /// - For unweighted weighted comparison /// - igood=1'There is a bin in the 1st histogram with less...
  * `TH1::LabelsOption` **(Many-Argument Workhorses)** (Impact: 290.5)
    * *Intent:* /// - "a" sort by alphabetic order /// - ">" sort by decreasing values /// - "<" sort by increasing ...
  * `TH1::Add` **(Many-Argument Workhorses)** (Impact: 135.9)
    * *Intent:* /// you should call Sumw2 before making this operation. /// This is particularly important if you fi...
  * `TH1::KolmogorovTest` **(Many-Argument Workhorses)** (Impact: 111.3)
    * *Intent:* /// /// 1. The value of PROB should not be expected to have exactly the correct /// distribution for...
  * `TH1::Rebin` **(Many-Argument Workhorses)** (Impact: 106.7)
    * *Intent:* /// in the original histogram. If a bin edge in the new histogram is /// in the middle of a bin in t...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1343 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 4075
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1542`, Structural Keywords (return/def/void/export) `structural_boundaries: 524`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 290`
* *Risk/State:* State Mutation `state_mutation: 1389`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 152`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2430`, Immutability (const/readonly/final) `immutability_locks: 310`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.834
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 86):` BinData.h, DataRange.h, HFitInterface.h, GoFTest.h, MinimizerOptions.h, QuantFuncMathCore.h, TBrowser.h, TBuffer.h...
  * `Imported By (In-Degree: 349):` (Excluded from Brief to save tokens)

### `hist/histpainter/src/TGraphPainter.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.294)
- **Top Global Matches:** file_cluster_3: 7.294, file_cluster_8: 27.355, file_cluster_6: 40.428
- **Magnitude:** 8155.6 | **LOC:** 5681 | **CtrlFlow:** 37.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.9%)
- **Documentation Coverage:** 3.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TGraphPainter::PaintGrapHist` **(Many-Argument Workhorses)** (Impact: 650.9)
    * *Intent:* /// |"R" | Graph is drawn horizontally, parallel to X axis. (default is vertically, parallel to Y ax...
  * `TGraphPainter::PaintGraph` **(Many-Argument Workhorses)** (Impact: 414.2)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Control functi...
  * `TGraphPainter::PaintGraphMultiErrors` **(Many-Argument Workhorses)** (Impact: 291.4)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Paint this TGr...
  * `TGraphPainter::PaintGraphBentErrors` **(Many-Argument Workhorses)** (Impact: 247.7)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Paint this TGr...
  * `TGraphPainter::PaintGraphAsymmErrors` **(Many-Argument Workhorses)** (Impact: 236.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// [Paint this TGr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1507 instances
* *State Mutation (weighted view):* 4663
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1327`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 1649`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 101`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` TArrow.h, TCanvas.h, TF1.h, TFrame.h, TGaxis.h, TGraph.h, TGraph2D.h, TGraphAsymmErrors.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `hist/hist/src/TFormula_v5.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.963)
- **Top Global Matches:** file_cluster_8: 8.963, file_cluster_6: 9.779, file_cluster_4: 17.634
- **Magnitude:** 7635.2 | **LOC:** 4559 | **CtrlFlow:** 53.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 0.026; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 3.2787% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TFormula::Analyze` **(Many-Argument Workhorses)** (Impact: 1802.8)
    * *Intent:* /// /// and write your own constructor /// /// ~~~ {.cpp} /// MyClass::MyClass(const char *name,cons...
  * `TFormula::EvalParOld` **(Many-Argument Workhorses)** (Impact: 379.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Evaluate this f...
  * `TFormula::EvalParFast` **(Many-Argument Workhorses)** (Impact: 275.9)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Evaluate this f...
  * `TFormula::GetExpFormula` **(Compute Cores)** (Impact: 121.0)
    * *Intent:* /// expression originally assigned to the TFormula instance, i.e. that /// the string returned by Ge...
  * `TFormula::Optimize` **(I/O & Config Routines)** (Impact: 120.6)
    * *Intent:* /// ~~~ {.cpp} /// switch(GetActionOptimized(0)){ /// case kData : {fOptimal= (TFormulaPrimitive::TF...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1323 instances
* *State Mutation (weighted view):* 4105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1481`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 53`
* *Risk/State:* State Mutation `state_mutation: 1459`, Commented-Out Code `dead_code: 22`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 454`, Immutability (const/readonly/final) `immutability_locks: 85`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 39):` TBuffer.h, TClass.h, TError.h, TFunction.h, TInterpreter.h, TMath.h, TMethodCall.h, TObjString.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `graf2d/asimage/src/TASImage.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.501)
- **Top Global Matches:** file_cluster_8: 7.501, file_cluster_6: 9.684, file_cluster_4: 18.071
- **Magnitude:** 7392.56 | **LOC:** 6859 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **40**; blast radius 0.031; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (38.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TASImage::Gradient` **(Many-Argument Workhorses)** (Impact: 186.8)
    * *Intent:* /// in turn, at the intervals given by the offsets attribute. /// /// \param[in] offsets Whitespace-...
  * `TASImage::CopyArea` **(Many-Argument Workhorses)** (Impact: 179.0)
    * *Intent:* /// kGXnoop, // dst /// kGXxor, // src XOR dst /// kGXor, // src OR dst /// kGXnor, // NOT src AND N...
  * `TASImage::MapFileTypes` **(Many-Argument Workhorses)** (Impact: 150.0)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Map file type t...
  * `TASImage::DrawText` **(Many-Argument Workhorses)** (Impact: 128.9)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Draw text at th...
  * `TASImage::Paint` **(Compute Cores)** (Impact: 125.7)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Paint image. //...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1174 instances
* *Manual Memory Allocation (weighted view):* 41
* *State Mutation (weighted view):* 3735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1218`, Structural Keywords (return/def/void/export) `structural_boundaries: 369`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 127`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1387`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* File & Network I/O `io: 8`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 508`, Immutability (const/readonly/final) `immutability_locks: 99`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.031
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` RConfigure.h, TASImage.h, TASImagePlugin.h, TASPolyUtils.c, TArrayD.h, TArrayL.h, TBuffer.h, TColor.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tree/treeplayer/src/TTreeFormula.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.008)
- **Top Global Matches:** file_cluster_8: 7.008, file_cluster_6: 16.846, file_cluster_3: 20.733
- **Magnitude:** 7271.18 | **LOC:** 5986 | **CtrlFlow:** 42.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **41**; blast radius 0.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (48.7%)
- **Documentation Coverage:** 26.5625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TTreeFormula::ParseWithLeaf` **(Many-Argument Workhorses)** (Impact: 1469.2)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Decompose 'expr...
  * `TTreeFormula::EvalInstance` **(Many-Argument Workhorses)** (Impact: 501.8)
    * *Intent:* /// if (tfv.GetNdata() > 1) /// tfv.EvalInstance(1) /// t.GetEntry(1); /// if (tfv1.GetNdata() > 0) ...
  * `TTreeFormula::FindLeafForExpression` **(Many-Argument Workhorses)** (Impact: 447.4)
    * *Intent:* /// Look for the leaf corresponding to the start of expression. /// It returns the corresponding lea...
  * `TTreeFormula::PrintValue` **(Many-Argument Workhorses)** (Impact: 177.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Return value of...
  * `TTreeFormula::DefinedVariable` **(Many-Argument Workhorses)** (Impact: 164.3)
    * *Intent:* /// - Branch_Name.Leaf_Name[OtherLeaf_Name] /// - Branch_Name.Datamember_Name /// - '.' can be repla...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 964 instances
* *State Mutation (weighted view):* 3001
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1624`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1073`, Commented-Out Code `dead_code: 67`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 229`, Immutability (const/readonly/final) `immutability_locks: 103`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.056
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 71):` TArrayI.h, TAxis.h, TBranch.h, TBranchElement.h, TBranchObject.h, TBuffer.h, TClonesArray.h, TCutG.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `math/matrix/src/TDecompSparse.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.258)
- **Top Global Matches:** file_cluster_3: 8.258, file_cluster_8: 17.051, file_cluster_6: 29.849
- **Magnitude:** 6704.92 | **LOC:** 2730 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TDecompSparse::Factor_sub2` **(Many-Argument Workhorses)** (Impact: 581.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Help routine fo...
  * `TDecompSparse::InitPivot_sub2` **(Many-Argument Workhorses)** (Impact: 412.9)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Help routine fo...
  * `TDecompSparse::Factor` **(Many-Argument Workhorses)** (Impact: 258.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Factorization r...
  * `TDecompSparse::InitPivot_sub1` **(Many-Argument Workhorses)** (Impact: 159.2)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Help routine fo...
  * `TDecompSparse::InitPivot` **(Many-Argument Workhorses)** (Impact: 151.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Setup Pivoting ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1318 instances
* *State Mutation (weighted view):* 4095
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 623`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 1459`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 84`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` TDecompSparse.h, TMath.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `graf3d/gl/src/gl2ps.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.937)
- **Top Global Matches:** file_cluster_4: 6.937, file_cluster_6: 7.411, file_cluster_15: 14.568
- **Magnitude:** 6220.0 | **LOC:** 6035 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.023; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gl2psBeginPage` **(Many-Argument Workhorses)** (Impact: 156.3)
    * *Intent:* /********************************************************************* * * Public routines * *******...
  * `gl2psParseFeedbackBuffer` **(Compute Cores)** (Impact: 110.6)
  * `gl2psPrintPostScriptPrimitive` **(Compute Cores)** (Impact: 100.2)
  * `gl2psPrintPostScriptPixmap` **(Many-Argument Workhorses)** (Impact: 92.0)
  * `gl2psPrintSVGPrimitive` **(Compute Cores)** (Impact: 78.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1107 instances
* *State Mutation (weighted view):* 3590
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1049`, Structural Keywords (return/def/void/export) `structural_boundaries: 448`, Calls & Signatures With Arguments `args: 386`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1376`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 32`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` cfloat, cmath, cstdarg, cstring, ctime, gl2ps.h, png.h, string...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `bindings/pyroot/pythonizations/test/ml_dataloader.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.362)
- **Top Global Matches:** file_cluster_6: 11.362, file_cluster_8: 15.344, file_cluster_4: 16.468
- **Magnitude:** 6207.58 | **LOC:** 6444 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (81.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.2%), Complexity Load (formerly Cognitive Load) (33.8%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 99.2063% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test06_multiple_target_columns` **(I/O & Config Routines)** (Impact: 35.7)
  * `test12_PyTorch` **(I/O & Config Routines)** (Impact: 35.7)
  * `test13_TensorFlow` **(I/O & Config Routines)** (Impact: 35.7)
  * `test06_multiple_target_columns` **(I/O & Config Routines)** (Impact: 35.7)
  * `test12_PyTorch` **(I/O & Config Routines)** (Impact: 35.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 956 instances
* *State Mutation (weighted view):* 3923
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 980`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 365`, State Mutation `state_mutation: 2011`, Duplicated Logic `duplicate_logic: 25`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 131`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 1`, Test Assertions `test: 905`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` ROOT, numpy, os, random, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `hist/spectrum/src/TSpectrum2Transform.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.875)
- **Top Global Matches:** file_cluster_3: 10.875, file_cluster_8: 13.822, file_cluster_6: 26.503
- **Magnitude:** 5918.76 | **LOC:** 2788 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (40.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TSpectrum2Transform::General2` **(Many-Argument Workhorses)** (Impact: 573.5)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// /// This functi...
  * `TSpectrum2Transform::Transform` **(Many-Argument Workhorses)** (Impact: 249.9)
    * *Intent:* /// } /// TSpectrumTransform2 *t = new TSpectrumTransform2(256,256); /// t->SetTransformType(t->kTra...
  * `TSpectrum2Transform::FilterZonal` **(Many-Argument Workhorses)** (Impact: 240.1)
    * *Intent:* /// t->SetTransformType(t->kTransformCos,0); /// t->SetRegion(0,255,128,255); /// t->FilterZonal(sou...
  * `TSpectrum2Transform::Enhance` **(Many-Argument Workhorses)** (Impact: 238.4)
    * *Intent:* /// for (i = 0; i < nbinsx; i++){ /// for (j = 0; j < nbinsy; j++){ /// source[i][j] = trans->GetBin...
  * `TSpectrum2Transform::FourCos2` **(Many-Argument Workhorses)** (Impact: 237.5)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// /// This functi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1274 instances
* *State Mutation (weighted view):* 3928
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 751`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 1380`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 317`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` TMath.h, TSpectrum2Transform.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `io/io/src/TStreamerInfo.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_8: 6.605, file_cluster_6: 12.721, file_cluster_4: 21.243
- **Magnitude:** 5886.04 | **LOC:** 6086 | **CtrlFlow:** 43.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **39**; blast radius 0.107; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (57.0%)
- **Documentation Coverage:** 33.7079% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TStreamerInfo::PrintValueAux` **(Many-Argument Workhorses)** (Impact: 433.5)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// print value of ...
  * `TStreamerInfo::BuildOld` **(I/O & Config Routines)** (Impact: 422.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// rebuild the TSt...
  * `TStreamerInfo::CompareContent` **(Many-Argument Workhorses)** (Impact: 290.5)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Return True if ...
  * `TStreamerInfo::BuildCheck` **(Many-Argument Workhorses)** (Impact: 282.4)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Check if built ...
  * `TStreamerInfo::Build` **(Compute Cores)** (Impact: 271.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Build the I/O d...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 647 instances
* *Manual Memory Allocation (weighted view):* 52
* *State Mutation (weighted view):* 2043
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1561`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 259`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 749`, Commented-Out Code `dead_code: 39`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 189`, Immutability (const/readonly/final) `immutability_locks: 146`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.107
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 79):` TArrayC.h, TArrayD.h, TArrayF.h, TArrayI.h, TArrayL.h, TArrayS.h, TBaseClass.h, TBuffer.h...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `test/stressLinear.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.687)
- **Top Global Matches:** file_cluster_8: 12.687, file_cluster_3: 12.961, file_cluster_6: 24.938
- **Magnitude:** 5741.42 | **LOC:** 4434 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (45.9%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 61.0208% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mstress_vm_multiplications` **(I/O & Config Routines)** (Impact: 429.9)
    * *Intent:* // //------------------------------------------------------------------------ // Verify vector-matri...
  * `mstress_inversion` **(I/O & Config Routines)** (Impact: 425.1)
    * *Intent:* // //------------------------------------------------------------------------ // Verify matrix inver...
  * `spstress_mm_multiplications` **(I/O & Config Routines)** (Impact: 404.4)
    * *Intent:* // //------------------------------------------------------------------------ // Verify matrix multi...
  * `mstress_mm_multiplications` **(I/O & Config Routines)** (Impact: 373.6)
    * *Intent:* // //------------------------------------------------------------------------ // Verify matrix multi...
  * `spstress_vm_multiplications` **(I/O & Config Routines)** (Impact: 371.0)
    * *Intent:* // //------------------------------------------------------------------------ // Verify vector-matri...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 774 instances
* *State Mutation (weighted view):* 2404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 731`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 856`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 142`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 62):` TArrayD.h, TBenchmark.h, TDecompBK.h, TDecompChol.h, TDecompLU.h, TDecompQRH.h, TDecompSVD.h, TFile.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tree/tree/src/TTree.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.304)
- **Top Global Matches:** file_cluster_6: 5.304, file_cluster_4: 10.636, file_cluster_8: 14.275
- **Magnitude:** 5596.54 | **LOC:** 10139 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **301** in-repo importer(s); it depends on **77**; blast radius 0.747; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (87.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 5.7592% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TTree::CheckBranchAddressType` **(Many-Argument Workhorses)** (Impact: 204.7)
    * *Intent:* /// - kMissingCompiledCollectionProxy (-3) : Missing compiled collection proxy for a compiled collec...
  * `TTree::BranchOld` **(Many-Argument Workhorses)** (Impact: 171.3)
    * *Intent:* /// ~~~ {.cpp} /// tree.Branch("B1.","MyClass",&b1,8000,1); /// tree.Branch("B2.","MyClass",&b2,8000...
  * `TTree::ReadStream` **(Many-Argument Workhorses)** (Impact: 149.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Create or simpl...
  * `TTree::CopyEntries` **(Many-Argument Workhorses)** (Impact: 139.4)
    * *Intent:* /// /// See TTree::CloneTree for a detailed explanation of the semantics of these 3 options. /// ///...
  * `TTree::BronchExec` **(Many-Argument Workhorses)** (Impact: 139.3)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// Helper function...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 635 instances
* *State Mutation (weighted view):* 1959
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1419`, Structural Keywords (return/def/void/export) `structural_boundaries: 602`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 689`, Commented-Out Code `dead_code: 9`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 138`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2792`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 176`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.747
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 135):` RConfig.hxx, StringConv.hxx, TIOFeatures.hxx, TThreadExecutor.hxx, TArrayC.h, TBaseClass.h, TBasket.h, TBranchClones.h...
  * `Imported By (In-Degree: 301):` (Excluded from Brief to save tokens)

### `geom/gdml/src/TGDMLParse.cxx` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.34)
- **Top Global Matches:** file_cluster_3: 6.34, file_cluster_8: 19.711, file_cluster_6: 32.644
- **Magnitude:** 5555.78 | **LOC:** 4629 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **40**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 8.7719% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TGDMLParse::ParseGDML` **(Many-Argument Workhorses)** (Impact: 221.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// This function r...
  * `TGDMLParse::VolProcess` **(Many-Argument Workhorses)** (Impact: 217.3)
    * *Intent:* /// In the structure section of the GDML file, volumes can be declared. /// when the volume keyword ...
  * `TGDMLParse::MatProcess` **(Many-Argument Workhorses)** (Impact: 200.6)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// In the material...
  * `TGDMLParse::EleProcess` **(Many-Argument Workhorses)** (Impact: 129.8)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// When the elemen...
  * `TGDMLParse::BooSolid` **(Many-Argument Workhorses)** (Impact: 88.1)
    * *Intent:* //////////////////////////////////////////////////////////////////////////////// /// In the solid se...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 952 instances
* *State Mutation (weighted view):* 2941
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1115`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 57`
* *Risk/State:* State Mutation `state_mutation: 1037`, Commented-Out Code `dead_code: 11`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Imports & Includes `import: 40`
* *Defense:* Documentation Blocks `doc: 231`, Immutability (const/readonly/final) `immutability_locks: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 76):` TGDMLMatrix.h, TGDMLParse.h, TGeant4SystemOfUnits.h, TGeoArb8.h, TGeoBBox.h, TGeoBoolNode.h, TGeoCompositeShape.h, TGeoCone.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `math/mathcore/inc/TMath.h` (CPP) | Magnitude: 855.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 590), Structural Keywords (return/def/void/export) (structural_boundaries: 369), Documentation Blocks (doc: 241), Calls & Signatures With Arguments (args: 198)
- `test/stressMathCore.cxx` (CPP) | Magnitude: 951.76 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 847), State Mutation (state_mutation: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 276), Variable Declarations (core_var_decl: 248)
- `math/vecops/inc/ROOT/RVec.hxx` (CPP) | Magnitude: 1416.32 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1517), Structural Keywords (return/def/void/export) (structural_boundaries: 877), Documentation Blocks (doc: 723), Pointers & Addressing (pointers: 588)
- `math/smatrix/inc/Math/CholeskyDecomp.h` (CPP) | Magnitude: 764.94 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 665), Structural Keywords (return/def/void/export) (structural_boundaries: 286), State Mutation (state_mutation: 177), Immutability (const/readonly/final) (immutability_locks: 138)
- `core/multiproc/inc/ROOT/TProcessExecutor.hxx` (CPP) | Magnitude: 142.08 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 119), Variable Declarations (core_var_decl: 53), Documentation Blocks (doc: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tree/dataframe/test/dataframe_friends.cxx` (CPP) | Magnitude: 91.44 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 271), Pointers & Addressing (pointers: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Variable Declarations (core_var_decl: 84)
- `tree/dataframe/test/dataframe_vecops.cxx` (CPP) | Magnitude: 59.56 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 19)
- `tree/dataframe/test/dataframe_simple.cxx` (CPP) | Magnitude: 343.68 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 661), Structural Keywords (return/def/void/export) (structural_boundaries: 276), Variable Declarations (core_var_decl: 234), Pointers & Addressing (pointers: 193)
- `roottest/root/dataframe/testIMT.cxx` (CPP) | Magnitude: 65.64 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 30)
- `ui5/eve7/controller/MainMini.controller.js` (JAVASCRIPT) | Magnitude: 50.68 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `graf3d/g3d/inc/TMarker3DBox.h` (CPP) | Magnitude: 25.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 17), Pointers & Addressing (pointers: 17)
- `math/experimental/genvectorx/inc/MathX/GenVectorX/PtEtaPhiE4D.h` (CPP) | Magnitude: 181.34 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Function Declarations (func_start: 53), Immutability (const/readonly/final) (immutability_locks: 47)
- `math/experimental/genvectorx/inc/MathX/GenVectorX/PtEtaPhiM4D.h` (CPP) | Magnitude: 206.5 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Function Declarations (func_start: 56), Immutability (const/readonly/final) (immutability_locks: 43)
- `tmva/tmva/inc/TMVA/DNN/Layer.h` (CPP) | Magnitude: 94.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Function Declarations (func_start: 46), Immutability (const/readonly/final) (immutability_locks: 45)
- `geom/geombuilder/src/TGeoManagerEditor.cxx` (CPP) | Magnitude: 608.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 966), Pointers & Addressing (pointers: 780), Manual Memory Allocation (memory_alloc: 316), State Mutation (state_mutation: 224)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tutorials/legacy/spectrum/Background_decr.C` (C) | Magnitude: 21.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Pointers & Addressing (pointers: 16), Documentation Blocks (doc: 8), State Mutation (state_mutation: 5)
- `tutorials/legacy/spectrum/Background_incr.C` (C) | Magnitude: 21.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Pointers & Addressing (pointers: 16), Documentation Blocks (doc: 8), State Mutation (state_mutation: 5)
- `graf3d/eve/src/TEveDigitSet.cxx` (CPP) | Magnitude: 174.16 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Documentation Blocks (doc: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Pointers & Addressing (pointers: 37)
- `tutorials/legacy/spectrum/Background_compton.C` (C) | Magnitude: 21.02 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Pointers & Addressing (pointers: 16), Documentation Blocks (doc: 9), State Mutation (state_mutation: 5)
- `io/io/inc/ROOT/RRawFileUnix.hxx` (CPP) | Magnitude: 3.6 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 7), Immutability (const/readonly/final) (immutability_locks: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `bindings/pyroot/pythonizations/test/tobject_comparisonops.py` (PYTHON) | Magnitude: 49.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Test Assertions (test: 37), State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 18)
- `io/doc/v532/index.html` (HTML) | Magnitude: 20.44 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 39), Calls & Signatures With Arguments (args: 34), Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 19)
- `bindings/pyroot/pythonizations/test/th1.py` (PYTHON) | Magnitude: 40.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 10), Test Assertions (test: 10)
- `bindings/distrdf/test/test_operation.py` (PYTHON) | Magnitude: 72.88 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Test Assertions (test: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Public / Exported Surface (api: 22)
- `roofit/roostats/test/testSPlot.cxx` (CPP) | Magnitude: 3.32 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Imports & Includes (import: 8), Pointers & Addressing (pointers: 4), Test Assertions (test: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `core/meta/inc/TMethodCall.h` (CPP) | Magnitude: 36.38 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 82), Space Indentation (indent_spaces: 79), Pointers & Addressing (pointers: 74), Immutability (const/readonly/final) (immutability_locks: 52)
- `tutorials/io/tree/tree142_parallelcoordtrans.C` (C) | Magnitude: 44.6 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Pointers & Addressing (pointers: 91), State Mutation (state_mutation: 32), Variable Declarations (core_var_decl: 31)
- `core/clingutils/src/unordered_multimapLinkdef.h` (CPP) | Magnitude: 15.42 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Imports & Includes (import: 2)
- `roottest/root/io/evolution/runReadFixedArrayNewWithOld.C` (C) | Magnitude: 3.14 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Pointers & Addressing (pointers: 7), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 5)
- `roottest/root/io/evolution/runReadFixedArrayOldWithNew.C` (C) | Magnitude: 3.14 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Pointers & Addressing (pointers: 7), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `math/minuit2/inc/Minuit2/FumiliChi2FCN.h` (CPP) | Magnitude: 22.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Immutability (const/readonly/final) (immutability_locks: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Documentation Blocks (doc: 8)
- `math/unuran/test/unuranSampler.cxx` (CPP) | Magnitude: 65.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Pointers & Addressing (pointers: 84), Test Assertions (test: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `tmva/tmva/inc/TMVA/DNN/RMSProp.h` (CPP) | Magnitude: 88.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Pointers & Addressing (pointers: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 16)
- `tutorials/visualisation/rcanvas/th1_twoscales.cxx` (CPP) | Magnitude: 14.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Pointers & Addressing (pointers: 16), Documentation Blocks (doc: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `tutorials/io/ntuple/ntpl005_introspection.C` (C) | Magnitude: 20.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Pointers & Addressing (pointers: 21), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `bindings/pyroot/pythonizations/test/uhi_indexing.py` (PYTHON) | Magnitude: 378.68 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 259), Structural Keywords (return/def/void/export) (structural_boundaries: 105), State Mutation (state_mutation: 78), Variable Declarations (core_var_decl: 69)
- `roottest/root/io/customStreamer/testMemberStreamer2.C` (C) | Magnitude: 45.0 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Pointers & Addressing (pointers: 21), Branches & Conditionals (branch: 8)
- `bindings/pyroot/pythonizations/python/ROOT/_pythonization/_tbrowser.py` (PYTHON) | Magnitude: 16.32 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 4), Calls & Signatures With Arguments (args: 3)
- `bindings/pyroot/pythonizations/python/ROOT/_pythonization/_rfile.py` (PYTHON) | Magnitude: 86.94 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 26), Calls & Signatures With Arguments (args: 15)
- `bindings/pyroot/pythonizations/test/uhi_plotting.py` (PYTHON) | Magnitude: 35.52 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 8), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `core/clingutils/inc/root_std_complex.h` (CPP) | Magnitude: 15.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 4), Defensive Checks (assert/try/guards) (safety: 4), Math & Scientific Calls (scientific: 4)
- `roofit/roofit/test/vectorisedPDFs/testBukin.cxx` (CPP) | Magnitude: 6.14 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Pointers & Addressing (pointers: 11), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 9)
- `tutorials/visualisation/cocoa/grad2.C` (C) | Magnitude: 13.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Pointers & Addressing (pointers: 14), Immutability (const/readonly/final) (immutability_locks: 10), Documentation Blocks (doc: 8)
- `hist/histv7/benchmark/hist_benchmark_stats.cxx` (CPP) | Magnitude: 32.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Pointers & Addressing (pointers: 16), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `tutorials/analysis/unfold/testUnfold5b.C` (C) | Magnitude: 8.92 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 63), Space Indentation (indent_spaces: 57), Pointers & Addressing (pointers: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `roottest/root/meta/genreflex/TClass/class6.h` (CPP) | Magnitude: 6.96 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Documentation Blocks (doc: 8), Manual Memory Allocation (memory_alloc: 4), Public / Exported Surface (api: 3)
- `roofit/roofitcore/test/testRooCategory.cxx` (CPP) | Magnitude: 3.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `tutorials/roofit/roofit/rf602_chi2fit.C` (C) | Magnitude: 3.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Documentation Blocks (doc: 10), Imports & Includes (import: 8), Pointers & Addressing (pointers: 6)
- `tutorials/roofit/roofit/rf109_chi2residpull.C` (C) | Magnitude: 3.82 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Pointers & Addressing (pointers: 28), Documentation Blocks (doc: 12), Imports & Includes (import: 7)
- `roottest/cling/dict/MyTestClass.h` (CPP) | Magnitude: 3.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Preprocessor Directives & Macros (macros: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `graf2d/cocoa/src/X11Events.mm` (OBJECTIVE-C) | Magnitude: 1031.72 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 968), Branches & Conditionals (branch: 205), State Mutation (state_mutation: 150), Short-Circuit Boolean Operators (short_circuit: 140)
- `roofit/roostats/src/ProfileLikelihoodCalculator.cxx` (CPP) | Magnitude: 129.8 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Pointers & Addressing (pointers: 49), Variable Declarations (core_var_decl: 45), Branches & Conditionals (branch: 42)
- `io/io/src/TMemFile.cxx` (CPP) | Magnitude: 493.86 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Pointers & Addressing (pointers: 133), State Mutation (state_mutation: 101), Variable Declarations (core_var_decl: 94)
- `tmva/sofie/inc/TMVA/SOFIE_common.hxx` (CPP) | Magnitude: 671.9 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), Structural Keywords (return/def/void/export) (structural_boundaries: 175), Immutability (const/readonly/final) (immutability_locks: 141), Pointers & Addressing (pointers: 130)
- `roottest/root/tree/cache/runautocache.C` (C) | Magnitude: 190.32 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 298), Pointers & Addressing (pointers: 114), Print / Console Output (debug_prints: 81), Branches & Conditionals (branch: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `graf2d/quartz/src/QuartzText.mm` (OBJECTIVE-C) | Magnitude: 164.8 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Immutability (const/readonly/final) (immutability_locks: 39), Variable Declarations (core_var_decl: 38), Pointers & Addressing (pointers: 37)
- `io/io/inc/TBufferJSON.h` (CPP) | Magnitude: 22.0 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Immutability (const/readonly/final) (immutability_locks: 225), Pointers & Addressing (pointers: 182), Structural Keywords (return/def/void/export) (structural_boundaries: 176)
- `tree/dataframe/inc/ROOT/RDF/RDSColumnReader.hxx` (CPP) | Magnitude: 5.36 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 3), Pointers & Addressing (pointers: 3), Space Indentation (indent_spaces: 3)
- `tree/ntuple/inc/ROOT/RField/RFieldSTLMisc.hxx` (CPP) | Magnitude: 135.88 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Immutability (const/readonly/final) (immutability_locks: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 152), Defensive Checks (assert/try/guards) (safety: 131)
- `tree/ntuple/inc/ROOT/RField.hxx` (CPP) | Magnitude: 166.06 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 293), Immutability (const/readonly/final) (immutability_locks: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Pointers & Addressing (pointers: 146)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `hist/unfold/src/TUnfoldDensity.cxx` (CPP) | Magnitude: 1102.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 742), Documentation Blocks (doc: 448), Pointers & Addressing (pointers: 335), Branches & Conditionals (branch: 181)
- `hist/hist/src/TH3.cxx` (CPP) | Magnitude: 5442.42 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2630), Pointers & Addressing (pointers: 973), State Mutation (state_mutation: 938), Branches & Conditionals (branch: 741)
- `roofit/histfactory/src/HistoToWorkspaceFactoryFast.cxx` (CPP) | Magnitude: 825.44 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1083), Pointers & Addressing (pointers: 267), Branches & Conditionals (branch: 199), Variable Declarations (core_var_decl: 188)
- `graf2d/win32gdk/gdk/src/gdk/testgdk.c` (C) | Magnitude: 740.04 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 574), State Mutation (state_mutation: 170), Pointers & Addressing (pointers: 138), Variable Declarations (core_var_decl: 95)
- `gui/gui/src/TGSlider.cxx` (CPP) | Magnitude: 492.08 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 360), Branches & Conditionals (branch: 132), Pointers & Addressing (pointers: 119), State Mutation (state_mutation: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `net/net/inc/TSecContext.h` (CPP) | Magnitude: 58.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Immutability (const/readonly/final) (immutability_locks: 38), Pointers & Addressing (pointers: 27)
- `tmva/tmva/inc/TMVA/DNN/CNN/ContextHandles.h` (CPP) | Magnitude: 5.94 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 57), Space Indentation (indent_spaces: 50), Variable Declarations (core_var_decl: 19), Pointers & Addressing (pointers: 17)
- `roofit/roofitZMQ/res/RooFit_ZMQ/ZeroMQPoller.h` (CPP) | Magnitude: 16.62 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 7)
- `tutorials/roofit/roostats/rs401c_FeldmanCousins.C` (C) | Magnitude: 15.9 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Pointers & Addressing (pointers: 29), Imports & Includes (import: 20), Documentation Blocks (doc: 16)
- `tutorials/legacy/rootalias.C` (C) | Magnitude: 43.8 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Pointers & Addressing (pointers: 33), Branches & Conditionals (branch: 14), Documentation Blocks (doc: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `gui/guihtml/src/TGHtmlParse.cxx` (CPP) | Magnitude: 1426.8 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 891), State Mutation (state_mutation: 294), Branches & Conditionals (branch: 281), Pointers & Addressing (pointers: 220)
- `hist/hist/src/HFitInterface.cxx` (CPP) | Magnitude: 818.82 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 520), Variable Declarations (core_var_decl: 169), Pointers & Addressing (pointers: 159), Branches & Conditionals (branch: 150)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tmva/pymva/test/generatePyTorchModelMulticlass.py` (PYTHON) | Magnitude: 109.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 26)
- `graf2d/win32gdk/gdk/src/gdk/gdkrectangle.c` (C) | Magnitude: 94.94 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Pointers & Addressing (pointers: 47), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 14)
- `math/mathcore/src/ranluxpp/mulmod.h` (CPP) | Magnitude: 115.1 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 50), State Mutation (state_mutation: 30)
- `roofit/roofitcore/src/RooQuasiRandomGenerator.cxx` (CPP) | Magnitude: 305.96 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), State Mutation (state_mutation: 73), Branches & Conditionals (branch: 30), Variable Declarations (core_var_decl: 24)
- `math/minuit2/src/MnPosDef.cxx` (CPP) | Magnitude: 57.04 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 15), Branches & Conditionals (branch: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `bindings/pyroot/pythonizations/python/ROOT/_facade.py` -> Churn: **73.48%** | Cog Load: 77.9192% | Debt: 8.9261%
- `main/src/RootObjTree.cxx` -> Churn: **72.12%** | Cog Load: 55.5194% | Debt: 0.0%
- `tree/ntuple/src/RFieldMeta.cxx` -> Churn: **70.08%** | Cog Load: 68.7801% | Debt: 99.9849%
- `.github/workflows/root-ci-config/build_root.py` -> Churn: **67.71%** | Cog Load: 62.9275% | Debt: 8.6372%
- `hist/hist/src/TFormula.cxx` -> Churn: **67.13%** | Cog Load: 38.6944% | Debt: 74.6754%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `io/io/src/TStreamerInfo.cxx` -> **ferdymercury** (100.0% isolated ownership) | Magnitude: 5886.04
- `core/unix/src/TUnixSystem.cxx` -> **Chris Burr** (100.0% isolated ownership) | Magnitude: 5506.76
- `test/stressHistogram.cxx` -> **moneta** (100.0% isolated ownership) | Magnitude: 5306.82
- `core/metacling/src/TCling.cxx` -> **Jonas Rembser** (100.0% isolated ownership) | Magnitude: 5233.26
- `core/meta/src/TClass.cxx` -> **silverweed** (100.0% isolated ownership) | Magnitude: 4704.52

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `core/base/inc/Rtypes.h` -> **Severity: 2721.6** (Blast Radius: 27.216 * Doc Risk: 100.0%)
- `core/base/inc/TString.h` -> **Severity: 1948.752** (Blast Radius: 19.772 * Doc Risk: 98.5612%)
- `core/base/inc/TNamed.h` -> **Severity: 1361.6** (Blast Radius: 13.616 * Doc Risk: 100.0%)
- `core/base/inc/TObject.h` -> **Severity: 1222.483** (Blast Radius: 21.876 * Doc Risk: 55.8824%)
- `bindings/pyroot/pythonizations/python/ROOT/__init__.py` -> **Severity: 779.786** (Blast Radius: 12.13 * Doc Risk: 64.2857%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 16367 literal sites + 226 sites through wrappers = 16593
- **`memory_alloc`:** 20480 literal sites + 619 sites through wrappers = 21099
- **`panics_and_aborts`:** 3410 literal sites + 27 sites through wrappers = 3437

- `safemalloc` (macro, memory_alloc, primitive): 83 call sites in 16 files -- `graf2d/asimage/src/libAfterImage/asim_afterbase.h`
- `StartTest` (function, memory_alloc, primitive): 79 call sites in 1 files -- `test/stressGraphics.cxx`
- `safecalloc` (macro, memory_alloc, primitive): 77 call sites in 14 files -- `graf2d/asimage/src/libAfterImage/asim_afterbase.h`
- `gl2psMalloc` (function, memory_alloc, primitive): 62 call sites in 1 files -- `graf3d/gl/src/gl2ps.cxx`
- `string2charptr` (function, memory_alloc, primitive): 25 call sites in 1 files -- `core/dictgen/src/rootcling_impl.cxx`
- `train_and_save` (function, debug_prints, primitive): 25 call sites in 1 files -- `bindings/pyroot/pythonizations/test/generate_keras_sequential.py`
- `TestOptimizeConfigParameters` (function, memory_alloc, via GetOptimiser): 24 call sites in 1 files -- `tmva/tmva/test/TestOptimizeConfigParameters.cxx`
- `create_asimage` (function, memory_alloc, via safecalloc): 21 call sites in 9 files -- `graf2d/asimage/src/libAfterImage/asimage.c`
- `add_xml_buffer_chars` (macro, memory_alloc, via asim_add_xml_buffer_chars): 19 call sites in 1 files -- `graf2d/asimage/src/libAfterImage/asim_afterbase.h`
- `die` (function, debug_prints, primitive): 15 call sites in 2 files -- `.github/workflows/root-ci-config/build_utils.py`
- `die` (function, panics_and_aborts, primitive): 15 call sites in 2 files -- `.github/workflows/root-ci-config/build_utils.py`
- `print` (function, debug_prints, primitive): 15 call sites in 1 files -- `test/stressVector.cxx`
*(+153 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 410377 call pairs -- scoped 53.5%, unique 2.1%, ambiguous 19.7%, external 24.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 332951 | 60.0% | 0.8% | 19.1% | 20.2% |
| c | 48425 | 34.0% | 11.4% | 31.7% | 22.9% |
| python | 20095 | 11.7% | 0.0% | 6.4% | 82.0% |
| javascript | 4382 | 8.8% | 0.0% | 4.7% | 86.5% |
| objective-c | 3159 | 19.9% | 12.1% | 19.5% | 48.5% |
| fortran | 536 | 42.9% | 48.9% | 0.0% | 8.2% |
| m4 | 316 | 6.6% | 0.0% | 0.0% | 93.4% |
| shell | 294 | 11.9% | 0.0% | 0.0% | 88.1% |
| html | 213 | 4.7% | 0.0% | 0.0% | 95.3% |
| makefile | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5893 source files by call graph, 5000 headers by include count, 3192 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `core/base/src/TString.cxx` | 630 (+449 possible) | 1522 | 1373 |
| `core/base/src/TROOT.cxx` | 386 (+132 possible) | 600 | 697 |
| `roottest/python/cpp/AdvancedCpp.C` | 316 (+3 possible) | 648 | 428 |
| `roofit/roofitcore/src/RooGlobalFunc.cxx` | 186 (+48 possible) | 362 | 144 |
| `core/clib/src/snprintf.c` | 184 | 327 | 567 |

| Header | Files that include it |
|---|---|
| `core/base/inc/TROOT.h` | 657 |
| `math/mathcore/inc/TMath.h` | 598 |
| `io/io/inc/TFile.h` | 447 |
| `core/foundation/inc/TError.h` | 419 |
| `core/base/inc/TString.h` | 385 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| glib | 125 | 1383 | 56 |
| numpy | 107 | 108 | 0 |
| pytest | 37 | 37 | 0 |
| clang | 36 | 193 | 0 |
| freetype | 29 | 82 | 27 |
| torch | 19 | 32 | 0 |
| IPython | 13 | 20 | 0 |
| tensorflow | 13 | 34 | 0 |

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
