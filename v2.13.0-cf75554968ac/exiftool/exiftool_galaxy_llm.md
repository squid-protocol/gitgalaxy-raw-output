# ARCHITECTURAL_BRIEF: exiftool
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/exiftool/exiftool` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1050 analyzed artifact(s), 521505 LOC.
- **Load-bearing artifact:** `lib/Image/ExifTool.pm` -- 269 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Image/ExifTool.pm` -- pulls in 49 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Image/ExifTool.pod` at magnitude 11704.48 (structural weight, not risk).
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
| Total Artifacts | 1252 |
| Analyzed Artifacts (Scanned) | 1050 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 202 |
| Total LOC | 521505 |
| Volatility Index | 0.015 |
| % Scanned of codebase = | 83.9% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5055 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3414 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5837 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PLAINTEXT | 481 | 0 | 45.8% |
| PERL | 356 | 347954 | 33.9% |
| HTML | 174 | 173287 | 16.6% |
| XML | 30 | 0 | 2.9% |
| JSON | 2 | 74 | 0.2% |
| MARKDOWN | 2 | 0 | 0.2% |
| CSS | 2 | 59 | 0.2% |
| CSV | 2 | 96 | 0.2% |
| YAML | 1 | 35 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 16 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1032 |
| cp1252 | cp1252-fallback | 9 |
| latin-1 | latin-1-fallback | 7 |
| utf-16-be | bom | 1 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 66%, Declarative / Non-Code 17%, Compute Cores Files 6%, Many-Argument Workhorses Files 5%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 567 | 54.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 483 | 46.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 202*

**Composition by Extension & Reason:**
- `.jpg`: 41x Excluded (Explicitly Denied Extension: '.jpg')
- `.html`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2086 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 15764 LOC), 1x Excluded (Machine-Generated Source Code Signature: 692 LOC)
- `.pdf`: 7x Excluded (Explicitly Denied Extension: '.pdf')
- `.pm`: 1x Excluded (Embedded Hex Payload: 13758 hex tokens in 1736 LOC), 1x Excluded (Embedded Hex Payload: 15064 hex tokens in 2089 LOC), 1x Excluded (Embedded Hex Payload: 27045 hex tokens in 3624 LOC)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.log`: 3x Excluded (Unsupported Extension: '.log')
- `no_extension`: 1x Excluded (Machine-Generated Source Code Signature: 11924 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tif`: 2x Excluded (Unsupported Extension: '.tif')
- `.ogg`: 2x Excluded (Explicitly Denied Extension: '.ogg')
- `.pfm`: 2x Excluded (Unsupported Extension: '.pfm')
- `.jxl`: 2x Excluded (Unsupported Extension: '.jxl')
- `.avi`: 2x Excluded (Explicitly Denied Extension: '.avi')
- `.x3f`: 2x Excluded (Unsupported Extension: '.x3f')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dat`: 1x Excluded (Unsupported Extension: '.dat')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.7 | 19.9 | 5.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.6 | 34.0 | 50.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.8 | 3.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 51.2 | 3.4 | 2.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 12.2 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.9 | 15.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.3 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 10.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 32.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2810 | 168 | 3 | `lib/Image/ExifTool.pm` |
| cleanup | 1036 | 198 | 1 | `exiftool` |
| guards | 673 | 278 | 1 | `lib/Image/ExifTool.pm` |
| danger | 219 | 47 | 0 | `build_geolocation` |
| concurrency | 2 | 1 | 0 | `exiftool` |
| connectivity | 4598 | 304 | 9 | `html/ancient_history.html` |
| io | 20762 | 192 | 11 | `html/makernote_types.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 39 | 12 | 0 | `validate` |
| time | 123 | 15 | 0 | `exiftool` |
| serialization | 0 | 0 | 0 | - |
| regex | 7872 | 193 | 11 | `lib/Image/ExifTool/Sony.pm` |
| events | 1359 | 136 | 2 | `lib/Image/ExifTool/Writer.pl` |
| tests | 1 | 1 | 0 | `lib/Image/ExifTool.pm` |
| docs | 386 | 384 | 1 | `html/index.html` |
| debt | 2300 | 214 | 4 | `html/ancient_history.html` |
| mutation | 155858 | 502 | 348 | `html/makernote_types.html` |
| dead_code | 310 | 122 | 1 | `lib/Image/ExifTool.pm` |
| credential | 63 | 14 | 0 | `lib/Image/ExifTool/Sony.pm` |
| threat | 226 | 46 | 0 | `lib/Image/ExifTool/Sony.pm` |
| ml_ai | 427 | 62 | 0 | `lib/Image/ExifTool/Plot.pm` |
| ui | 2751 | 174 | 1 | `html/ancient_history.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `html/makernote_types.html` (Hits: 8241)
- `html/index.html` (Hits: 1926)
- `html/ancient_history.html` (Hits: 1561)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ExifTool.pm** (`lib/Image/ExifTool.pm`) — 269 inbound connections
2. **style.css** (`html/TagNames/style.css`) — 144 inbound connections
3. **Exif.pm** (`lib/Image/ExifTool/Exif.pm`) — 46 inbound connections
4. **XMP.pm** (`lib/Image/ExifTool/XMP.pm`) — 44 inbound connections
5. **Writer.pl** (`lib/Image/ExifTool/Writer.pl`) — 36 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ExifTool.pm** (`lib/Image/ExifTool.pm`) — 49 outbound dependencies
2. **BuildTagLookup.pm** (`lib/Image/ExifTool/BuildTagLookup.pm`) — 27 outbound dependencies
3. **exiftool** (`exiftool`) — 25 outbound dependencies
4. **windows_exiftool** (`windows_exiftool`) — 25 outbound dependencies
5. **Writer.pl** (`lib/Image/ExifTool/Writer.pl`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `WriteExif` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/WriteExif.pl`) -> Impact: **1248.4** | LOC: 2168
  * *Intent:* #------------------------------------------------------------------------------ # Write EXIF directory # Inputs: 0) ExifTool object ref, 1) source dir...
- `WriteQuickTime` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/WriteQuickTime.pl`) -> Impact: **1032.8** | LOC: 1296
  * *Intent:* #------------------------------------------------------------------------------ # Write a series of QuickTime atoms from file or in memory # Inputs: 0...
- `SetNewValue` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/Writer.pl`) -> Impact: **878.1** | LOC: 926
  * *Intent:* # EditOnly - flag set if tag should never be created (regardless of file type). # If this is set, then IsCreating must be false # CreateOnly - flag se...
- `GetImageInfo` **(Many-Argument Workhorses)** (@ `exiftool`) -> Impact: **752.2** | LOC: 1015
  * *Intent:* #------------------------------------------------------------------------------ # Get image information from EXIF data in file (or write file if writi...
- `GetImageInfo` **(Many-Argument Workhorses)** (@ `windows_exiftool`) -> Impact: **752.2** | LOC: 1015
  * *Intent:* #------------------------------------------------------------------------------ # Get image information from EXIF data in file (or write file if writi...
- `ProcessJPEG` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool.pm`) -> Impact: **742.8** | LOC: 1216
  * *Intent:* #------------------------------------------------------------------------------ # Extract metadata from a jpg image # Inputs: 0) ExifTool object refer...
