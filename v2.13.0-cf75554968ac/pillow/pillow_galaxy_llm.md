# ARCHITECTURAL_BRIEF: pillow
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
- **Scope:** 450 analyzed artifact(s), 85002 LOC.
- **Load-bearing artifact:** `pillow-12.2.0/src/PIL/Image.py` -- 248 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pillow-12.2.0/src/PIL/Image.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pillow-12.2.0/src/PIL/Image.py` at magnitude 3297.02 (structural weight, not risk).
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
| Total Artifacts | 1704 |
| Analyzed Artifacts (Scanned) | 450 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1254 |
| Total LOC | 85002 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 26.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4639 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2903 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2185 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 15 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 302 | 49319 | 67.1% |
| C | 107 | 35228 | 23.8% |
| PLAINTEXT | 17 | 0 | 3.8% |
| SHELL | 12 | 171 | 2.7% |
| MARKDOWN | 3 | 0 | 0.7% |
| MAKEFILE | 2 | 167 | 0.4% |
| CSV | 2 | 18 | 0.4% |
| XML | 2 | 0 | 0.4% |
| BATCH | 1 | 64 | 0.2% |
| CSS | 1 | 8 | 0.2% |
| JAVASCRIPT | 1 | 27 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 448 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 29%, Many-Argument Workhorses Files 12%, Data / Markup / Trivial 11%, Large Core Modules (3) 10%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 430 | 95.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 20 | 4.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1254*

**Composition by Extension & Reason:**
- `.png`: 422x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 133x Excluded (Unsupported Extension: '.rst')
- `.tif`: 74x Excluded (Unsupported Extension: '.tif')
- `.bmp`: 71x Excluded (Explicitly Denied Extension: '.bmp')
- `.jpg`: 57x Excluded (Explicitly Denied Extension: '.jpg')
- `.fli`: 44x Excluded (Unsupported Extension: '.fli')
- `.gif`: 40x Excluded (Explicitly Denied Extension: '.gif')
- `.webp`: 36x Excluded (Explicitly Denied Extension: '.webp')
- `.tga`: 35x Excluded (Unsupported Extension: '.tga')
- `.dds`: 33x Excluded (Unsupported Extension: '.dds')
- `.tiff`: 28x Excluded (Explicitly Denied Extension: '.tiff')
- `.ttf`: 20x Excluded (Explicitly Denied Extension: '.ttf')
- `.eps`: 16x Excluded (Explicitly Denied Extension: '.eps')
- `no_extension`: 9x Unsupported Format (.undeterminable), 5x Excluded (Binary Format Detected), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.avif`: 15x Excluded (Unsupported Extension: '.avif')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.9 | 32.9 | 28.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.3 | 54.5 | 54.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 18.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.4 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 19.4 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 77.3 | 91.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1305 | 177 | 7 | `pillow-12.2.0/src/libImaging/Quant.c` |
| cleanup | 2841 | 232 | 14 | `pillow-12.2.0/Tests/test_file_gif.py` |
| guards | 7937 | 331 | 44 | `pillow-12.2.0/Tests/test_file_apng.py` |
| danger | 2147 | 243 | 12 | `pillow-12.2.0/src/PIL/Image.py` |
| concurrency | 71 | 24 | 0 | `pillow-12.2.0/Tests/test_file_gif.py` |
| connectivity | 4541 | 393 | 23 | `pillow-12.2.0/src/libImaging/Imaging.h` |
| io | 2267 | 207 | 13 | `pillow-12.2.0/Tests/test_file_gif.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 82 | 15 | 0 | `pillow-12.2.0/Tests/test_imagegrab.py` |
| time | 36 | 6 | 0 | `pillow-12.2.0/src/libImaging/Quant.c` |
| serialization | 21 | 6 | 0 | `pillow-12.2.0/Tests/test_pickle.py` |
| regex | 119 | 26 | 0 | `pillow-12.2.0/src/PIL/PdfParser.py` |
| events | 51 | 6 | 0 | `pillow-12.2.0/src/PIL/TiffImagePlugin.py` |
| tests | 3803 | 178 | 27 | `pillow-12.2.0/Tests/test_imagedraw.py` |
| docs | 643 | 94 | 3 | `pillow-12.2.0/src/PIL/Image.py` |
| debt | 378 | 99 | 2 | `pillow-12.2.0/src/libImaging/Quant.c` |
| mutation | 35989 | 378 | 202 | `pillow-12.2.0/src/PIL/Image.py` |
| dead_code | 2468 | 314 | 15 | `pillow-12.2.0/Tests/test_imagedraw.py` |
| credential | 22 | 6 | 0 | `pillow-12.2.0/winbuild/build_prepare.py` |
| threat | 138 | 31 | 0 | `pillow-12.2.0/src/PIL/WalImageFile.py` |
| ml_ai | 54 | 20 | 0 | `pillow-12.2.0/src/libImaging/Draw.c` |
| ui | 13 | 5 | 0 | `pillow-12.2.0/src/PIL/ImageDraw2.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.5635**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.1113**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pillow-12.2.0/Tests/test_file_gif.py` (Hits: 124)
- `pillow-12.2.0/Tests/test_file_libtiff.py` (Hits: 123)
- `pillow-12.2.0/Tests/test_file_tiff.py` (Hits: 97)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Image.py** (`pillow-12.2.0/src/PIL/Image.py`) — 248 inbound connections
2. **helper.py** (`pillow-12.2.0/Tests/helper.py`) — 134 inbound connections
3. **ImageFile.py** (`pillow-12.2.0/src/PIL/ImageFile.py`) — 121 inbound connections
4. **Imaging.h** (`pillow-12.2.0/src/libImaging/Imaging.h`) — 79 inbound connections
5. **_binary.py** (`pillow-12.2.0/src/PIL/_binary.py`) — 48 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Image.py** (`pillow-12.2.0/src/PIL/Image.py`) — 45 outbound dependencies
2. **GifImagePlugin.py** (`pillow-12.2.0/src/PIL/GifImagePlugin.py`) — 21 outbound dependencies
3. **PngImagePlugin.py** (`pillow-12.2.0/src/PIL/PngImagePlugin.py`) — 21 outbound dependencies
4. **TiffImagePlugin.py** (`pillow-12.2.0/src/PIL/TiffImagePlugin.py`) — 21 outbound dependencies
5. **helper.py** (`pillow-12.2.0/Tests/helper.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `build_extensions` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/setup.py`) -> Impact: **253.3** | LOC: 513
- `PyImaging_LibTiffEncoderNew` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/encode.c`) -> Impact: **195.7** | LOC: 380
- `_save` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/PIL/TiffImagePlugin.py`) -> Impact: **193.6** | LOC: 312
- `_seek` **(Stateful Encapsulated Methods)** (@ `pillow-12.2.0/src/PIL/GifImagePlugin.py`) -> Impact: **177.0** | LOC: 260
- `convert` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/PIL/Image.py`) -> Impact: **176.8** | LOC: 255
- `ImagingZipEncode` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/libImaging/ZipEncode.c`) -> Impact: **168.3** | LOC: 325
- `bounding_box_and_anchors` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/_imagingft.c`) -> Impact: **161.4** | LOC: 177
- `ImagingJpegEncode` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/libImaging/JpegEncode.c`) -> Impact: **159.4** | LOC: 326
  * *Intent:* /* -------------------------------------------------------------------- */ /* Encoder */ /* ----------------------------------------------------------...
- `_save` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/PIL/PngImagePlugin.py`) -> Impact: **154.6** | LOC: 201
- `font_render_impl` **(Many-Argument Workhorses)** (@ `pillow-12.2.0/src/_imagingft.c`) -> Impact: **152.8** | LOC: 423

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pillow-12.2.0/src/libImaging` | 91 | 31763.52 | 52.84% | 32.91% |
| `pillow-12.2.0/src/PIL` | 105 | 29589.24 | 47.59% | 32.4% |
| `pillow-12.2.0/Tests` | 169 | 15873.54 | 15.8% | 0.0% |
| `pillow-12.2.0/src` | 14 | 9122.82 | 58.98% | 30.14% |
| `pillow-12.2.0` | 7 | 1062.9 | 12.99% | 8.36% |
| `pillow-12.2.0/winbuild` | 3 | 359.06 | 12.51% | 3.77% |
| `pillow-12.2.0/docs/example` | 2 | 335.62 | 53.83% | 0.0% |
| `pillow-12.2.0/src/Tk` | 2 | 321.42 | 36.99% | 5.07% |
| `pillow-12.2.0/checks` | 16 | 287.6 | 17.19% | 46.63% |
| `pillow-12.2.0/depends` | 10 | 141.54 | 13.12% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pillow-12.2.0/src/PIL/_imaging.pyi` -> **100.0%** Exposure
- `pillow-12.2.0/src/PIL/ImageTk.py` -> **100.0%** Exposure
- `pillow-12.2.0/src/PIL/PSDraw.py` -> **100.0%** Exposure
- `pillow-12.2.0/src/libImaging/EpsEncode.c` -> **99.9925%** Exposure
- `pillow-12.2.0/src/libImaging/Chops.c` -> **99.991%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pillow-12.2.0/docs/dater.py` -> **100.0%** Exposure
- `pillow-12.2.0/setup.py` -> **100.0%** Exposure
- `pillow-12.2.0/src/PIL/EpsImagePlugin.py` -> **100.0%** Exposure
- `pillow-12.2.0/src/PIL/GifImagePlugin.py` -> **100.0%** Exposure
- `pillow-12.2.0/src/PIL/Image.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pillow-12.2.0/Tests/test_imagedraw.py` -> **92** Orphaned Functions | **0** Duplicates
- `pillow-12.2.0/Tests/test_file_gif.py` -> **89** Orphaned Functions | **0** Duplicates
- `pillow-12.2.0/Tests/test_image.py` -> **87** Orphaned Functions | **0** Duplicates
- `pillow-12.2.0/Tests/test_file_tiff.py` -> **82** Orphaned Functions | **0** Duplicates
- `pillow-12.2.0/Tests/test_file_jpeg.py` -> **77** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1584` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pillow-12.2.0/src/PIL/Image.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.775)
- **Top Global Matches:** file_cluster_5: 8.775, file_cluster_12: 9.59, file_cluster_4: 10.422
- **Magnitude:** 3297.02 | **LOC:** 4382 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **248** in-repo importer(s); it depends on **45**; blast radius 121.037; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (79.2%), Guard Balance (formerly Safety Score) (78.3%), Complexity Load (formerly Cognitive Load) (53.8%)
- **Documentation Coverage:** 61.0738% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 176.8)
  * `save` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `open` **(Many-Argument Workhorses)** (Impact: 60.5)
  * `resize` **(Many-Argument Workhorses)** (Impact: 59.4)
  * `get_ifd` **(Many-Argument Workhorses)** (Impact: 52.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 477 instances
* *State Mutation (weighted view):* 1542
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 448`, Structural Keywords (return/def/void/export) `structural_boundaries: 558`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 95`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 588`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 146`, Imports & Includes `import: 65`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 98`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 121.037
  * `Betweenness (structural):` 0.039358 | `Closeness (structural):` 0.55392
  * `Imports (Out-Degree: 23):` .BmpImagePlugin, .ExifTags, .GifImagePlugin, .ImageCms, .ImageColor, .ImageFile, .ImageFilter, .ImageMode...
  * `Imported By (In-Degree: 248):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Convert.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.232)