- `WriteJPEG` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/Writer.pl`) -> Impact: **676.8** | LOC: 1170
  * *Intent:* #------------------------------------------------------------------------------ # Inputs: 0) ExifTool object reference, 1) dirInfo reference # Returns...
- `WriteXMP` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/WriteXMP.pl`) -> Impact: **649.2** | LOC: 864
  * *Intent:* #------------------------------------------------------------------------------ # Write XMP information # Inputs: 0) ExifTool ref, 1) source dirInfo r...
- `LoadTrackLog` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/Geotag.pm`) -> Impact: **576.0** | LOC: 746
  * *Intent:* # fixtype- type of fix ('none'|'2d'|'3d'|'dgps'|'pps') # pdop - dilution of precision # hdop - horizontal DOP # vdop - vertical DOP # sats - comma-sep...
- `ProcessMOV` **(Many-Argument Workhorses)** (@ `lib/Image/ExifTool/QuickTime.pm`) -> Impact: **553.7** | LOC: 754
  * *Intent:* #------------------------------------------------------------------------------ # Process a QuickTime atom # Inputs: 0) ExifTool object ref, 1) dirInf...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Image/ExifTool` | 189 | 85495.04 | 33.65% | 8.81% |
| `lib/Image` | 2 | 21180.36 | 50.95% | 7.7% |
| `__monolith__` | 12 | 10526.18 | 36.62% | 1.64% |
| `t` | 561 | 4851.5 | 7.33% | 0.02% |
| `lib/Image/ExifTool/Lang` | 18 | 1519.34 | 4.22% | 0.0% |
| `lib/File` | 2 | 424.3 | 42.33% | 46.72% |
| `lib/Image/ExifTool/Charset` | 26 | 404.42 | 0.0% | 0.0% |
| `config_files` | 20 | 210.4 | 0.0% | 0.0% |
| `t/images` | 23 | 154.6 | 0.0% | 0.0% |
| `html` | 37 | 76.98 | 3.05% | 9.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/Image/ExifTool/Other.pm` -> **98.8393%** Exposure
- `lib/File/RandomAccess.pm` -> **93.4395%** Exposure
- `html/config.html` -> **80.7991%** Exposure
- `html/ancient_history.html` -> **66.479%** Exposure
- `lib/Image/ExifTool/JSON.pm` -> **41.1651%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `build_geolocation` -> **100.0%** Exposure
- `lib/File/RandomAccess.pm` -> **100.0%** Exposure
- `lib/Image/ExifTool.pm` -> **100.0%** Exposure
- `lib/Image/ExifTool/7Z.pm` -> **100.0%** Exposure
- `lib/Image/ExifTool/AES.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/Image/ExifTool.pm` -> **32** Orphaned Functions | **0** Duplicates
- `lib/Image/ExifTool/Writer.pl` -> **32** Orphaned Functions | **0** Duplicates
- `lib/Image/ExifTool/QuickTimeStream.pl` -> **15** Orphaned Functions | **0** Duplicates
- `lib/Image/ExifTool/WriteExif.pl` -> **8** Orphaned Functions | **0** Duplicates
- `lib/Image/ExifTool/WriteIPTC.pl` -> **7** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1501` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Image/ExifTool.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.483)
- **Top Global Matches:** file_cluster_2: 3.483, file_cluster_17: 5.62, file_cluster_13: 5.728
- **Magnitude:** 11704.48 | **LOC:** 3093 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.1%), Complexity Load (formerly Cognitive Load) (7.5%), Test Surface (formerly Verification) (2.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 264`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.161)
- **Top Global Matches:** file_cluster_6: 7.161, file_cluster_4: 10.503, file_cluster_8: 16.146
- **Magnitude:** 9475.88 | **LOC:** 10226 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **269** in-repo importer(s); it depends on **49**; blast radius 132.863; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessJPEG` **(Many-Argument Workhorses)** (Impact: 742.8)
    * *Intent:* #------------------------------------------------------------------------------ # Extract metadata f...
  * `ExtractInfo` **(Compute Cores)** (Impact: 281.0)
    * *Intent:* #------------------------------------------------------------------------------ # Extract meta infor...
  * `ProcessBinaryData` **(Many-Argument Workhorses)** (Impact: 262.9)
    * *Intent:* #------------------------------------------------------------------------------ # Process binary dat...
  * `DoProcessTIFF` **(Many-Argument Workhorses)** (Impact: 255.0)
    * *Intent:* #------------------------------------------------------------------------------ # Process TIFF data ...
  * `GetValue` **(Many-Argument Workhorses)** (Impact: 242.6)
    * *Intent:* #------------------------------------------------------------------------------ # Get tag value # In...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 76 instances
* *Amplified Cascading Flux:* 1438 instances
* *Manual Memory Allocation (weighted view):* 127
* *State Mutation (weighted view):* 4468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2231`, Structural Keywords (return/def/void/export) `structural_boundaries: 1764`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 237`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 1592`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 238`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 132.863
  * `Betweenness (structural):` 0.008285 | `Closeness (structural):` 0.256719
  * `Imports (Out-Degree: 20):` CodedCharacterSet, Compact, Cwd, Digest::MD5, Digest::SHA, Encode, Exporter, File::Basename...
  * `Imported By (In-Degree: 269):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Writer.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.329)
- **Top Global Matches:** file_cluster_8: 8.329, file_cluster_6: 10.242, file_cluster_4: 18.335
- **Magnitude:** 8987.9 | **LOC:** 7415 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **24**; blast radius 27.799; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SetNewValue` **(Many-Argument Workhorses)** (Impact: 878.1)
    * *Intent:* # EditOnly - flag set if tag should never be created (regardless of file type). # If this is set, th...
  * `WriteJPEG` **(Many-Argument Workhorses)** (Impact: 676.8)
    * *Intent:* #------------------------------------------------------------------------------ # Inputs: 0) ExifToo...
  * `WriteInfo` **(Many-Argument Workhorses)** (Impact: 385.2)
    * *Intent:* #------------------------------------------------------------------------------ # Write information ...
  * `SetNewValuesFromFile` **(Many-Argument Workhorses)** (Impact: 315.1)
    * *Intent:* # set new values from information in specified file # Inputs: 0) ExifTool object reference, 1) sourc...
  * `InsertTagValues` **(Many-Argument Workhorses)** (Impact: 258.2)
    * *Intent:* # 'Warn' - issue minor warning on missing tag (and return undef if warning sent) # 'Silent' - just r...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 77 instances
* *Amplified Cascading Flux:* 1290 instances
* *Manual Memory Allocation (weighted view):* 49
* *State Mutation (weighted view):* 3947
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2029`, Structural Keywords (return/def/void/export) `structural_boundaries: 1444`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 1367`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 108`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 76`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.799
  * `Betweenness (structural):` 0.001251 | `Closeness (structural):` 0.112795
  * `Imports (Out-Degree: 14):` Cwd, Encode, Image::ExifTool::Canon, Image::ExifTool::CanonRaw, Image::ExifTool::CanonVRD, Image::ExifTool::Fixup, Image::ExifTool::MacOS, Image::ExifTool::Panasonic...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `exiftool` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.265)
- **Top Global Matches:** file_cluster_6: 7.265, file_cluster_4: 11.023, file_cluster_8: 15.847
- **Magnitude:** 4996.2 | **LOC:** 8139 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetImageInfo` **(Many-Argument Workhorses)** (Impact: 752.2)
    * *Intent:* #------------------------------------------------------------------------------ # Get image informat...
  * `SetImageInfo` **(Many-Argument Workhorses)** (Impact: 371.3)
    * *Intent:* #------------------------------------------------------------------------------ # Set information in...
  * `ScanDir` **(Many-Argument Workhorses)** (Impact: 126.5)
    * *Intent:* #------------------------------------------------------------------------------ # Scan directory for...
  * `SuggestedExtension` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* #------------------------------------------------------------------------------ # Get suggested file...
  * `NextUnusedFilename` **(Compute Cores)** (Impact: 51.0)
    * *Intent:* #------------------------------------------------------------------------------ # Expand '%c' and '%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 184 instances
* *Amplified Cascading Flux:* 909 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 21
* *State Mutation (weighted view):* 2791
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2172`, Structural Keywords (return/def/void/export) `structural_boundaries: 1081`, Calls & Signatures With Arguments `args: 195`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 973`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 308`, Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 103`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 202`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` Cwd, Encode, File::Glob, FileHandle, IO::Handle, Image::ExifTool, Image::ExifTool::Geolocation, Image::ExifTool::HTML...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `windows_exiftool` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.128)
- **Top Global Matches:** file_cluster_6: 7.128, file_cluster_4: 10.673, file_cluster_8: 16.042
- **Magnitude:** 4905.02 | **LOC:** 5069 | **CtrlFlow:** 39.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetImageInfo` **(Many-Argument Workhorses)** (Impact: 752.2)
    * *Intent:* #------------------------------------------------------------------------------ # Get image informat...
  * `SetImageInfo` **(Many-Argument Workhorses)** (Impact: 371.3)
    * *Intent:* #------------------------------------------------------------------------------ # Set information in...
  * `ScanDir` **(Many-Argument Workhorses)** (Impact: 126.5)
    * *Intent:* #------------------------------------------------------------------------------ # Scan directory for...
  * `SuggestedExtension` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* #------------------------------------------------------------------------------ # Get suggested file...
  * `NextUnusedFilename` **(Compute Cores)** (Impact: 51.0)
    * *Intent:* #------------------------------------------------------------------------------ # Expand '%c' and '%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 185 instances
* *Amplified Cascading Flux:* 897 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 2745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1630`, Structural Keywords (return/def/void/export) `structural_boundaries: 1021`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 951`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 101`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Resource Cleanup (close/free/dispose) `cleanup: 201`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` Cwd, Encode, File::Glob, FileHandle, IO::Handle, Image::ExifTool, Image::ExifTool::Geolocation, Image::ExifTool::HTML...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool/QuickTimeStream.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.002)
- **Top Global Matches:** file_cluster_8: 9.002, file_cluster_3: 15.807, file_cluster_6: 21.106
- **Magnitude:** 3111.68 | **LOC:** 3806 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessFreeGPS` **(Many-Argument Workhorses)** (Impact: 298.4)
    * *Intent:* #------------------------------------------------------------------------------ # Process "freeGPS "...
  * `Process_text` **(Many-Argument Workhorses)** (Impact: 213.4)
    * *Intent:* #------------------------------------------------------------------------------ # Process subtitle '...
  * `ProcessSamples` **(Compute Cores)** (Impact: 150.2)
    * *Intent:* #------------------------------------------------------------------------------ # Extract embedded m...
  * `ProcessInsta360` **(Many-Argument Workhorses)** (Impact: 142.7)
    * *Intent:* #------------------------------------------------------------------------------ # Extract informatio...
  * `ParseTag` **(Many-Argument Workhorses)** (Impact: 62.6)
    * *Intent:* #------------------------------------------------------------------------------ # Extract embedded i...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 499 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 1560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 646`, Structural Keywords (return/def/void/export) `structural_boundaries: 474`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 562`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Image::ExifTool, Image::ExifTool::GoPro, Image::ExifTool::H264, Image::ExifTool::Import, Image::ExifTool::QuickTime, Image::ExifTool::XMP, Time::Local, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool/WriteExif.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.341)
- **Top Global Matches:** file_cluster_6: 6.341, file_cluster_8: 11.756, file_cluster_4: 13.478
- **Magnitude:** 3008.2 | **LOC:** 2748 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteExif` **(Many-Argument Workhorses)** (Impact: 1248.4)
    * *Intent:* #------------------------------------------------------------------------------ # Write EXIF directo...
  * `ValidateImageData` **(Many-Argument Workhorses)** (Impact: 49.9)
    * *Intent:* #------------------------------------------------------------------------------ # Validate image dat...
  * `AddImageDataHash` **(Compute Cores)** (Impact: 35.9)
    * *Intent:* #------------------------------------------------------------------------------ # Add specified imag...
  * `RebuildMakerNotes` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* #------------------------------------------------------------------------------ # rebuild maker note...
  * `GetOffList` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* #------------------------------------------------------------------------------ # Get sorted list of...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 21 instances