- **Top Global Matches:** file_cluster_4: 7.232, file_cluster_16: 8.068, file_cluster_12: 8.29
- **Magnitude:** 2770.6 | **LOC:** 1774 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `topalette` **(Many-Argument Workhorses)** (Impact: 100.6)
  * `frompalette` **(Many-Argument Workhorses)** (Impact: 85.2)
  * `ImagingConvertTransparent` **(Many-Argument Workhorses)** (Impact: 72.2)
  * `convert` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `tobilevel` **(Many-Argument Workhorses)** (Impact: 27.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 604 instances
* *State Mutation (weighted view):* 1882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 91`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 674`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 99`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.000189 | `Closeness (structural):` 0.041231
  * `Imports (Out-Degree: 7):` Imaging.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/_imaging.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.81)
- **Top Global Matches:** file_cluster_4: 4.81, file_cluster_16: 8.27, file_cluster_12: 9.913
- **Magnitude:** 2679.0 | **LOC:** 4452 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **8**; blast radius 12.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%), Complexity Load (formerly Cognitive Load) (55.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getink` **(Many-Argument Workhorses)** (Impact: 82.0)
  * `_putdata` **(Many-Argument Workhorses)** (Impact: 77.1)
  * `_prepare_lut_table` **(Many-Argument Workhorses)** (Impact: 46.5)
    * *Intent:* /* -------------------------------------------------------------------- */ /* METHODS */ /* --------...
  * `getpixel` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `_point` **(Many-Argument Workhorses)** (Impact: 40.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 354 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 1090
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 527`, Structural Keywords (return/def/void/export) `structural_boundaries: 514`, Calls & Signatures With Arguments `args: 325`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 382`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 44`, Resource Cleanup (close/free/dispose) `cleanup: 60`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.761
  * `Betweenness (structural):` 0.008454 | `Closeness (structural):` 0.07844
  * `Imports (Out-Degree: 39):` Python.h, jconfig.h, jpeglib.h, Imaging.h, math.h, stddef.h, tiffio.h, zlib.h
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Draw.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 4.36)
- **Top Global Matches:** file_cluster_6: 4.36, file_cluster_4: 9.266, file_cluster_8: 14.885
- **Magnitude:** 2471.06 | **LOC:** 2039 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.512; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `polygon_generic` **(Many-Argument Workhorses)** (Impact: 129.4)
    * *Intent:* /* * Filled polygon draw function using scan line algorithm. */
  * `clip_tree_do_clip` **(Many-Argument Workhorses)** (Impact: 123.9)
    * *Intent:* // Outputs a sequence of open-close events (types -1 and 1) for // non-intersecting segments sorted ...
  * `ImagingDrawPolygon` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `hline8` **(Many-Argument Workhorses)** (Impact: 63.2)
  * `line8` **(Many-Argument Workhorses)** (Impact: 51.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 368 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 1251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 285`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 515`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 45`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.512
  * `Betweenness (structural):` 0.000234 | `Closeness (structural):` 0.042316
  * `Imports (Out-Degree: 4):` Imaging.h, math.h, stdint.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/PIL/TiffImagePlugin.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.338)
- **Top Global Matches:** file_cluster_12: 8.338, file_cluster_5: 8.96, file_cluster_4: 9.572
- **Magnitude:** 2416.1 | **LOC:** 2354 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **21**; blast radius 14.875; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Complexity Load (formerly Cognitive Load) (81.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.5057% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_save` **(Many-Argument Workhorses)** (Impact: 193.6)
  * `_setitem` **(Many-Argument Workhorses)** (Impact: 114.2)
  * `_setup` **(Stateful Encapsulated Methods)** (Impact: 90.1)
    * *Intent:* """Setup this image object based on current tags"""
  * `tobytes` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* # FIXME What about tagdata? result = self._pack("Q" if self._bigtiff else "H", len(self._tags_v2)) e...
  * `_seek` **(Stateful Encapsulated Methods)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 412 instances
* *State Mutation (weighted view):* 1373
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 332`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 549`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 69`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.875
  * `Betweenness (structural):` 0.000957 | `Closeness (structural):` 0.291204
  * `Imports (Out-Degree: 9):` .ExifTags, .Image, .ImageFile, .ImageOps, .ImagePalette, .TiffTags, ._binary, ._typing...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Unpack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_4: 6.254, file_cluster_16: 6.814, file_cluster_15: 8.346
- **Magnitude:** 2335.7 | **LOC:** 1862 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack1` **(Stateful Encapsulated Methods)** (Impact: 39.6)
    * *Intent:* /* Unpack to "1" image */
  * `unpack1I` **(Stateful Encapsulated Methods)** (Impact: 39.6)
  * `unpack1R` **(Stateful Encapsulated Methods)** (Impact: 39.6)
  * `unpack1IR` **(Stateful Encapsulated Methods)** (Impact: 39.6)
  * `unpackP1` **(Stateful Encapsulated Methods)** (Impact: 23.6)
    * *Intent:* /* Unpack to "P" image */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 491 instances
* *State Mutation (weighted view):* 1560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 578`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 95`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.293
  * `Betweenness (structural):` 0.000199 | `Closeness (structural):` 0.044543
  * `Imports (Out-Degree: 2):` Convert.h, Imaging.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Quant.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.37)
- **Top Global Matches:** file_cluster_6: 6.37, file_cluster_8: 11.316, file_cluster_4: 13.803
- **Magnitude:** 2270.32 | **LOC:** 1881 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitlists` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `ImagingQuantize` **(Many-Argument Workhorses)** (Impact: 111.5)
  * `quantize` **(Many-Argument Workhorses)** (Impact: 94.6)
  * `k_means` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `compute_palette_from_median_cut` **(Many-Argument Workhorses)** (Impact: 55.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 438 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 486`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.001417 | `Closeness (structural):` 0.041231
  * `Imports (Out-Degree: 12):` Imaging.h, QuantHash.h, QuantHeap.h, QuantOctree.h, QuantPngQuant.h, QuantTypes.h, math.h, memory.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Reduce.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 13.096)