* *Amplified Cascading Flux:* 466 instances
* *Manual Memory Allocation (weighted view):* 28
* *State Mutation (weighted view):* 1466
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 622`, Structural Keywords (return/def/void/export) `structural_boundaries: 513`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 534`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` Image::ExifTool::Canon, Image::ExifTool::Fixup, Image::ExifTool::PanasonicRaw, Image::ExifTool::Sony, offset, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool/WriteQuickTime.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_8: 6.657, file_cluster_6: 17.389, file_cluster_3: 19.782
- **Magnitude:** 2970.64 | **LOC:** 2280 | **CtrlFlow:** 38.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteQuickTime` **(Many-Argument Workhorses)** (Impact: 1032.8)
    * *Intent:* #------------------------------------------------------------------------------ # Write a series of ...
  * `WriteItemInfo` **(Many-Argument Workhorses)** (Impact: 269.4)
    * *Intent:* #------------------------------------------------------------------------------ # Write ItemInformat...
  * `Handle_iloc` **(Many-Argument Workhorses)** (Impact: 78.3)
    * *Intent:* #------------------------------------------------------------------------------ # Handle offsets in ...
  * `WriteKeys` **(Many-Argument Workhorses)** (Impact: 67.2)
    * *Intent:* #------------------------------------------------------------------------------ # Write Meta Keys to...
  * `FormatQTValue` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* #------------------------------------------------------------------------------ # Format QuickTime v...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Cascading Flux:* 455 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 696`, Structural Keywords (return/def/void/export) `structural_boundaries: 414`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 468`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Compress::Zlib, Image::ExifTool::MIE, country, language, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool/BuildTagLookup.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.837)
- **Top Global Matches:** file_cluster_3: 6.837, file_cluster_8: 20.733, file_cluster_6: 33.583
- **Magnitude:** 2752.82 | **LOC:** 2873 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Compute Cores)** (Impact: 473.4)
    * *Intent:* #------------------------------------------------------------------------------ # New - create new B...
  * `WriteTagNames` **(Many-Argument Workhorses)** (Impact: 445.6)
    * *Intent:* #------------------------------------------------------------------------------ # Write the TagName ...
  * `WriteTagLookup` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* #------------------------------------------------------------------------------ # Rewrite this file ...
  * `CloseHtmlFiles` **(Compute Cores)** (Impact: 37.5)
    * *Intent:* #------------------------------------------------------------------------------ # Close all html fil...
  * `TweakOrder` **(Compute Cores)** (Impact: 31.9)
    * *Intent:* #------------------------------------------------------------------------------ # Tweak order of tab...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 495 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1524
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 756`, Structural Keywords (return/def/void/export) `structural_boundaries: 380`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 534`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 15`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.799
  * `Betweenness (structural):` 4.2e-05 | `Closeness (structural):` 0.000953
  * `Imports (Out-Degree: 12):` C, Exporter, Image::ExifTool, Image::ExifTool::Canon, Image::ExifTool::Exif, Image::ExifTool::HTML, Image::ExifTool::IPTC, Image::ExifTool::MacOS...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/XMP.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.603)
- **Top Global Matches:** file_cluster_8: 6.603, file_cluster_6: 17.145, file_cluster_3: 20.016
- **Magnitude:** 2529.34 | **LOC:** 4685 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **10**; blast radius 25.118; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.8%), Guard Balance (formerly Safety Score) (63.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseXMPElement` **(Many-Argument Workhorses)** (Impact: 450.1)
    * *Intent:* #------------------------------------------------------------------------------ # Recursively parse ...
  * `FoundXMP` **(Many-Argument Workhorses)** (Impact: 285.7)
    * *Intent:* #------------------------------------------------------------------------------ # We found an XMP pr...
  * `ProcessXMP` **(Many-Argument Workhorses)** (Impact: 261.8)
    * *Intent:* #------------------------------------------------------------------------------ # Process XMP data #...
  * `AddFlattenedTags` **(Many-Argument Workhorses)** (Impact: 106.2)
    * *Intent:* #------------------------------------------------------------------------------ # Generate flattened...
  * `PrintLensID` **(Many-Argument Workhorses)** (Impact: 57.4)
    * *Intent:* #------------------------------------------------------------------------------ # Inputs: 0) ExifToo...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 16 instances
* *Amplified Cascading Flux:* 350 instances
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 1082
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 540`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 382`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.118
  * `Betweenness (structural):` 0.001125 | `Closeness (structural):` 0.148627
  * `Imports (Out-Degree: 6):` Exporter, Image::ExifTool, Image::ExifTool::Charset, Image::ExifTool::Exif, Image::ExifTool::GPS, Image::ExifTool::PDF, closing, in...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/QuickTime.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.271)