- **Top Global Matches:** file_cluster_3: 13.096, file_cluster_8: 16.979, file_cluster_6: 28.718
- **Magnitude:** 2181.78 | **LOC:** 1519 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ImagingReduceNxN` **(Many-Argument Workhorses)** (Impact: 99.1)
  * `ImagingReduceCorners_32bpc` **(Many-Argument Workhorses)** (Impact: 73.7)
  * `ImagingReduceCorners` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `ImagingReduce` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `ImagingReduceNxN_32bpc` **(Many-Argument Workhorses)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 435 instances
* *State Mutation (weighted view):* 1417
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 267`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, State Mutation `state_mutation: 547`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.041231
  * `Imports (Out-Degree: 3):` Imaging.h, math.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/PIL/PngImagePlugin.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.494)
- **Top Global Matches:** file_cluster_4: 7.494, file_cluster_12: 9.431, file_cluster_5: 10.507
- **Magnitude:** 1689.54 | **LOC:** 1564 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **21**; blast radius 5.74; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 79.4643% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_save` **(Many-Argument Workhorses)** (Impact: 154.6)
  * `_write_multiple_frames` **(Many-Argument Workhorses)** (Impact: 109.1)
  * `_seek` **(Stateful Encapsulated Methods)** (Impact: 47.0)
  * `load_end` **(Defensive Guards)** (Impact: 32.8)
    * *Intent:* """internal: finished reading image data"""
  * `chunk_fcTL` **(Stateful Encapsulated Methods)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 921
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 363`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 55`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.74
  * `Betweenness (structural):` 0.001394 | `Closeness (structural):` 0.287913
  * `Imports (Out-Degree: 9):` .Image, .ImageChops, .ImageFile, .ImagePalette, .ImageSequence, ._binary, ._deprecate, ._imaging...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/_imagingft.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.64)
- **Top Global Matches:** file_cluster_6: 5.64, file_cluster_4: 8.163, file_cluster_16: 15.519
- **Magnitude:** 1482.54 | **LOC:** 1730 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.783; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bounding_box_and_anchors` **(Many-Argument Workhorses)** (Impact: 161.4)
  * `font_render_impl` **(Many-Argument Workhorses)** (Impact: 152.8)
  * `text_layout_raqm` **(Many-Argument Workhorses)** (Impact: 92.2)
  * `text_layout_fallback` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `getfont` **(Many-Argument Workhorses)** (Impact: 42.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 239 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 267`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Python.h, fribidi.h, ft2build.h, hb.h, Imaging.h, raqm.h, fribidi.h, pythoncapi_compat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/src/PIL/GifImagePlugin.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.773)
- **Top Global Matches:** file_cluster_4: 8.773, file_cluster_6: 8.97, file_cluster_12: 14.431
- **Magnitude:** 1341.2 | **LOC:** 1224 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **21**; blast radius 5.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.3%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_seek` **(Stateful Encapsulated Methods)** (Impact: 177.0)
  * `_write_multiple_frames` **(Many-Argument Workhorses)** (Impact: 80.4)
  * `_normalize_palette` **(Many-Argument Workhorses)** (Impact: 43.5)
  * `_write_local_header` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `_get_optimize` **(Stateful Encapsulated Methods)** (Impact: 28.6)
    * *Intent:* """ Palette optimization is a potentially expensive operation. This function determines if the palet...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 233 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 734
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 268`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 16`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.168
  * `Betweenness (structural):` 0.002467 | `Closeness (structural):` 0.286833
  * `Imports (Out-Degree: 11):` .Image, .ImageChops, .ImageFile, .ImageMath, .ImageOps, .ImagePalette, .ImageSequence, ._binary...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Jpeg2KDecode.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.941)
- **Top Global Matches:** file_cluster_6: 8.941, file_cluster_4: 9.383, file_cluster_12: 15.387
- **Magnitude:** 1201.82 | **LOC:** 983 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.783; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `j2k_decode_entry` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `j2ku_graya_la` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `j2ku_gray_rgb` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `j2ku_gray_i` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `j2ku_gray_l` **(Many-Argument Workhorses)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 244 instances
* *State Mutation (weighted view):* 755
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 267`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 62`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Imaging.h, Jpeg2K.h, stdlib.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/src/encode.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.877)
- **Top Global Matches:** file_cluster_6: 5.877, file_cluster_4: 11.182, file_cluster_8: 14.532
- **Magnitude:** 1178.74 | **LOC:** 1494 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.783; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyImaging_LibTiffEncoderNew` **(Many-Argument Workhorses)** (Impact: 195.7)
  * `PyImaging_Jpeg2KEncoderNew` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `_setimage` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `PyImaging_JpegEncoderNew` **(Many-Argument Workhorses)** (Impact: 43.7)
  * `get_qtables_arrays` **(Many-Argument Workhorses)** (Impact: 23.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 14 instances
* *Amplified Cascading Flux:* 191 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 233`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` Python.h, Bcn.h, Gif.h, Imaging.h, Jpeg.h, Jpeg2K.h, TiffDecode.h, ZipCodecs.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/src/PIL/PdfParser.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.057)
- **Top Global Matches:** file_cluster_12: 7.057, file_cluster_5: 8.577, file_cluster_7: 9.751
- **Magnitude:** 1162.74 | **LOC:** 1082 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 1.748; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Connectivity (formerly Api Exposure) (70.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_value` **(Many-Argument Workhorses)** (Impact: 75.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `get_literal_string` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `write` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `pdf_repr` **(Defensive Guards)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 652
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 266`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 55`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006682
  * `Imports (Out-Degree: 0):` __future__, calendar, codecs, collections, mmap, os, re, time...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Resample.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.287)
- **Top Global Matches:** file_cluster_6: 8.287, file_cluster_8: 8.711, file_cluster_4: 16.532
- **Magnitude:** 1156.0 | **LOC:** 805 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ImagingResampleHorizontal_8bpc` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `ImagingResampleVertical_8bpc` **(Many-Argument Workhorses)** (Impact: 57.1)
  * `ImagingResample` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `ImagingResampleInner` **(Many-Argument Workhorses)** (Impact: 53.0)
  * `precompute_coeffs` **(Many-Argument Workhorses)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 232 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 714
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 250`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.041231
  * `Imports (Out-Degree: 5):` Imaging.h, math.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/PIL/ImageDraw.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.044)
- **Top Global Matches:** file_cluster_4: 8.044, file_cluster_6: 8.972, file_cluster_12: 13.785
- **Magnitude:** 1089.38 | **LOC:** 1036 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **12**; blast radius 3.593; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 85.4839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rounded_rectangle` **(Many-Argument Workhorses)** (Impact: 128.6)
  * `text` **(Many-Argument Workhorses)** (Impact: 84.5)
  * `line` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `_compute_regular_polygon_vertices` **(Stateful Encapsulated Methods)** (Impact: 44.4)
  * `floodfill` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 140 instances
* *State Mutation (weighted view):* 433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 153`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.593
  * `Betweenness (structural):` 0.000317 | `Closeness (structural):` 0.045816
  * `Imports (Out-Degree: 7):` .Image, .ImageColor, .ImageDraw2, .ImageFont, .ImageText, ._typing, __future__, collections.abc...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Paste.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.062)
- **Top Global Matches:** file_cluster_8: 9.062, file_cluster_6: 11.273, file_cluster_4: 19.375
- **Magnitude:** 1000.86 | **LOC:** 666 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 1.563; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ImagingPaste` **(Many-Argument Workhorses)** (Impact: 77.5)
  * `ImagingFill2` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `fill_mask_L` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `paste_mask_1` **(Many-Argument Workhorses)** (Impact: 49.5)
  * `fill_mask_1` **(Many-Argument Workhorses)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 531
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 193`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.563
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.04288
  * `Imports (Out-Degree: 3):` Imaging.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/BcnDecode.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.537)
- **Top Global Matches:** file_cluster_4: 5.537, file_cluster_16: 9.178, file_cluster_6: 11.17
- **Magnitude:** 991.24 | **LOC:** 907 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.783; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_bc7_block` **(Many-Argument Workhorses)** (Impact: 86.1)
  * `decode_bc6_block` **(Many-Argument Workhorses)** (Impact: 48.1)
  * `decode_bcn` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `put_block` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `bc6_unquantize` **(Stateful Encapsulated Methods)** (Impact: 26.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 203 instances
* *State Mutation (weighted view):* 637
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 231`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Bcn.h, Imaging.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.81)
- **Top Global Matches:** file_cluster_4: 6.81, file_cluster_12: 10.408, file_cluster_5: 11.776
- **Magnitude:** 958.66 | **LOC:** 1129 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.783; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Complexity Load (formerly Cognitive Load) (67.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_extensions` **(Many-Argument Workhorses)** (Impact: 253.3)
  * `finalize_options` **(Compute Cores)** (Impact: 25.2)
  * `summary_report` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `_add_directory` **(Stateful Encapsulated Methods)** (Impact: 16.8)
  * `_update_extension` **(Stateful Encapsulated Methods)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 158 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 18`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, atexit, collections.abc, os, pybind11.setup_helpers, re, setuptools, setuptools.command.build_ext...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/src/PIL/JpegImagePlugin.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.657)
- **Top Global Matches:** file_cluster_4: 9.657, file_cluster_6: 12.053, file_cluster_5: 12.302
- **Magnitude:** 922.9 | **LOC:** 890 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **17**; blast radius 5.752; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.2%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_save` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `APP` **(Many-Argument Workhorses)** (Impact: 52.0)
    * *Intent:* # # Application marker. Store these in the APP dictionary. # Also look for well-known application ma...
  * `SOF` **(Stateful Encapsulated Methods)** (Impact: 26.7)
    * *Intent:* # # Start of frame marker. Defines the size and mode of the # image. JPEG is colour blind, so we use...
  * `validate_qtables` **(Defensive Guards)** (Impact: 23.2)
  * `_open` **(Stateful Encapsulated Methods)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 175 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 221`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 15`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.752
  * `Betweenness (structural):` 0.002615 | `Closeness (structural):` 0.288457
  * `Imports (Out-Degree: 6):` .Image, .ImageFile, .JpegPresets, .MpoImagePlugin, .TiffImagePlugin, ._binary, __future__, array...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Jpeg2KEncode.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.347)
- **Top Global Matches:** file_cluster_4: 6.347, file_cluster_16: 9.487, file_cluster_12: 10.264
- **Magnitude:** 858.24 | **LOC:** 664 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.783; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.9%), Guard Balance (formerly Safety Score) (90.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `j2k_encode_entry` **(Many-Argument Workhorses)** (Impact: 149.3)
  * `j2k_set_cinema_params` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `j2k_pack_i16` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `j2k_pack_rgba` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `j2k_pack_rgb` **(Stateful Encapsulated Methods)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 187 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 595
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 221`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Imaging.h, Jpeg2K.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pillow-12.2.0/src/libImaging/Pack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.388)
- **Top Global Matches:** file_cluster_16: 5.388, file_cluster_15: 7.368, file_cluster_17: 7.971
- **Magnitude:** 857.54 | **LOC:** 683 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 1.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `packI16B` **(Stateful Encapsulated Methods)** (Impact: 13.0)
  * `packP2` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `pack1` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `pack1I` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `pack1R` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 624
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 232`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04288
  * `Imports (Out-Degree: 1):` Imaging.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/libImaging/Geometry.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.928)
- **Top Global Matches:** file_cluster_4: 8.928, file_cluster_12: 10.694, file_cluster_7: 11.914
- **Magnitude:** 842.46 | **LOC:** 1153 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 1.318; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ImagingTransformAffine` **(Many-Argument Workhorses)** (Impact: 62.3)
  * `getfilter` **(Compute Cores)** (Impact: 51.2)
  * `ImagingGenericTransform` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* /* transformation engines */
  * `ImagingScaleAffine` **(Many-Argument Workhorses)** (Impact: 49.5)
  * `ImagingTransform` **(Many-Argument Workhorses)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 224`, FIXME / HACK Markers `fragile_debt: 23`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.318
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.042316
  * `Imports (Out-Degree: 4):` Imaging.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/PIL/DdsImagePlugin.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.152)
- **Top Global Matches:** file_cluster_8: 11.152, file_cluster_3: 13.699, file_cluster_6: 23.479
- **Magnitude:** 818.08 | **LOC:** 626 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.95; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_open` **(Stateful Encapsulated Methods)** (Impact: 62.6)
  * `_save` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `decode` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `load_seek` **(Parameter Forwarders)** (Impact: 1.8)
  * `_accept` **(Encapsulated Accessors)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 671
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 393`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 10`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.95
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.002227
  * `Imports (Out-Degree: 4):` .Image, .ImageFile, .ImagePalette, ._binary, __future__, enum, struct, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pillow-12.2.0/src/PIL/ImageFile.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.409)
- **Top Global Matches:** file_cluster_5: 8.409, file_cluster_12: 8.703, file_cluster_4: 10.121
- **Magnitude:** 806.38 | **LOC:** 936 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **121** in-repo importer(s); it depends on **14**; blast radius 43.775; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Connectivity (formerly Api Exposure) (68.6%), Debt Markers (formerly Tech Debt) (62.4%)
- **Documentation Coverage:** 60.4938% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Defensive Guards)** (Impact: 60.9)
    * *Intent:* """Load image data based on tile list"""
  * `feed` **(Many-Argument Workhorses)** (Impact: 34.8)
    * *Intent:* """ (Consumer) Feed data to the parser. :param data: A string buffer. :exception OSError: If the par...
  * `_encode_tile` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.8)
  * `get_child_images` **(Defensive Guards)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 132 instances