- **Top Global Matches:** file_cluster_6: 6.271, file_cluster_4: 10.668, file_cluster_8: 15.124
- **Magnitude:** 2497.36 | **LOC:** 10736 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 1.044; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.7%), Guard Balance (formerly Safety Score) (55.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessMOV` **(Many-Argument Workhorses)** (Impact: 553.7)
    * *Intent:* #------------------------------------------------------------------------------ # Process a QuickTim...
  * `HandleItemInfo` **(Compute Cores)** (Impact: 118.8)
    * *Intent:* #------------------------------------------------------------------------------ # Process item infor...
  * `ProcessKeys` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* #------------------------------------------------------------------------------ # Read Meta Keys and...
  * `ParseItemLocation` **(Compute Cores)** (Impact: 39.6)
    * *Intent:* # infe - raw data for 'infe' box (when writing only) [retracted] # ipma: # Association - list of ass...
  * `ParseItemPropAssoc` **(Compute Cores)** (Impact: 35.5)
    * *Intent:* #------------------------------------------------------------------------------ # Parse item propert...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 352 instances
* *Manual Memory Allocation (weighted view):* 34
* *State Mutation (weighted view):* 1079
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 644`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 375`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 80`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.044
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.003972
  * `Imports (Out-Degree: 10):` Compress::Zlib, Image::ExifTool, Image::ExifTool::Exif, Image::ExifTool::Font, Image::ExifTool::GPS, Image::ExifTool::ID3, Image::ExifTool::LigoGPS, Image::ExifTool::MIE...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/PDF.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_8: 6.39, file_cluster_6: 16.104, file_cluster_3: 21.248
- **Magnitude:** 2252.28 | **LOC:** 2539 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 4.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%), Guard Balance (formerly Safety Score) (72.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessDict` **(Many-Argument Workhorses)** (Impact: 413.3)
    * *Intent:* #------------------------------------------------------------------------------ # Process PDF dictio...
  * `DecryptInit` **(Many-Argument Workhorses)** (Impact: 145.8)
    * *Intent:* #------------------------------------------------------------------------------ # Initialize decrypt...
  * `ReadPDF` **(Many-Argument Workhorses)** (Impact: 119.0)
    * *Intent:* #------------------------------------------------------------------------------ # Extract informatio...
  * `DecodeStream` **(Many-Argument Workhorses)** (Impact: 109.0)
    * *Intent:* #------------------------------------------------------------------------------ # Decode filtered st...
  * `ExtractObject` **(Many-Argument Workhorses)** (Impact: 99.2)
    * *Intent:* #------------------------------------------------------------------------------ # Extract PDF object...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 20 instances
* *Amplified Cascading Flux:* 317 instances
* *Manual Memory Allocation (weighted view):* 24
* *State Mutation (weighted view):* 972
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 519`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 338`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.111
  * `Betweenness (structural):` 0.000261 | `Closeness (structural):` 0.096899
  * `Imports (Out-Degree: 2):` Compress::Zlib, Digest::MD5, Digest::SHA, Encode, Exporter, Filter, Image::ExifTool, Image::ExifTool::AES...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Geotag.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.112)
- **Top Global Matches:** file_cluster_8: 8.112, file_cluster_6: 10.191, file_cluster_4: 18.424
- **Magnitude:** 2189.72 | **LOC:** 1693 | **CtrlFlow:** 40.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 6.259; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoadTrackLog` **(Many-Argument Workhorses)** (Impact: 576.0)
    * *Intent:* # fixtype- type of fix ('none'|'2d'|'3d'|'dgps'|'pps') # pdop - dilution of precision # hdop - horiz...
  * `SetGeoValues` **(Many-Argument Workhorses)** (Impact: 285.9)
    * *Intent:* #------------------------------------------------------------------------------ # Set new geotagging...
  * `ConvertGeosync` **(Compute Cores)** (Impact: 64.5)
    * *Intent:* #------------------------------------------------------------------------------ # Convert Geotagging...
  * `FindFix` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* #------------------------------------------------------------------------------ # Find nearest fix c...
  * `ScanOutwards` **(Many-Argument Workhorses)** (Impact: 19.3)
    * *Intent:* #------------------------------------------------------------------------------ # Scan outwards for ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 369 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 501`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 381`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.259
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.133114
  * `Imports (Out-Degree: 3):` Image::ExifTool, Image::ExifTool::GPS, Time::Local, YYYY, strict, time, vars
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Exif.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.906)
- **Top Global Matches:** file_cluster_6: 5.906, file_cluster_4: 10.93, file_cluster_8: 14.487
- **Magnitude:** 2087.7 | **LOC:** 7230 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **19**; blast radius 50.949; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.7%), Guard Balance (formerly Safety Score) (56.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessExif` **(Many-Argument Workhorses)** (Impact: 404.1)
    * *Intent:* #------------------------------------------------------------------------------ # Process EXIF direc...
  * `PrintLensID` **(Many-Argument Workhorses)** (Impact: 259.7)
  * `CalcScaleFactor35efl` **(Many-Argument Workhorses)** (Impact: 82.4)
    * *Intent:* #------------------------------------------------------------------------------ # Calculate scale fa...
  * `ConvertExifText` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* #------------------------------------------------------------------------------ # Convert EXIF text ...
  * `RebuildTIFF` **(Compute Cores)** (Impact: 28.5)
    * *Intent:* #------------------------------------------------------------------------------ # Rebuild TIFF thumb...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 259 instances
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 885
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 537`, Structural Keywords (return/def/void/export) `structural_boundaries: 452`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 367`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 50.949
  * `Betweenness (structural):` 0.001569 | `Closeness (structural):` 0.114594
  * `Imports (Out-Degree: 13):` Canon, Image::ExifTool, Image::ExifTool::ASF, Image::ExifTool::Canon, Image::ExifTool::Fixup, Image::ExifTool::GPS, Image::ExifTool::ICC_Profile, Image::ExifTool::MakerNotes...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/WriteXMP.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.344)
- **Top Global Matches:** file_cluster_6: 7.344, file_cluster_8: 12.204, file_cluster_4: 14.013
- **Magnitude:** 2015.22 | **LOC:** 1665 | **CtrlFlow:** 38.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.432; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteXMP` **(Many-Argument Workhorses)** (Impact: 649.2)
    * *Intent:* #------------------------------------------------------------------------------ # Write XMP informat...
  * `CheckXMP` **(Many-Argument Workhorses)** (Impact: 83.2)
    * *Intent:* #------------------------------------------------------------------------------ # Check XMP values f...
  * `SetPropertyPath` **(Many-Argument Workhorses)** (Impact: 81.0)
    * *Intent:* #------------------------------------------------------------------------------ # Set PropertyPath f...
  * `AddStructType` **(Many-Argument Workhorses)** (Impact: 40.6)
    * *Intent:* #------------------------------------------------------------------------------ # Inputs: 0) ExifToo...
  * `ProcessBlankInfo` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* #------------------------------------------------------------------------------ # Process blank-node...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 288 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 870
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 461`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 294`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Digest::MD5, Image::ExifTool, YYYY, list, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Image/ExifTool/MIE.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.487)
- **Top Global Matches:** file_cluster_3: 9.487, file_cluster_8: 15.108, file_cluster_6: 27.908
- **Magnitude:** 1408.56 | **LOC:** 2584 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 0.796; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%), Complexity Load (formerly Cognitive Load) (56.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteMIEGroup` **(Many-Argument Workhorses)** (Impact: 394.1)
    * *Intent:* #------------------------------------------------------------------------------ # Rewrite a MIE dire...
  * `ProcessMIEGroup` **(Many-Argument Workhorses)** (Impact: 163.9)
    * *Intent:* #------------------------------------------------------------------------------ # Process MIE direct...
  * `ProcessMIE` **(Many-Argument Workhorses)** (Impact: 111.4)
    * *Intent:* #------------------------------------------------------------------------------ # Read/write a MIE f...
  * `ReadMIEValue` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* #------------------------------------------------------------------------------ # ReadValue() with a...
  * `UpdateMieMap` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* #------------------------------------------------------------------------------ # Add user-defined M...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 191 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 593
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 516`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 211`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 14`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.796
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.003893
  * `Imports (Out-Degree: 5):` Compress::Zlib, Image::ExifTool, Image::ExifTool::Exif, Image::ExifTool::GPS, strict, units, vars
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/FlashPix.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.443)
- **Top Global Matches:** file_cluster_6: 6.443, file_cluster_8: 11.953, file_cluster_4: 13.261
- **Magnitude:** 1398.64 | **LOC:** 2432 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.867; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%), Guard Balance (formerly Safety Score) (64.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessFPX` **(Many-Argument Workhorses)** (Impact: 192.0)
    * *Intent:* #------------------------------------------------------------------------------ # Extract informatio...
  * `ReadFPXValue` **(Many-Argument Workhorses)** (Impact: 154.3)
    * *Intent:* #------------------------------------------------------------------------------ # Read FlashPix valu...
  * `ProcessProperties` **(Many-Argument Workhorses)** (Impact: 98.2)
    * *Intent:* #------------------------------------------------------------------------------ # Process FlashPix p...
  * `ProcessFPXR` **(Many-Argument Workhorses)** (Impact: 78.2)
    * *Intent:* #------------------------------------------------------------------------------ # Extract informatio...
  * `ProcessDocumentTable` **(Compute Cores)** (Impact: 52.7)
    * *Intent:* #------------------------------------------------------------------------------ # Process Microsoft ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 194 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 198`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.867
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.00286
  * `Imports (Out-Degree: 7):` Image::ExifTool, Image::ExifTool::ASF, Image::ExifTool::Exif, Image::ExifTool::Microsoft, strict, vars
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/HtmlDump.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.025)
- **Top Global Matches:** file_cluster_3: 6.025, file_cluster_8: 24.872, file_cluster_6: 37.901
- **Magnitude:** 1308.66 | **LOC:** 934 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.075; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print` **(Many-Argument Workhorses)** (Impact: 199.7)
    * *Intent:* #------------------------------------------------------------------------------ # Print dump informa...
  * `DumpTable` **(Many-Argument Workhorses)** (Impact: 185.0)
    * *Intent:* #------------------------------------------------------------------------------ # Dump a block of da...
  * `FinishTiffDump` **(Many-Argument Workhorses)** (Impact: 81.7)
    * *Intent:* #------------------------------------------------------------------------------ # Finish dumping of ...
  * `Open` **(Many-Argument Workhorses)** (Impact: 50.5)
    * *Intent:* #------------------------------------------------------------------------------ # Open or close a sp...
  * `high` **(Compute Cores)** (Impact: 46.3)
    * *Intent:* // highlight/unhighlight text
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 212 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 650
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 226`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.13289
  * `Imports (Out-Degree: 2):` Image::ExifTool, Image::ExifTool::HTML, message, previous, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/XMPStruct.pl` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.163)
- **Top Global Matches:** file_cluster_3: 7.163, file_cluster_8: 25.408, file_cluster_6: 38.38
- **Magnitude:** 1280.36 | **LOC:** 958 | **CtrlFlow:** 39.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 2.359; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.9%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckStruct` **(Many-Argument Workhorses)** (Impact: 149.8)
    * *Intent:* #------------------------------------------------------------------------------ # Recursively valida...
  * `RestoreStruct` **(Many-Argument Workhorses)** (Impact: 139.1)
    * *Intent:* #------------------------------------------------------------------------------ # Restore XMP struct...
  * `DeleteStruct` **(Many-Argument Workhorses)** (Impact: 90.8)
    * *Intent:* #------------------------------------------------------------------------------ # Delete matching st...
  * `AddNewStruct` **(Many-Argument Workhorses)** (Impact: 81.2)
    * *Intent:* #------------------------------------------------------------------------------ # Add new structure ...
  * `InflateStruct` **(Many-Argument Workhorses)** (Impact: 80.1)
    * *Intent:* #------------------------------------------------------------------------------ # Inflate structure ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 191 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 578
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 281`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 196`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.359
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.080601
  * `Imports (Out-Degree: 3):` Image::ExifTool, Image::ExifTool::TagLookup, Image::ExifTool::XMP, strict, vars
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Sony.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.411)
- **Top Global Matches:** file_cluster_6: 6.411, file_cluster_4: 12.593, file_cluster_8: 12.943
- **Magnitude:** 1085.24 | **LOC:** 11929 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **9**; blast radius 11.4; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.7%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (32.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessSR2` **(Many-Argument Workhorses)** (Impact: 99.1)
    * *Intent:* #------------------------------------------------------------------------------ # Read/Write SR2 IFD...
  * `ProcessMoreInfo` **(Many-Argument Workhorses)** (Impact: 57.7)
    * *Intent:* #------------------------------------------------------------------------------ # Read/Write MoreInf...
  * `ProcessSRF` **(Many-Argument Workhorses)** (Impact: 45.2)
    * *Intent:* #------------------------------------------------------------------------------ # Process SRF maker ...
  * `FinishARW` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* #------------------------------------------------------------------------------ # Finish writing ARW...
  * `ProcessSonyPIC` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* #------------------------------------------------------------------------------ # Process "SONY PIC\...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 137 instances
* *Manual Memory Allocation (weighted view):* 28
* *State Mutation (weighted view):* 423
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 411`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 149`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.4
  * `Betweenness (structural):` 0.000718 | `Closeness (structural):` 0.137752
  * `Imports (Out-Degree: 6):` Image::ExifTool, Image::ExifTool::Exif, Image::ExifTool::GPS, Image::ExifTool::Minolta, Image::ExifTool::MinoltaRaw, flash, strict, the...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Plot.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.508)
- **Top Global Matches:** file_cluster_3: 7.508, file_cluster_8: 21.091, file_cluster_6: 33.865
- **Magnitude:** 1072.7 | **LOC:** 734 | **CtrlFlow:** 40.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.499; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Complexity Load (formerly Cognitive Load) (82.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Draw` **(Many-Argument Workhorses)** (Impact: 277.7)
    * *Intent:* #------------------------------------------------------------------------------ # Draw SVG plot # In...
  * `AddPoints` **(Many-Argument Workhorses)** (Impact: 100.5)
    * *Intent:* #------------------------------------------------------------------------------ # Add points to SVG ...
  * `Settings` **(Compute Cores)** (Impact: 38.5)
    * *Intent:* #------------------------------------------------------------------------------ # Set plot settings ...
  * `GetGridSpacing` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* #------------------------------------------------------------------------------ # Calculate a nice r...
  * `new` **(Type Conversions)** (Impact: 9.1)
    * *Intent:* #------------------------------------------------------------------------------ # Create new plot ob...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 201 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 609
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 207`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.499
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001907
  * `Imports (Out-Degree: 0):` strict, vars
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/PNG.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.799)
- **Top Global Matches:** file_cluster_8: 7.799, file_cluster_6: 9.771, file_cluster_4: 18.051
- **Magnitude:** 1050.72 | **LOC:** 1734 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.615; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FoundPNG` **(Many-Argument Workhorses)** (Impact: 216.1)
    * *Intent:* #------------------------------------------------------------------------------ # Found a PNG tag --...
  * `ProcessPNG` **(Many-Argument Workhorses)** (Impact: 199.1)
    * *Intent:* #------------------------------------------------------------------------------ # Extract meta infor...
  * `ProcessProfile` **(Many-Argument Workhorses)** (Impact: 66.3)
    * *Intent:* #------------------------------------------------------------------------------ # Process encoded PN...
  * `ProcessPNG_eXIf` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* #------------------------------------------------------------------------------ # Process PNG eXIf/z...
  * `ConvertPNGDate` **(Compute Cores)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 138 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 424
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 148`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.615
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000953
  * `Imports (Out-Degree: 4):` Compress::Zlib, Image::ExifTool, Image::ExifTool::Samsung, Image::ExifTool::XMP, YYYY, restriction, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Jpeg2000.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_8: 6.28, file_cluster_6: 17.288, file_cluster_3: 19.594
- **Magnitude:** 1029.04 | **LOC:** 1696 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.799; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%), Complexity Load (formerly Cognitive Load) (56.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessJpeg2000Box` **(Many-Argument Workhorses)** (Impact: 257.2)
    * *Intent:* #------------------------------------------------------------------------------ # Process JPEG 2000 ...
  * `CreateNewBoxes` **(Compute Cores)** (Impact: 54.7)
    * *Intent:* #------------------------------------------------------------------------------ # Create new JPEG 20...
  * `ProcessBrotli` **(Many-Argument Workhorses)** (Impact: 53.6)
    * *Intent:* #------------------------------------------------------------------------------ # Read/write Brotli-...
  * `ProcessJP2` **(Compute Cores)** (Impact: 32.4)
    * *Intent:* #------------------------------------------------------------------------------ # Read/write meta in...
  * `ProcessJXL` **(Compute Cores)** (Impact: 23.3)
    * *Intent:* #------------------------------------------------------------------------------ # Read/write meta in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 152 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 464
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 160`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.799
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.001907
  * `Imports (Out-Degree: 3):` IO::Compress::Brotli, IO::Uncompress::Brotli, Image::ExifTool, Image::ExifTool::XMP, strict, vars
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/ID3.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.52)
- **Top Global Matches:** file_cluster_6: 6.52, file_cluster_4: 8.739, file_cluster_9: 16.086
- **Magnitude:** 961.44 | **LOC:** 1776 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 2.113; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.8%), Guard Balance (formerly Safety Score) (63.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessID3v2` **(Many-Argument Workhorses)** (Impact: 251.7)
    * *Intent:* #------------------------------------------------------------------------------ # Process ID3v2 info...
  * `ProcessID3` **(Many-Argument Workhorses)** (Impact: 93.2)
    * *Intent:* #------------------------------------------------------------------------------ # Extract ID3 inform...
  * `DecodeString` **(Compute Cores)** (Impact: 31.9)
    * *Intent:* #------------------------------------------------------------------------------ # Decode ID3 string ...
  * `ProcessSynText` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* #------------------------------------------------------------------------------ # Process ID3 synchr...
  * `ProcessMP3` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* #------------------------------------------------------------------------------ # Extract ID3 inform...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 138 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 423
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 147`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.113
  * `Betweenness (structural):` 0.000102 | `Closeness (structural):` 0.010592
  * `Imports (Out-Degree: 7):` Compress::Zlib, Image::ExifTool, Image::ExifTool::APE, Image::ExifTool::ASF, Image::ExifTool::MPEG, Image::ExifTool::XMP, strict, vars
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib/Image/ExifTool/Canon.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.549)
- **Top Global Matches:** file_cluster_6: 6.549, file_cluster_4: 11.061, file_cluster_8: 15.09
- **Magnitude:** 906.42 | **LOC:** 10924 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 10.287; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (86.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.4%), Connectivity (formerly Api Exposure) (39.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PrintLensID` **(Many-Argument Workhorses)** (Impact: 148.4)
    * *Intent:* #------------------------------------------------------------------------------ # Attempt to identif...
  * `ProcessSerialData` **(Many-Argument Workhorses)** (Impact: 52.1)
    * *Intent:* #------------------------------------------------------------------------------ # Process a serial s...
  * `ReadODD` **(Compute Cores)** (Impact: 35.9)
    * *Intent:* #------------------------------------------------------------------------------ # Read original deci...
  * `ValidateAFInfo` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* #------------------------------------------------------------------------------ # Validate CanonAFIn...
  * `ProcessFilters` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* #------------------------------------------------------------------------------ # Process a creative...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 93 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.287
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.102157
  * `Imports (Out-Degree: 3):` CameraISO, Image::ExifTool, Image::ExifTool::Exif, a, sharpening, strict, vars
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `html/commentary.html` (HTML) | Magnitude: 0.28 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 73), File & Network I/O (io: 61), Variable Declarations (core_var_decl: 49)
- `html/TagNames/PICT.html` (HTML) | Magnitude: 0.03 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 371), snake_case Names (design_snake_case: 371), Decorators, Annotations & Attributes (decorators: 223), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `html/mistakes.html` (HTML) | Magnitude: 0.14 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 23)
- `html/geolocation.html` (HTML) | Magnitude: 0.42 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 168), File & Network I/O (io: 126), Variable Declarations (core_var_decl: 125), snake_case Names (design_snake_case: 125)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `t/DNG.t` (PERL) | Magnitude: 24.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)
- `t/Canon.t` (PERL) | Magnitude: 24.6 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)
- `t/Kodak.t` (PERL) | Magnitude: 24.58 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)
- `t/PPM.t` (PERL) | Magnitude: 24.6 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)
- `t/Sanyo.t` (PERL) | Magnitude: 24.56 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `t/Photoshop.t` (PERL) | Magnitude: 24.62 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 3)
- `t/Real.t` (PERL) | Magnitude: 27.66 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Print / Console Output (debug_prints: 6), Branches & Conditionals (branch: 4)
- `t/PLUS.t` (PERL) | Magnitude: 24.68 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 4)
- `t/GPS.t` (PERL) | Magnitude: 22.7 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Print / Console Output (debug_prints: 6), Branches & Conditionals (branch: 5)
- `t/AFCP.t` (PERL) | Magnitude: 24.68 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Print / Console Output (debug_prints: 5), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/Image/ExifTool/Pentax.pm` (PERL) | Magnitude: 440.78 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5975), Variable Declarations (core_var_decl: 2209), PascalCase Names (design_pascal_case: 2055), Regex & String Matching (regex_execution: 213)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `exiftool` -> Churn: **100.0%** | Cog Load: 95.4157% | Debt: 9.8274%
- `lib/Image/ExifTool.pm` -> Churn: **100.0%** | Cog Load: 94.376% | Debt: 15.3974%
- `windows_exiftool` -> Churn: **100.0%** | Cog Load: 96.7298% | Debt: 9.7996%
- `lib/Image/ExifTool/BuildTagLookup.pm` -> Churn: **81.15%** | Cog Load: 93.9871% | Debt: 8.0207%
- `lib/Image/ExifTool/QuickTimeStream.pl` -> Churn: **74.72%** | Cog Load: 72.5613% | Debt: 16.9657%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/Image/ExifTool.pod` -> **exiftool** (100.0% isolated ownership) | Magnitude: 11704.48
- `lib/Image/ExifTool.pm` -> **exiftool** (100.0% isolated ownership) | Magnitude: 9475.88
- `lib/Image/ExifTool/Writer.pl` -> **exiftool** (100.0% isolated ownership) | Magnitude: 8987.9
- `exiftool` -> **exiftool** (100.0% isolated ownership) | Magnitude: 4996.2
- `windows_exiftool` -> **exiftool** (100.0% isolated ownership) | Magnitude: 4905.02

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Image/ExifTool.pm` -> **Severity: 0.829** (Bridge: 0.0083 * Flux: 100.0%)
- `lib/Image/ExifTool/Exif.pm` -> **Severity: 0.15** (Bridge: 0.0016 * Flux: 95.6411%)
- `lib/Image/ExifTool/Writer.pl` -> **Severity: 0.125** (Bridge: 0.0013 * Flux: 100.0%)
- `lib/Image/ExifTool/XMP.pm` -> **Severity: 0.112** (Bridge: 0.0011 * Flux: 99.9801%)
- `lib/Image/ExifTool/MacOS.pm` -> **Severity: 0.078** (Bridge: 0.0008 * Flux: 99.9826%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Image/ExifTool.pm` -> **Severity: 19.091** (Embedded: 0.2567 * Error Risk: 74.3666%)
- `lib/Image/ExifTool/Geotag.pm` -> **Severity: 11.316** (Embedded: 0.1331 * Error Risk: 85.009%)
- `lib/Image/ExifTool/HtmlDump.pm` -> **Severity: 11.072** (Embedded: 0.1329 * Error Risk: 83.3199%)
- `lib/File/RandomAccess.pm` -> **Severity: 11.064** (Embedded: 0.1424 * Error Risk: 77.679%)
- `lib/Image/ExifTool/Charset.pm` -> **Severity: 10.25** (Embedded: 0.1354 * Error Risk: 75.7041%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Image/ExifTool.pm` -> **Severity: 13286.3** (Blast Radius: 132.863 * Doc Risk: 100.0%)
- `lib/Image/ExifTool/Exif.pm` -> **Severity: 5094.9** (Blast Radius: 50.949 * Doc Risk: 100.0%)
- `lib/Image/ExifTool/Writer.pl` -> **Severity: 2779.9** (Blast Radius: 27.799 * Doc Risk: 100.0%)
- `lib/Image/ExifTool/XMP.pm` -> **Severity: 2511.8** (Blast Radius: 25.118 * Doc Risk: 100.0%)
- `lib/Image/ExifTool/GPS.pm` -> **Severity: 1866.4** (Blast Radius: 18.664 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1881 literal sites + 1 sites through wrappers = 1882
- **`panics_and_aborts`:** 56 literal sites + 4 sites through wrappers = 60

- `SigInt` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `exiftool`
- `SigInt` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `windows_exiftool`
- `notOK` (function, debug_prints, primitive): 1 call sites in 1 files -- `t/TestLib.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10540 call pairs -- scoped 21.3%, unique 0.0%, ambiguous 6.2%, external 72.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 10524 | 21.4% | 0.0% | 6.2% | 72.4% |
| html | 16 | 18.8% | 0.0% | 0.0% | 81.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 182 source files by call graph, 0 headers by include count, 868 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/Image/ExifTool.pm` | 156 (+1 possible) | 501 | 536 |
| `lib/Image/ExifTool/Writer.pl` | 77 (+29 possible) | 172 | 204 |
| `lib/Image/ExifTool/XMP.pm` | 24 | 38 | 237 |
| `lib/Image/ExifTool/Exif.pm` | 12 (+1 possible) | 20 | 17 |
| `lib/Image/ExifTool/XMPStruct.pl` | 6 | 10 | 18 |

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