* *State Mutation (weighted view):* 425
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 161`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 38`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 43.775
  * `Betweenness (structural):` 0.001299 | `Closeness (structural):` 0.373795
  * `Imports (Out-Degree: 5):` .ExifTags, .Image, .TiffImagePlugin, ._typing, ._util, __future__, abc, io...
  * `Imported By (In-Degree: 121):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pillow-12.2.0/Tests/test_format_hsv.py` (PYTHON) | Magnitude: 67.46 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pillow-12.2.0/Tests/test_imagemorph.py` (PYTHON) | Magnitude: 149.52 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 55), State Mutation (state_mutation: 49)
- `pillow-12.2.0/Tests/test_mode_i16.py` (PYTHON) | Magnitude: 65.36 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pillow-12.2.0/Tests/test_image_putdata.py` (PYTHON) | Magnitude: 68.0 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 21)
- `pillow-12.2.0/src/PIL/PcfFontFile.py` (PYTHON) | Magnitude: 242.74 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), State Mutation (state_mutation: 77), Variable Declarations (core_var_decl: 69), snake_case Names (design_snake_case: 58)
- `pillow-12.2.0/src/PIL/TiffTags.py` (PYTHON) | Magnitude: 87.14 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `pillow-12.2.0/Tests/test_qt_image_qapplication.py` (PYTHON) | Magnitude: 52.14 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 20), State Mutation (state_mutation: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pillow-12.2.0/Tests/test_tiff_ifdrational.py` (PYTHON) | Magnitude: 22.64 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Defensive Checks (assert/try/guards) (safety: 12), Test Assertions (test: 8)
- `pillow-12.2.0/Tests/test_pdfparser.py` (PYTHON) | Magnitude: 27.24 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Defensive Checks (assert/try/guards) (safety: 72), Test Assertions (test: 9)
- `pillow-12.2.0/Tests/test_file_icns.py` (PYTHON) | Magnitude: 64.38 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 89), Space Indentation (indent_spaces: 87), Defensive Checks (assert/try/guards) (safety: 32), Resource Cleanup (close/free/dispose) (cleanup: 21)
- `pillow-12.2.0/Tests/test_deprecate.py` (PYTHON) | Magnitude: 24.52 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 18), Variable Declarations (core_var_decl: 16)
- `pillow-12.2.0/Tests/test_features.py` (PYTHON) | Magnitude: 105.64 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Defensive Checks (assert/try/guards) (safety: 34), Test Assertions (test: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pillow-12.2.0/Tests/test_image_mode.py` (PYTHON) | Magnitude: 13.58 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Defensive Checks (assert/try/guards) (safety: 21), Test Assertions (test: 4)
- `pillow-12.2.0/Tests/test_psdraw.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 7), Imports & Includes (import: 7)
- `pillow-12.2.0/Tests/test_binary.py` (PYTHON) | Magnitude: 7.0 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 10), Space Indentation (indent_spaces: 10), Security: Obfuscated / Dynamic Code (sec_reflection_metaprogramming: 6)
- `pillow-12.2.0/Tests/test_file_ppm.py` (PYTHON) | Magnitude: 125.82 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 164), File & Network I/O (io: 60), Resource Cleanup (close/free/dispose) (cleanup: 58)
- `pillow-12.2.0/Tests/test_image_tobytes.py` (PYTHON) | Magnitude: 3.2 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pillow-12.2.0/Tests/test_image_putalpha.py` (PYTHON) | Magnitude: 15.68 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Defensive Checks (assert/try/guards) (safety: 16), State Mutation (state_mutation: 7)
- `pillow-12.2.0/Tests/test_image_getprojection.py` (PYTHON) | Magnitude: 7.62 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 17), Defensive Checks (assert/try/guards) (safety: 11), State Mutation (state_mutation: 4)
- `pillow-12.2.0/Tests/test_image_getbands.py` (PYTHON) | Magnitude: 2.74 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Defensive Checks (assert/try/guards) (safety: 9), Space Indentation (indent_spaces: 9), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pillow-12.2.0/checks/check_imaging_leaks.py` (PYTHON) | Magnitude: 32.02 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `pillow-12.2.0/src/PIL/ImagePalette.py` (PYTHON) | Magnitude: 271.78 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 50), Branches & Conditionals (branch: 43)
- `pillow-12.2.0/src/PIL/_util.py` (PYTHON) | Magnitude: 16.12 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 10), Public / Exported Surface (api: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pillow-12.2.0/Tests/test_bmp_reference.py` (PYTHON) | Magnitude: 48.92 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `pillow-12.2.0/selftest.py` (PYTHON) | Magnitude: 11.58 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 4), Print / Console Output (debug_prints: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pillow-12.2.0/src/PIL/SgiImagePlugin.py` (PYTHON) | Magnitude: 175.16 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), State Mutation (state_mutation: 48), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 39)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pillow-12.2.0/src/PIL/Image.py` -> **Severity: 3.936** (Bridge: 0.0394 * Flux: 100.0%)
- `pillow-12.2.0/src/_imaging.c` -> **Severity: 0.845** (Bridge: 0.0085 * Flux: 99.994%)
- `pillow-12.2.0/src/PIL/ImagePalette.py` -> **Severity: 0.41** (Bridge: 0.0041 * Flux: 100.0%)
- `pillow-12.2.0/src/PIL/JpegImagePlugin.py` -> **Severity: 0.262** (Bridge: 0.0026 * Flux: 100.0%)
- `pillow-12.2.0/src/PIL/GifImagePlugin.py` -> **Severity: 0.247** (Bridge: 0.0025 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pillow-12.2.0/src/PIL/Image.py` -> **Severity: 43.348** (Embedded: 0.5539 * Error Risk: 78.2559%)
- `pillow-12.2.0/src/PIL/ImageFile.py` -> **Severity: 30.218** (Embedded: 0.3738 * Error Risk: 80.8411%)
- `pillow-12.2.0/src/PIL/ExifTags.py` -> **Severity: 25.331** (Embedded: 0.289 * Error Risk: 87.6416%)
- `pillow-12.2.0/src/PIL/ImageShow.py` -> **Severity: 25.28** (Embedded: 0.2858 * Error Risk: 88.4649%)
- `pillow-12.2.0/src/PIL/PpmImagePlugin.py` -> **Severity: 25.055** (Embedded: 0.2852 * Error Risk: 87.8419%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pillow-12.2.0/src/PIL/Image.py` -> **Severity: 7392.19** (Blast Radius: 121.037 * Doc Risk: 61.0738%)
- `pillow-12.2.0/src/PIL/_typing.py` -> **Severity: 3740.0** (Blast Radius: 37.4 * Doc Risk: 100.0%)
- `pillow-12.2.0/Tests/helper.py` -> **Severity: 2673.93** (Blast Radius: 29.89 * Doc Risk: 89.459%)
- `pillow-12.2.0/src/PIL/ImageFile.py` -> **Severity: 2648.116** (Blast Radius: 43.775 * Doc Risk: 60.4938%)
- `pillow-12.2.0/src/PIL/_util.py` -> **Severity: 1528.334** (Blast Radius: 19.65 * Doc Risk: 77.7778%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 141 literal sites + 3 sites through wrappers = 144

- `RANK_BODY` (macro, memory_alloc, primitive): 3 call sites in 1 files -- `pillow-12.2.0/src/libImaging/RankFilter.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 18074 call pairs -- scoped 51.0%, unique 2.1%, ambiguous 7.7%, external 39.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 14593 | 58.3% | 0.0% | 8.9% | 32.8% |
| c | 3435 | 20.7% | 11.2% | 2.5% | 65.6% |
| shell | 39 | 0.0% | 0.0% | 0.0% | 100.0% |
| javascript | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| embedded_python | 1 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 374 source files by call graph, 22 headers by include count, 54 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pillow-12.2.0/src/PIL/Image.py` | 147 (+108 possible) | 479 | 607 |
| `pillow-12.2.0/Tests/helper.py` | 134 | 770 | 779 |
| `pillow-12.2.0/src/PIL/_binary.py` | 48 | 112 | 98 |
| `pillow-12.2.0/setup.py` | 46 | 109 | 219 |
| `pillow-12.2.0/src/PIL/ImageFile.py` | 36 (+68 possible) | 61 | 26 |

| Header | Files that include it |
|---|---|
| `pillow-12.2.0/src/libImaging/Imaging.h` | 79 |
| `pillow-12.2.0/src/libImaging/QuantTypes.h` | 5 |
| `pillow-12.2.0/src/libImaging/Gif.h` | 4 |
| `pillow-12.2.0/src/libImaging/Jpeg.h` | 4 |
| `pillow-12.2.0/src/libImaging/Jpeg2K.h` | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 152 | 152 | 0 |
| numpy | 7 | 8 | 0 |
| defusedxml | 6 | 6 | 0 |
| zlib | 4 | 10 | 7 |
| IPython | 3 | 3 | 0 |
| PyQt6 | 3 | 6 | 0 |
| PySide6 | 3 | 6 | 0 |
| packaging | 3 | 3 | 0 |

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
