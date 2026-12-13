# ARCHITECTURAL_BRIEF: jellyfin
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jellyfin/jellyfin.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2223 analyzed artifact(s), 188637 LOC.
- **Load-bearing artifact:** `MediaBrowser.Controller/Entities/BaseItem.cs` -- 84 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Emby.Server.Implementations/ApplicationHost.cs` -- pulls in 102 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` at magnitude 6771.72 (structural weight, not risk).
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
| Total Artifacts | 2334 |
| Analyzed Artifacts (Scanned) | 2223 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 111 |
| Total LOC | 188637 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 95.2% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7431 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.043 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7146 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 152 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 1934 | 161633 | 87.0% |
| JSON | 235 | 25687 | 10.6% |
| PLAINTEXT | 19 | 0 | 0.9% |
| YAML | 11 | 698 | 0.5% |
| MARKDOWN | 8 | 0 | 0.4% |
| HTML | 7 | 591 | 0.3% |
| XML | 5 | 0 | 0.2% |
| CSS | 2 | 14 | 0.1% |
| SHELL | 2 | 14 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2185 |
| utf-8 | bom | 38 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 27%, State Mutators Files 20%, Data / Markup / Trivial 17%, Large Core Modules (2) 7%, Generic / Templated Code Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2193 | 98.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 27 | 1.2% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 111*

**Composition by Extension & Reason:**
- `.csproj`: 32x Excluded (Unsupported Extension: '.csproj'), 10x Unsupported Format (.csproj)
- `.cs`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Machine-Generated Source Code Signature: 1596 LOC), 2x Excluded (Machine-Generated Source Code Signature: 1611 LOC)
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.code-workspace'), 1x Unsupported Format (.undeterminable)
- `.json`: 4x Excluded (ignored directory: .vscode), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.props`: 3x Excluded (Unsupported Extension: '.props'), 1x Unsupported Format (.props)
- `.nfo`: 1x Excluded (Saturation: Line 9 exceeds 500 chars), 1x Excluded (Saturation: Line 35 exceeds 500 chars), 1x Excluded (Saturation: Line 12 exceeds 500 chars)
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 16938 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2399 LOC)
- `.srt`: 2x Excluded (Unsupported Extension: '.srt')
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.sh`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (Saturation: Line 48 exceeds 500 chars)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.sln`: 1x Excluded (Unsupported Extension: '.sln')
- `.dotsettings`: 1x Excluded (Unsupported Extension: '.DotSettings')
- `.ass`: 1x Excluded (Unsupported Extension: '.ass')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 6.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.4 | 30.9 | 47.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 17.0 | 5.2 | 5.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 15.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.1 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 20.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 303 | 142 | 0 | `Emby.Server.Implementations/Library/LibraryManager.cs` |
| cleanup | 196 | 79 | 0 | `Emby.Server.Implementations/HttpServer/WebSocketConnection.cs` |
| guards | 13496 | 1057 | 14 | `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` |
| danger | 1470 | 718 | 1 | `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs` |
| concurrency | 4978 | 457 | 5 | `Emby.Server.Implementations/Session/SessionManager.cs` |
| connectivity | 12112 | 1916 | 11 | `MediaBrowser.Controller/Entities/BaseItem.cs` |
| io | 706 | 213 | 0 | `Emby.Server.Implementations/IO/ManagedFileSystem.cs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `MediaBrowser.MediaEncoding/Encoder/MediaEncoder.cs` |
| time | 590 | 193 | 0 | `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs` |
| serialization | 118 | 41 | 0 | `tests/Jellyfin.Extensions.Tests/Json/Converters/JsonCommaDelimitedCollectionTests.cs` |
| regex | 24 | 17 | 0 | `Emby.Naming/Book/BookFileNameParser.cs` |
| events | 1570 | 250 | 1 | `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` |
| tests | 2592 | 163 | 0 | `tests/Jellyfin.MediaEncoding.Tests/Probing/ProbeResultNormalizerTests.cs` |
| docs | 38540 | 1568 | 40 | `Jellyfin.Api/Controllers/ImageController.cs` |
| debt | 233 | 122 | 0 | `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` |
| mutation | 37547 | 1360 | 38 | `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` |
| dead_code | 3096 | 1033 | 4 | `MediaBrowser.Controller/Entities/BaseItem.cs` |
| credential | 44 | 16 | 0 | `Emby.Naming/Common/NamingOptions.cs` |
| threat | 89 | 8 | 0 | `Emby.Server.Implementations/Localization/Core/fa.json` |
| ml_ai | 202 | 69 | 0 | `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` |
| ui | 86 | 9 | 0 | `MediaBrowser.Providers/Plugins/Tmdb/Configuration/config.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Emby.Server.Implementations/IO/ManagedFileSystem.cs` (Hits: 30)
- `Emby.Server.Implementations/Library/LibraryManager.cs` (Hits: 27)
- `Jellyfin.Server/Migrations/Routines/MoveExtractedFiles.cs` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **BaseItem.cs** (`MediaBrowser.Controller/Entities/BaseItem.cs`) — 84 inbound connections
2. **ILibraryManager.cs** (`MediaBrowser.Controller/Library/ILibraryManager.cs`) — 47 inbound connections
3. **Folder.cs** (`MediaBrowser.Controller/Entities/Folder.cs`) — 37 inbound connections
4. **LibraryManager.cs** (`Emby.Server.Implementations/Library/LibraryManager.cs`) — 35 inbound connections
5. **RequestHelpers.cs** (`Jellyfin.Api/Helpers/RequestHelpers.cs`) — 32 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ApplicationHost.cs** (`Emby.Server.Implementations/ApplicationHost.cs`) — 102 outbound dependencies
2. **LibraryManager.cs** (`Emby.Server.Implementations/Library/LibraryManager.cs`) — 54 outbound dependencies
3. **ProviderManager.cs** (`MediaBrowser.Providers/Manager/ProviderManager.cs`) — 41 outbound dependencies
4. **SessionManager.cs** (`Emby.Server.Implementations/Session/SessionManager.cs`) — 40 outbound dependencies
5. **LibraryController.cs** (`Jellyfin.Api/Controllers/LibraryController.cs`) — 39 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `TranslateQuery` **(Many-Argument Workhorses)** (@ `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs`) -> Impact: **587.3** | LOC: 946
- `ApplyTranscodingConditions` **(Many-Argument Workhorses)** (@ `MediaBrowser.Model/Dlna/StreamBuilder.cs`) -> Impact: **554.2** | LOC: 503
- `GetItems` **(Many-Argument Workhorses)** (@ `Jellyfin.Api/Controllers/ItemsController.cs`) -> Impact: **446.2** | LOC: 343
  * *Intent:* /// <param name="minWidth">Optional. Filter by the minimum width of the item.</param> /// <param name="minHeight">Optional. Filter by the minimum heig...
- `Filter` **(Many-Argument Workhorses)** (@ `MediaBrowser.Controller/Entities/UserViewBuilder.cs`) -> Impact: **327.4** | LOC: 473
- `FetchDataFromXmlNode` **(Many-Argument Workhorses)** (@ `MediaBrowser.XbmcMetadata/Parsers/BaseNfoParser.cs`) -> Impact: **269.1** | LOC: 393
  * *Intent:* /// <summary> /// Fetches metadata from an XML node. /// </summary> /// <param name="reader">The <see cref="XmlReader"/>.</param> /// <param name="ite...
- `FetchDataFromXmlNode` **(Many-Argument Workhorses)** (@ `MediaBrowser.LocalMetadata/Parsers/BaseItemXmlParser.cs`) -> Impact: **261.8** | LOC: 387
  * *Intent:* /// <summary> /// Fetches metadata from one Xml Element. /// </summary> /// <param name="reader">The reader.</param> /// <param name="itemResult">The ...
- `FetchDataFromTags` **(Many-Argument Workhorses)** (@ `MediaBrowser.Providers/MediaInfo/AudioFileProber.cs`) -> Impact: **261.0** | LOC: 300
  * *Intent:* /// <summary> /// Fetches data from the tags. /// </summary> /// <param name="audio">The <see cref="Audio"/>.</param> /// <param name="mediaInfo">The ...
- `GetVideoQualityParam` **(Many-Argument Workhorses)** (@ `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs`) -> Impact: **257.0** | LOC: 311
  * *Intent:* /// <summary> /// Gets the video bitrate to specify on the command line. /// </summary> /// <param name="state">Encoding state.</param> /// <param nam...
- `BuildStreamVideoItem` **(Many-Argument Workhorses)** (@ `MediaBrowser.Model/Dlna/StreamBuilder.cs`) -> Impact: **254.0** | LOC: 211
- `AttachBasicFields` **(Many-Argument Workhorses)** (@ `Emby.Server.Implementations/Dto/DtoService.cs`) -> Impact: **247.6** | LOC: 524
  * *Intent:* /// <summary> /// Sets simple property values on a DTOBaseItem. /// </summary> /// <param name="dto">The dto.</param> /// <param name="item">The item....

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Jellyfin.Api/Controllers` | 59 | 9993.64 | 17.07% | 52.63% |
| `MediaBrowser.Controller/MediaEncoding` | 16 | 7689.47 | 11.5% | 18.51% |
| `MediaBrowser.Controller/Entities` | 46 | 5001.1 | 10.71% | 41.99% |
| `Emby.Server.Implementations/Library` | 17 | 4035.7 | 28.48% | 34.01% |
| `MediaBrowser.Model/Dlna` | 24 | 3299.44 | 4.92% | 11.57% |
| `MediaBrowser.Providers/Manager` | 5 | 2845.0 | 29.01% | 17.55% |
| `Jellyfin.Server.Implementations/Item` | 7 | 2775.18 | 25.82% | 59.39% |
| `Jellyfin.Server/Migrations/Routines` | 29 | 2360.92 | 15.76% | 28.48% |
| `src/Jellyfin.LiveTv` | 4 | 2279.84 | 77.93% | 34.42% |
| `Jellyfin.Api/Helpers` | 8 | 2052.22 | 28.39% | 48.14% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `MediaBrowser.Controller/BaseItemManager/BaseItemManager.cs` -> **100.0%** Exposure
- `MediaBrowser.Controller/Extensions/ConfigurationExtensions.cs` -> **100.0%** Exposure
- `MediaBrowser.Controller/IO/IPathManager.cs` -> **99.9999%** Exposure
- `Jellyfin.Api/Extensions/ClaimsPrincipalExtensions.cs` -> **99.999%** Exposure
- `.github/workflows/release-bump-version.yaml` -> **99.9989%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Emby.Naming/Common/EpisodeExpression.cs` -> **100.0%** Exposure
- `Emby.Naming/Video/CleanStringParser.cs` -> **100.0%** Exposure
- `Emby.Photos/PhotoProvider.cs` -> **100.0%** Exposure
- `Emby.Server.Implementations/Dto/DtoService.cs` -> **100.0%** Exposure
- `Jellyfin.Api/Controllers/DisplayPreferencesController.cs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `MediaBrowser.Controller/Entities/BaseItem.cs` -> **44** Orphaned Functions | **0** Duplicates
- `Emby.Server.Implementations/Library/LibraryManager.cs` -> **41** Orphaned Functions | **0** Duplicates
- `Jellyfin.Api/Controllers/LiveTvController.cs` -> **39** Orphaned Functions | **0** Duplicates
- `Jellyfin.Api/Controllers/ImageController.cs` -> **27** Orphaned Functions | **0** Duplicates
- `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs` -> **25** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/Jellyfin.LiveTv.Tests/Test Data/SchedulesDirect/token_live_response.json` -> **100.0%** Exposure
- `MediaBrowser.Providers/Plugins/Tmdb/TmdbUtils.cs` -> **99.9833%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `11214` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.496)
- **Top Global Matches:** file_cluster_8: 5.496, file_cluster_6: 13.222, file_cluster_4: 21.978
- **Magnitude:** 6771.72 | **LOC:** 7852 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **23**; blast radius 2.187; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.8%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 74.7899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetVideoQualityParam` **(Many-Argument Workhorses)** (Impact: 257.0)
    * *Intent:* /// <summary> /// Gets the video bitrate to specify on the command line. /// </summary> /// <param n...
  * `GetIntelQsvDx11VidFiltersPrefered` **(Many-Argument Workhorses)** (Impact: 238.3)
  * `GetIntelQsvVaapiVidFiltersPrefered` **(Many-Argument Workhorses)** (Impact: 230.1)
  * `GetRkmppVidFiltersPrefered` **(Many-Argument Workhorses)** (Impact: 200.2)
  * `GetHwaccelType` **(Many-Argument Workhorses)** (Impact: 198.7)
    * *Intent:* /// <summary> /// Gets a hwaccel type to use as a hardware decoder depending on the system. /// </su...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 469 instances
* *State Mutation (weighted view):* 1515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1267`, Structural Keywords (return/def/void/export) `structural_boundaries: 1377`, Calls & Signatures With Arguments `args: 229`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 577`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 102`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 256`, Documentation Blocks `doc: 209`, Immutability (const/readonly/final) `immutability_locks: 48`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.187
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.022593
  * `Imports (Out-Degree: 4):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, MediaBrowser.Common.Configuration, MediaBrowser.Common.Configuration.IConfigurationManager, MediaBrowser.Controller.Extensions, MediaBrowser.Controller.IO...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.193)
- **Top Global Matches:** file_cluster_4: 11.193, file_cluster_6: 12.322, file_cluster_12: 14.74
- **Magnitude:** 2334.9 | **LOC:** 2737 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **35**; blast radius 1.273; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.3%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 23.2558% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TranslateQuery` **(Many-Argument Workhorses)** (Impact: 587.3)
  * `Map` **(Many-Argument Workhorses)** (Impact: 101.4)
    * *Intent:* /// <summary> /// Maps a Entity to the DTO. /// </summary> /// <param name="entity">The entity.</par...
  * `Map` **(Defensive Guards)** (Impact: 52.3)
    * *Intent:* /// <summary> /// Maps a Entity to the DTO. /// </summary> /// <param name="dto">The entity.</param>...
  * `UpdateOrInsertItems` **(Callbacks & Closures)** (Impact: 44.0)
    * *Intent:* /// <inheritdoc cref="IItemRepository"/>
  * `ApplyOrder` **(Many-Argument Workhorses)** (Impact: 39.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 313 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 1053
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 488`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 427`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 146`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.273
  * `Betweenness (structural):` 0.00011 | `Closeness (structural):` 0.001875
  * `Imports (Out-Degree: 4):` Jellyfin.Data.Enums, Jellyfin.Database.Implementations, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Entities.BaseItemEntity, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, Jellyfin.Extensions.Json, Jellyfin.Server.Implementations.Extensions...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `MediaBrowser.Model/Dlna/StreamBuilder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.057)
- **Top Global Matches:** file_cluster_8: 6.057, file_cluster_6: 13.814, file_cluster_4: 22.483
- **Magnitude:** 2143.48 | **LOC:** 2400 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 1.397; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (51.1%), Complexity Load (formerly Cognitive Load) (46.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.8%)
- **Documentation Coverage:** 64.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ApplyTranscodingConditions` **(Many-Argument Workhorses)** (Impact: 554.2)
  * `BuildStreamVideoItem` **(Many-Argument Workhorses)** (Impact: 254.0)
  * `BuildVideoItem` **(Defensive Guards)** (Impact: 120.4)
  * `GetSubtitleProfile` **(Many-Argument Workhorses)** (Impact: 88.8)
    * *Intent:* /// <summary> /// Normalizes input container. /// </summary> /// <param name="mediaSource">The <see ...
  * `GetOptimalAudioStream` **(Many-Argument Workhorses)** (Impact: 73.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 599`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 193`, Documentation Blocks `doc: 81`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.397
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.003169
  * `Imports (Out-Degree: 10):` Jellyfin.Data.Enums, Jellyfin.Extensions, MediaBrowser.Model.Dto, MediaBrowser.Model.Entities, MediaBrowser.Model.Extensions, MediaBrowser.Model.MediaInfo, MediaBrowser.Model.Session, Microsoft.Extensions.Logging...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Emby.Server.Implementations/Library/LibraryManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.846)
- **Top Global Matches:** file_cluster_0: 8.846, file_cluster_16: 8.897, file_cluster_4: 9.069
- **Magnitude:** 1897.2 | **LOC:** 3390 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **54**; blast radius 12.231; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Concurrency Surface (formerly Concurrency) (87.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.8%), Guard Balance (formerly Safety Score) (48.3%)
- **Documentation Coverage:** 68.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FillMissingEpisodeNumbersFromPath` **(Many-Argument Workhorses)** (Impact: 63.4)
    * *Intent:* /// <inheritdoc />
  * `DeleteItem` **(Many-Argument Workhorses)** (Impact: 49.7)
  * `FindExtras` **(Stateful Encapsulated Methods)** (Impact: 47.6)
  * `ResolvePath` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `GetNamedView` **(Many-Argument Workhorses)** (Impact: 35.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 120 instances
* *Async & Concurrency (weighted view):* 136
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 348`, Structural Keywords (return/def/void/export) `structural_boundaries: 459`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 208`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 104`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 263`, Documentation Blocks `doc: 190`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.231
  * `Betweenness (structural):` 0.001909 | `Closeness (structural):` 0.039494
  * `Imports (Out-Degree: 26):` BitFaster.Caching.Lru, Emby.Naming.Common, Emby.Naming.TV, Emby.Naming.TV.EpisodeInfo, Emby.Naming.Video.VideoResolver, Emby.Server.Implementations.Library.Resolvers, Emby.Server.Implementations.Library.Validators, Emby.Server.Implementations.Playlists...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `MediaBrowser.Controller/Entities/BaseItem.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.284)
- **Top Global Matches:** file_cluster_15: 8.284, file_cluster_16: 8.284, file_cluster_0: 8.364
- **Magnitude:** 1396.8 | **LOC:** 2689 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **34**; blast radius 24.858; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (81.9%), Debt Markers (formerly Tech Debt) (75.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.8%)
- **Documentation Coverage:** 68.5567% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetVersionInfo` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `GetMediaSourceName` **(Compute Cores)** (Impact: 33.1)
  * `RefreshMetadataForOwnedItem` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `AddImages` **(Defensive Guards)** (Impact: 23.4)
    * *Intent:* /// <summary> /// Adds the images, updating metadata if they already are part of this item. /// </su...
  * `RefreshExtras` **(Many-Argument Workhorses)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 127 instances
* *Async & Concurrency (weighted view):* 82
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 176`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 198`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 335`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.858
  * `Betweenness (structural):` 0.002211 | `Closeness (structural):` 0.049925
  * `Imports (Out-Degree: 15):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, MediaBrowser.Common.Extensions, MediaBrowser.Controller.Channels, MediaBrowser.Controller.Chapters...
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `Emby.Server.Implementations/Session/SessionManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.79)
- **Top Global Matches:** file_cluster_4: 6.79, file_cluster_16: 8.985, file_cluster_15: 9.311
- **Magnitude:** 1395.64 | **LOC:** 2155 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **40**; blast radius 0.824; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Guard Balance (formerly Safety Score) (56.9%), Complexity Load (formerly Cognitive Load) (38.1%)
- **Documentation Coverage:** 26.2712% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetSessions` **(Many-Argument Workhorses)** (Impact: 58.9)
    * *Intent:* /// <inheritdoc/>
  * `UpdateNowPlayingItem` **(Many-Argument Workhorses)** (Impact: 46.7)
    * *Intent:* /// <summary> /// Updates the now playing item id. /// </summary> /// <returns>Task.</returns>
  * `SendPlayCommand` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* /// <inheritdoc />
  * `CreateSessionInfo` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `OnPlaybackStopped` **(Defensive Guards)** (Impact: 30.6)
    * *Intent:* /// <summary> /// Used to report that playback has ended for an item. /// </summary> /// <param name...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 130 instances
* *Async & Concurrency (weighted view):* 174
* *State Mutation (weighted view):* 476
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 216`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 99`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 165`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.824
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.0009
  * `Imports (Out-Degree: 6):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Data.Events, Jellyfin.Data.Queries, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Entities.Security, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `MediaBrowser.MediaEncoding/Probing/ProbeResultNormalizer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.36)
- **Top Global Matches:** file_cluster_6: 7.36, file_cluster_8: 9.9, file_cluster_4: 15.197
- **Magnitude:** 1382.42 | **LOC:** 1761 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.597; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.3%), Complexity Load (formerly Cognitive Load) (36.7%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetMediaStream` **(Many-Argument Workhorses)** (Impact: 229.8)
    * *Intent:* /// <summary> /// Converts ffprobe stream info to our MediaStream class. /// </summary> /// <param n...
  * `GetMediaInfo` **(Many-Argument Workhorses)** (Impact: 116.4)
    * *Intent:* /// <summary> /// Transforms a FFprobe response into its <see cref="MediaInfo"/> equivalent. /// </s...
  * `SetAudioInfoFromTags` **(Many-Argument Workhorses)** (Impact: 69.1)
  * `FetchWtvInfo` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `ReadFromDictNode` **(Many-Argument Workhorses)** (Impact: 36.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 492
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 310`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 192`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 74`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00045
  * `Imports (Out-Degree: 1):` Jellyfin.Data.Enums, Jellyfin.Extensions, MediaBrowser.Controller.Extensions, MediaBrowser.Controller.Library, MediaBrowser.Model.Dto, MediaBrowser.Model.Entities, MediaBrowser.Model.Globalization, MediaBrowser.Model.MediaInfo...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Jellyfin.Api/Controllers/DynamicHlsController.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.402)
- **Top Global Matches:** file_cluster_6: 9.402, file_cluster_8: 10.679, file_cluster_4: 16.685
- **Magnitude:** 1350.24 | **LOC:** 2082 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **32**; blast radius 0.597; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.5%), Mutation Surface (formerly State Flux) (87.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.3%), Guard Balance (formerly Safety Score) (44.2%)
- **Documentation Coverage:** 54.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetLiveHlsStream` **(Many-Argument Workhorses)** (Impact: 141.3)
    * *Intent:* /// <param name="videoCodec">Optional. Specify a video codec to encode to, e.g. h264.</param> /// <p...
  * `GetHlsAudioSegment` **(Many-Argument Workhorses)** (Impact: 102.3)
    * *Intent:* /// <param name="transcodingMaxAudioChannels">Optional. The maximum number of audio channels to tran...
  * `GetMasterHlsAudioPlaylist` **(Many-Argument Workhorses)** (Impact: 98.4)
    * *Intent:* /// <param name="cpuCoreLimit">Optional. The limit of how many cpu cores to use.</param> /// <param ...
  * `GetVariantHlsAudioPlaylist` **(Many-Argument Workhorses)** (Impact: 97.4)
    * *Intent:* /// <param name="transcodingMaxAudioChannels">Optional. The maximum number of audio channels to tran...
  * `GetHlsVideoSegment` **(Many-Argument Workhorses)** (Impact: 96.7)
    * *Intent:* /// <param name="cpuCoreLimit">Optional. The limit of how many cpu cores to use.</param> /// <param ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Documentation Blocks `doc: 431`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` 2.6e-05 | `Closeness (structural):` 0.00045
  * `Imports (Out-Degree: 11):` Jellyfin.Api.Attributes, Jellyfin.Api.Extensions, Jellyfin.Api.Helpers, Jellyfin.Api.Models.StreamingDtos, Jellyfin.Data.Enums, Jellyfin.Extensions, Jellyfin.MediaEncoding.Hls.Playlist, MediaBrowser.Common.Configuration...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Emby.Server.Implementations/Dto/DtoService.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.314)
- **Top Global Matches:** file_cluster_6: 6.314, file_cluster_4: 10.98, file_cluster_8: 14.849
- **Magnitude:** 1320.52 | **LOC:** 1512 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.323; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.0%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AttachBasicFields` **(Many-Argument Workhorses)** (Impact: 247.6)
    * *Intent:* /// <summary> /// Sets simple property values on a DTOBaseItem. /// </summary> /// <param name="dto"...
  * `AddInheritedImages` **(Defensive Guards)** (Impact: 109.7)
  * `GetBaseItemDtoInternal` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `AttachUserSpecificInfo` **(Many-Argument Workhorses)** (Impact: 40.7)
    * *Intent:* /// <summary> /// Attaches the user specific info. /// </summary>
  * `AttachPeople` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* /// <summary> /// Attaches People DTO's to a DTOBaseItem. /// </summary> /// <param name="dto">The d...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 172 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 217`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 233`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 30`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Extensions, MediaBrowser.Common, MediaBrowser.Controller.Channels, MediaBrowser.Controller.Chapters, MediaBrowser.Controller.Drawing, MediaBrowser.Controller.Dto...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Jellyfin.Server/Migrations/Routines/MigrateLibraryDb.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.551)
- **Top Global Matches:** file_cluster_6: 7.551, file_cluster_8: 11.866, file_cluster_4: 14.404
- **Magnitude:** 1225.66 | **LOC:** 1483 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.597; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetItem` **(Compute Cores)** (Impact: 130.9)
  * `GetMediaStream` **(Compute Cores)** (Impact: 64.3)
    * *Intent:* /// <summary> /// Gets the media stream. /// </summary> /// <param name="reader">The reader.</param>...
  * `Perform` **(I/O & Config Routines)** (Impact: 63.9)
    * *Intent:* /// <inheritdoc/>
  * `ItemImageInfoFromValueString` **(Compute Cores)** (Impact: 32.1)
  * `GetUserData` **(Stateful Encapsulated Methods)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 261 instances
* *State Mutation (weighted view):* 820
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 298`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.00045
  * `Imports (Out-Degree: 4):` Emby.Server.Implementations.Data, Jellyfin.Database.Implementations, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Entities.BaseItemEntity, Jellyfin.Database.Implementations.Entities.Chapter, Jellyfin.Extensions, Jellyfin.Server.Implementations.Item, Jellyfin.Server.ServerSetupApp...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `MediaBrowser.Providers/Manager/MetadataService.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.717)
- **Top Global Matches:** file_cluster_4: 7.717, file_cluster_6: 8.587, file_cluster_16: 14.169
- **Magnitude:** 1211.66 | **LOC:** 1316 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **19**; blast radius 2.828; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.0%), Complexity Load (formerly Cognitive Load) (61.7%), Guard Balance (formerly Safety Score) (58.9%)
- **Documentation Coverage:** 92.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MergeBaseItemData` **(Many-Argument Workhorses)** (Impact: 207.6)
  * `RefreshMetadata` **(Many-Argument Workhorses)** (Impact: 96.3)
  * `RefreshWithProviders` **(Many-Argument Workhorses)** (Impact: 92.5)
  * `GetProviders` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* /// <summary> /// Gets the providers. /// </summary> /// <param name="item">A media item.</param> //...
  * `SaveInternal` **(Stateful Encapsulated Methods)** (Impact: 32.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 97 instances
* *Async & Concurrency (weighted view):* 79
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 129`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.828
  * `Betweenness (structural):` 0.000412 | `Closeness (structural):` 0.027501
  * `Imports (Out-Degree: 8):` Jellyfin.Extensions, MediaBrowser.Controller.Configuration, MediaBrowser.Controller.Entities, MediaBrowser.Controller.Entities.Audio, MediaBrowser.Controller.IO, MediaBrowser.Controller.Library, MediaBrowser.Controller.Persistence, MediaBrowser.Controller.Providers...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `MediaBrowser.Controller/Entities/Folder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_4: 6.467, file_cluster_6: 10.886, file_cluster_16: 11.912
- **Magnitude:** 1048.1 | **LOC:** 1882 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **32**; blast radius 7.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Concurrency Surface (formerly Concurrency) (85.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%)
- **Documentation Coverage:** 68.9655% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ValidateChildrenInternal2` **(Many-Argument Workhorses)** (Impact: 103.3)
  * `AllowBoxSetCollapsing` **(Compute Cores)** (Impact: 61.2)
  * `CollapseBoxSetItemsIfNeeded` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `CollapseBoxSetItems` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `RequiresPostFiltering` **(Compute Cores)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 67 instances
* *Async & Concurrency (weighted view):* 67
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 95`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 132`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.93
  * `Betweenness (structural):` 0.000934 | `Closeness (structural):` 0.038632
  * `Imports (Out-Degree: 15):` J2N.Collections.Generic.Extensions, Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, MediaBrowser.Controller.Channels, MediaBrowser.Controller.Collections...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `src/Jellyfin.LiveTv/LiveTvManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.677)
- **Top Global Matches:** file_cluster_0: 8.677, file_cluster_16: 9.358, file_cluster_10: 9.864
- **Magnitude:** 928.2 | **LOC:** 1293 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 0.519; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 91.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetEmbyRecordingsAsync` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `GetTimers` **(Callbacks & Closures)** (Impact: 26.6)
  * `AddRecordingInfo` **(Stateful Encapsulated Methods)** (Impact: 23.3)
  * `AddChannelInfo` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `GetTimersInternal` **(Callbacks & Closures)** (Impact: 20.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 99 instances
* *Async & Concurrency (weighted view):* 144
* *State Mutation (weighted view):* 357
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 159`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 94`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.519
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001023
  * `Imports (Out-Degree: 4):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Data.Events, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.LiveTv.Configuration, MediaBrowser.Common.Extensions, MediaBrowser.Controller.Channels...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `MediaBrowser.MediaEncoding/Encoder/MediaEncoder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.844)
- **Top Global Matches:** file_cluster_4: 5.844, file_cluster_16: 10.015, file_cluster_15: 10.036
- **Magnitude:** 848.64 | **LOC:** 1400 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **32**; blast radius 1.663; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%), Concurrency Surface (formerly Concurrency) (54.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ExtractVideoImagesOnIntervalAccelerated` **(Many-Argument Workhorses)** (Impact: 110.6)
    * *Intent:* /// <inheritdoc />
  * `ExtractImageInternal` **(Many-Argument Workhorses)** (Impact: 107.4)
  * `ExtractVideoImagesOnIntervalInternal` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `GetMediaInfoInternal` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* /// <summary> /// Gets the media info internal. /// </summary> /// <returns>Task{MediaInfoResult}.</...
  * `SetFFmpegPath` **(I/O & Config Routines)** (Impact: 26.3)
    * *Intent:* /// <summary> /// Run at startup to validate ffmpeg. /// Sets global variables FFmpegPath. /// Prece...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 59 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 108`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 58`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.663
  * `Betweenness (structural):` 0.000297 | `Closeness (structural):` 0.026533
  * `Imports (Out-Degree: 3):` AsyncKeyedLock, Jellyfin.Data.Enums, Jellyfin.Extensions, Jellyfin.Extensions.Json, Jellyfin.Extensions.Json.Converters, MediaBrowser.Common, MediaBrowser.Common.Configuration, MediaBrowser.Common.Extensions...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Jellyfin.LiveTv/Channels/ChannelManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.693)
- **Top Global Matches:** file_cluster_0: 8.693, file_cluster_16: 8.766, file_cluster_4: 9.63
- **Magnitude:** 843.46 | **LOC:** 1216 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **34**; blast radius 4.931; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (55.9%), Complexity Load (formerly Cognitive Load) (48.3%)
- **Documentation Coverage:** 30.5085% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetChannelItemEntityAsync` **(Many-Argument Workhorses)** (Impact: 143.1)
  * `GetChannelItems` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `GetChannelsInternalAsync` **(Defensive Guards)** (Impact: 26.6)
    * *Intent:* /// <inheritdoc />
  * `GetChannelItemsInternal` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* /// <inheritdoc />
  * `GetChannelDataCachePath` **(Many-Argument Workhorses)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 85 instances
* *Async & Concurrency (weighted view):* 130
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 122`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 80`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 62`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.931
  * `Betweenness (structural):` 0.000184 | `Closeness (structural):` 0.034707
  * `Imports (Out-Degree: 9):` AsyncKeyedLock, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, Jellyfin.Extensions.Json, MediaBrowser.Common.Extensions, MediaBrowser.Controller.Channels...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `Jellyfin.Api/Controllers/ImageController.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.759)
- **Top Global Matches:** file_cluster_13: 8.759, file_cluster_0: 8.834, file_cluster_16: 9.287
- **Magnitude:** 728.34 | **LOC:** 2070 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.597; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.1%), Mutation Surface (formerly State Flux) (69.3%), Guard Balance (formerly Safety Score) (46.5%), Debt Markers (formerly Tech Debt) (35.7%)
- **Documentation Coverage:** 24.3902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetImageInternal` **(Many-Argument Workhorses)** (Impact: 94.4)
  * `GetImageResult` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `GetSplashscreen` **(Many-Argument Workhorses)** (Impact: 17.0)
    * *Intent:* /// <summary> /// Generates or gets the splashscreen. /// </summary> /// <param name="tag">Supply th...
  * `GetItemImageInfos` **(Defensive Guards)** (Impact: 15.6)
    * *Intent:* /// <summary> /// Get item image infos. /// </summary> /// <param name="itemId">Item id.</param> ///...
  * `GetUserImage` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* /// <summary> /// Get user profile image. /// </summary> /// <param name="userId">User id.</param> /...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 121
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 91`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 515`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.00045
  * `Imports (Out-Degree: 9):` Jellyfin.Api.Attributes, Jellyfin.Api.Extensions, Jellyfin.Api.Helpers, Jellyfin.Extensions, MediaBrowser.Common.Api, MediaBrowser.Common.Configuration, MediaBrowser.Controller.Configuration, MediaBrowser.Controller.Drawing...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `MediaBrowser.XbmcMetadata/Parsers/BaseNfoParser.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.642)
- **Top Global Matches:** file_cluster_6: 7.642, file_cluster_8: 10.703, file_cluster_4: 15.168
- **Magnitude:** 728.16 | **LOC:** 1020 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **22**; blast radius 2.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (23.8%)
- **Documentation Coverage:** 52.9412% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FetchDataFromXmlNode` **(Many-Argument Workhorses)** (Impact: 269.1)
    * *Intent:* /// <summary> /// Fetches metadata from an XML node. /// </summary> /// <param name="reader">The <se...
  * `FetchFromVideoNode` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `Fetch` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /// <summary> /// Fetches the specified item. /// </summary> /// <param name="item">The <see cref="M...
  * `FetchFromRatingNode` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `FetchThumbNode` **(Many-Argument Workhorses)** (Impact: 31.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 52`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.864
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.004538
  * `Imports (Out-Degree: 3):` Jellyfin.Data.Enums, Jellyfin.Extensions, MediaBrowser.Common.Configuration, MediaBrowser.Common.Providers, MediaBrowser.Controller.Entities, MediaBrowser.Controller.Entities.Movies, MediaBrowser.Controller.Entities.TV, MediaBrowser.Controller.Extensions...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/Jellyfin.LiveTv/DefaultLiveTvService.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.14)
- **Top Global Matches:** file_cluster_16: 8.14, file_cluster_0: 8.503, file_cluster_4: 8.546
- **Magnitude:** 719.38 | **LOC:** 1000 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.525; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.6102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UpdateTimersForSeriesTimer` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `CopyProgramInfoToTimerInfo` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `CreateTimer` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `CreateTimer` **(Defensive Guards)** (Impact: 17.9)
  * `CancelTimerInternal` **(Stateful Encapsulated Methods)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 95
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 152`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 50`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.525
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.001023
  * `Imports (Out-Degree: 5):` Jellyfin.Data.Enums, Jellyfin.Data.Events, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, Jellyfin.LiveTv.Configuration, Jellyfin.LiveTv.Timers, MediaBrowser.Common.Extensions, MediaBrowser.Controller.Configuration...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Emby.Server.Implementations/Library/MediaSourceManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.399)
- **Top Global Matches:** file_cluster_16: 8.399, file_cluster_4: 8.511, file_cluster_0: 8.518
- **Magnitude:** 671.36 | **LOC:** 925 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **33**; blast radius 2.47; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (65.4%), Guard Balance (formerly Safety Score) (56.9%)
- **Documentation Coverage:** 81.0345% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddMediaInfoWithProbe` **(Many-Argument Workhorses)** (Impact: 81.6)
  * `GetPlaybackMediaSources` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `SetDefaultSubtitleStreamIndex` **(Stateful Encapsulated Methods)** (Impact: 26.2)
  * `AddMediaInfo` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `SetDefaultAudioStreamIndex` **(Stateful Encapsulated Methods)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 88
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.47
  * `Betweenness (structural):` 0.00016 | `Closeness (structural):` 0.03289
  * `Imports (Out-Degree: 7):` AsyncKeyedLock, Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, Jellyfin.Extensions.Json, MediaBrowser.Common.Configuration...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `MediaBrowser.Controller/Entities/UserViewBuilder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.244)
- **Top Global Matches:** file_cluster_4: 7.244, file_cluster_16: 9.415, file_cluster_0: 10.025
- **Magnitude:** 646.5 | **LOC:** 1028 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 1.35; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Filter` **(Many-Argument Workhorses)** (Impact: 327.4)
  * `GetUserItems` **(Many-Argument Workhorses)** (Impact: 53.2)
  * `SortAndPage` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `GetMediaFolders` **(Stateful Encapsulated Methods)** (Impact: 11.4)
  * `FilterForAdjacency` **(Generic / Templated Code)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.35
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.027815
  * `Imports (Out-Degree: 9):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Entities.TV.Series, MediaBrowser.Controller.Library...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Jellyfin.Api/Controllers/ItemsController.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.496)
- **Top Global Matches:** file_cluster_4: 9.496, file_cluster_6: 9.71, file_cluster_13: 15.166
- **Magnitude:** 640.26 | **LOC:** 1041 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.597; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.7%), Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.0%), Complexity Load (formerly Cognitive Load) (14.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetItems` **(Many-Argument Workhorses)** (Impact: 446.2)
    * *Intent:* /// <param name="minWidth">Optional. Filter by the minimum width of the item.</param> /// <param nam...
  * `GetResumeItems` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /// <param name="searchTerm">The search term.</param> /// <param name="parentId">Specify this to loc...
  * `UpdateItemUserData` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* /// <summary> /// Update Item User Data. /// </summary> /// <param name="userId">The user id.</param...
  * `GetItemUserData` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* /// <summary> /// Get Item User Data. /// </summary> /// <param name="userId">The user id.</param> /...
  * `GetResumeItemsLegacy` **(Many-Argument Workhorses)** (Impact: 5.8)
    * *Intent:* /// <param name="searchTerm">The search term.</param> /// <param name="parentId">Specify this to loc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 266`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.00045
  * `Imports (Out-Degree: 6):` Jellyfin.Api.Extensions, Jellyfin.Api.Helpers, Jellyfin.Api.ModelBinders, Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions, MediaBrowser.Common.Extensions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Jellyfin.Networking/Manager/NetworkManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.325)
- **Top Global Matches:** file_cluster_4: 7.325, file_cluster_6: 10.979, file_cluster_16: 12.211
- **Magnitude:** 632.68 | **LOC:** 1178 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.666; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (57.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.2%), Complexity Load (formerly Cognitive Load) (23.8%)
- **Documentation Coverage:** 4.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetBindAddress` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* /// <inheritdoc/>
  * `MatchesPublishedServerUrl` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* /// <summary> /// Attempts to match the source against the published server URL overrides. /// </sum...
  * `FilterBindSettings` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* /// <summary> /// Filters a list of bind addresses and exclusions on available interfaces. /// </sum...
  * `GetAllBindInterfaces` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* /// <summary> /// Reads the jellyfin configuration of the configuration manager and produces a list ...
  * `InitializeOverrides` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* /// <summary> /// Parses the user defined overrides into the dictionary object. /// Overrides are th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 96`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 157`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.666
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001406
  * `Imports (Out-Degree: 3):` J2N.Collections.Generic.Extensions, MediaBrowser.Common.Configuration, MediaBrowser.Common.Configuration.IConfigurationManager, MediaBrowser.Common.Net, MediaBrowser.Controller.Extensions.ConfigurationExtensions, MediaBrowser.Model.Net, Microsoft.AspNetCore.Http, Microsoft.Extensions.Configuration...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `MediaBrowser.Providers/MediaInfo/FFProbeVideoInfo.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.158)
- **Top Global Matches:** file_cluster_6: 6.158, file_cluster_4: 10.839, file_cluster_8: 14.98
- **Magnitude:** 625.8 | **LOC:** 675 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **27**; blast radius 0.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (65.7%), Complexity Load (formerly Cognitive Load) (48.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FetchEmbeddedInfo` **(Many-Argument Workhorses)** (Impact: 106.1)
  * `Fetch` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `AddExternalSubtitlesAsync` **(Many-Argument Workhorses)** (Impact: 28.0)
    * *Intent:* /// <summary> /// Adds the external subtitles. /// </summary> /// <param name="video">The video.</pa...
  * `FetchBdInfo` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `ProbeVideo` **(Many-Argument Workhorses)** (Impact: 25.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 64 instances
* *Async & Concurrency (weighted view):* 56
* *State Mutation (weighted view):* 230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 102`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.652
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.0009
  * `Imports (Out-Degree: 4):` Jellyfin.Data.Enums, Jellyfin.Extensions, MediaBrowser.Common.Configuration, MediaBrowser.Controller.Chapters, MediaBrowser.Controller.Configuration, MediaBrowser.Controller.Entities, MediaBrowser.Controller.Entities.Movies, MediaBrowser.Controller.Entities.TV...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Jellyfin.Server.Implementations/Users/UserManager.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 9.059)
- **Top Global Matches:** file_cluster_16: 9.059, file_cluster_4: 9.141, file_cluster_12: 9.239
- **Magnitude:** 614.98 | **LOC:** 895 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 0.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (56.4%), Guard Balance (formerly Safety Score) (55.7%)
- **Documentation Coverage:** 25.4902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AuthenticateUser` **(Many-Argument Workhorses)** (Impact: 54.8)
    * *Intent:* /// <inheritdoc/>
  * `GetUserDto` **(Defensive Guards)** (Impact: 21.4)
    * *Intent:* /// <inheritdoc/>
  * `UpdatePolicyAsync` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* /// <inheritdoc/>
  * `RenameUser` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* /// <inheritdoc/>
  * `GetAuthenticationProviders` **(Stateful Encapsulated Methods)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 179
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 84`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.734
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0009
  * `Imports (Out-Degree: 1):` Jellyfin.Data, Jellyfin.Data.Enums, Jellyfin.Data.Events, Jellyfin.Data.Events.Users, Jellyfin.Database.Implementations, Jellyfin.Database.Implementations.Entities, Jellyfin.Database.Implementations.Enums, Jellyfin.Extensions...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `MediaBrowser.LocalMetadata/Parsers/BaseItemXmlParser.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.982)
- **Top Global Matches:** file_cluster_4: 7.982, file_cluster_9: 9.895, file_cluster_6: 11.754
- **Magnitude:** 612.58 | **LOC:** 873 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.872; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (22.4%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FetchDataFromXmlNode` **(Many-Argument Workhorses)** (Impact: 261.8)
    * *Intent:* /// <summary> /// Fetches metadata from one Xml Element. /// </summary> /// <param name="reader">The...
  * `FetchFromSharesNode` **(Stateful Encapsulated Methods)** (Impact: 25.0)
  * `FetchDataFromPersonsNode` **(Stateful Encapsulated Methods)** (Impact: 22.4)
    * *Intent:* /// <summary> /// Fetches the data from persons node. /// </summary> /// <param name="reader">The re...
  * `GetLinkedChild` **(Stateful Encapsulated Methods)** (Impact: 21.7)
    * *Intent:* /// <summary> /// Get linked child. /// </summary> /// <param name="reader">The xml reader.</param> ...
  * `GetShare` **(Stateful Encapsulated Methods)** (Impact: 21.7)
    * *Intent:* /// <summary> /// Get share. /// </summary> /// <param name="reader">The xml reader.</param> /// <re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 65`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.872
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.0009
  * `Imports (Out-Degree: 2):` Jellyfin.Data.Enums, Jellyfin.Extensions, MediaBrowser.Controller.Entities, MediaBrowser.Controller.Extensions, MediaBrowser.Controller.Playlists, MediaBrowser.Controller.Providers, MediaBrowser.Model.Entities, Microsoft.Extensions.Logging...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Jellyfin.Server.Implementations/Activity/ActivityManager.cs` (CSHARP) | Magnitude: 134.12 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Calls & Signatures With Arguments (args: 39), Variable Declarations (core_var_decl: 34)
- `MediaBrowser.Controller/Entities/Audio/Audio.cs` (CSHARP) | Magnitude: 59.44 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Documentation Blocks (doc: 19), Public / Exported Surface (api: 18)
- `Emby.Server.Implementations/Library/ExternalDataManager.cs` (CSHARP) | Magnitude: 25.98 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Documentation Blocks (doc: 13), Imports & Includes (import: 11)
- `MediaBrowser.Providers/Trickplay/TrickplayImagesTask.cs` (CSHARP) | Magnitude: 35.48 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 23), Documentation Blocks (doc: 16)
- `Emby.Server.Implementations/Library/LibraryManager.cs` (CSHARP) | Magnitude: 1897.2 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2551), Structural Keywords (return/def/void/export) (structural_boundaries: 459), Variable Declarations (core_var_decl: 400), Branches & Conditionals (branch: 348)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/Jellyfin.Database/Jellyfin.Database.Implementations/ModelConfiguration/DisplayPreferencesConfiguration.cs` (CSHARP) | Magnitude: 4.38 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Documentation Blocks (doc: 4), Calls & Signatures With Arguments (args: 3)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20200613202153_AddUsers.cs` (CSHARP) | Magnitude: 57.44 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Variable Declarations (core_var_decl: 67), State Mutation (state_mutation: 48), PascalCase Names (design_pascal_case: 46)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20210814002109_AddDevices.cs` (CSHARP) | Magnitude: 26.8 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Variable Declarations (core_var_decl: 29), State Mutation (state_mutation: 19), PascalCase Names (design_pascal_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `MediaBrowser.Controller/Entities/Audio/MusicAlbum.cs` (CSHARP) | Magnitude: 116.86 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 31), Calls & Signatures With Arguments (args: 25)
- `MediaBrowser.Controller/MediaEncoding/BaseEncodingJobOptions.cs` (CSHARP) | Magnitude: 69.36 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 80), Space Indentation (indent_spaces: 75), Public / Exported Surface (api: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `MediaBrowser.Model/LiveTv/TunerHostInfo.cs` (CSHARP) | Magnitude: 26.06 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Public / Exported Surface (api: 18), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `tests/Jellyfin.Server.Implementations.Tests/TypedBaseItem/BaseItemKindTests.cs` (CSHARP) | Magnitude: 25.12 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `MediaBrowser.Controller/Channels/Channel.cs` (CSHARP) | Magnitude: 32.74 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/Jellyfin.Server.Implementations.Tests/QuickConnect/QuickConnectManagerTests.cs` (CSHARP) | Magnitude: 82.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 21)
- `MediaBrowser.Model/Users/UserPolicy.cs` (CSHARP) | Magnitude: 83.54 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Public / Exported Surface (api: 46), Documentation Blocks (doc: 35), Variable Declarations (core_var_decl: 35)
- `tests/Jellyfin.Server.Implementations.Tests/Data/SearchPunctuationTests.cs` (CSHARP) | Magnitude: 32.94 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 20), Calls & Signatures With Arguments (args: 12)
- `Jellyfin.Api/Controllers/ImageController.cs` (CSHARP) | Magnitude: 728.34 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1372), Documentation Blocks (doc: 515), Decorators, Annotations & Attributes (decorators: 442), Structural Keywords (return/def/void/export) (structural_boundaries: 217)
- `src/Jellyfin.MediaEncoding.Keyframes/FfTool/FfToolKeyframeExtractor.cs` (CSHARP) | Magnitude: 3.92 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/Jellyfin.Naming.Tests/TV/SimpleEpisodeTests.cs` (CSHARP) | Magnitude: 8.98 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Decorators, Annotations & Attributes (decorators: 17), Test Assertions (test: 13), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `MediaBrowser.Controller/Entities/BaseItem.cs` (CSHARP) | Magnitude: 1396.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1806), Documentation Blocks (doc: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 329), Variable Declarations (core_var_decl: 236)
- `MediaBrowser.Model/Net/IPData.cs` (CSHARP) | Magnitude: 26.94 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 32), Space Indentation (indent_spaces: 31), Public / Exported Surface (api: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `MediaBrowser.Model/Dlna/DirectPlayProfile.cs` (CSHARP) | Magnitude: 17.62 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 30), Space Indentation (indent_spaces: 20), Public / Exported Surface (api: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `Jellyfin.Server/Migrations/Routines/DisableLegacyAuthorization.cs` (CSHARP) | Magnitude: 15.78 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Documentation Blocks (doc: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 3)
- `Emby.Naming/Video/FileStackRule.cs` (CSHARP) | Magnitude: 20.3 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Documentation Blocks (doc: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `Jellyfin.Api/Models/SystemInfoDtos/SystemStorageDto.cs` (CSHARP) | Magnitude: 20.7 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 27), Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 10)
- `MediaBrowser.Providers/MediaInfo/SubtitleScheduledTask.cs` (CSHARP) | Magnitude: 126.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Variable Declarations (core_var_decl: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 28)
- `fuzz/Emby.Server.Implementations.Fuzz/Program.cs` (CSHARP) | Magnitude: 24.52 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 13), Imports & Includes (import: 11)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20240729140605_AddMediaSegments.cs` (CSHARP) | Magnitude: 11.64 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 6), PascalCase Names (design_pascal_case: 6)
- `src/Jellyfin.LiveTv/TunerHosts/HdHomerun/HdHomerunUdpStream.cs` (CSHARP) | Magnitude: 93.34 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 27), Imports & Includes (import: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `MediaBrowser.Common/Net/NetworkConfigurationStore.cs` (CSHARP) | Magnitude: 6.42 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 9), Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3)
- `MediaBrowser.Model/Dto/TrickplayInfoDto.cs` (CSHARP) | Magnitude: 18.48 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 28), Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Jellyfin.Server.Implementations/DbConfiguration/DatabaseConfigurationStore.cs` (CSHARP) | Magnitude: 6.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4)
- `src/Jellyfin.Drawing.Skia/PercentPlayedDrawer.cs` (CSHARP) | Magnitude: 8.2 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 9), Variable Declarations (core_var_decl: 5)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20241112152323_FixAncestorIdConfig.cs` (CSHARP) | Magnitude: 6.28 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Documentation Blocks (doc: 3), Calls & Signatures With Arguments (args: 2)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20200613202153_AddUsers.Designer.cs` (CSHARP) | Magnitude: 7.02 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Calls & Signatures With Arguments (args: 11), Closures & Lambdas (closures: 10), Generics & Type Parameters (generics: 10)
- `src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite/Migrations/20210407110544_NullableCustomPrefValue.Designer.cs` (CSHARP) | Magnitude: 10.02 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Calls & Signatures With Arguments (args: 20), Closures & Lambdas (closures: 19), Variable Declarations (core_var_decl: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `MediaBrowser.Controller/Providers/IMetadataService.cs` (CSHARP) | Magnitude: 30.32 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Documentation Blocks (doc: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Imports & Includes (import: 5)
- `MediaBrowser.Controller/Providers/IHasLookupInfo.cs` (CSHARP) | Magnitude: 19.82 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `MediaBrowser.Controller/Providers/ILocalImageProvider.cs` (CSHARP) | Magnitude: 20.34 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Documentation Blocks (doc: 3), Imports & Includes (import: 2)
- `MediaBrowser.Controller/Providers/MetadataResult.cs` (CSHARP) | Magnitude: 30.9 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 8)
- `MediaBrowser.Model/Plugins/IHasWebPages.cs` (CSHARP) | Magnitude: 19.82 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `MediaBrowser.Controller/Session/ISessionController.cs` (CSHARP) | Magnitude: 23.42 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Documentation Blocks (doc: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4)
- `MediaBrowser.Controller/Drawing/IImageProcessor.cs` (CSHARP) | Magnitude: 55.02 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 71), Space Indentation (indent_spaces: 18), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)
- `MediaBrowser.Model/Globalization/CultureDto.cs` (CSHARP) | Magnitude: 14.22 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Documentation Blocks (doc: 19), Public / Exported Surface (api: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `src/Jellyfin.Database/Jellyfin.Database.Implementations/Entities/People.cs` (CSHARP) | Magnitude: 20.22 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Documentation Blocks (doc: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 5), Space Indentation (indent_spaces: 4)
- `MediaBrowser.Controller/Entities/IItemByName.cs` (CSHARP) | Magnitude: 22.9 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Documentation Blocks (doc: 3), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `Jellyfin.Api/Auth/UserPermissionPolicy/UserPermissionHandler.cs` (CSHARP) | Magnitude: 19.14 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Documentation Blocks (doc: 8), Imports & Includes (import: 7)
- `Jellyfin.Api/Auth/DefaultAuthorizationPolicy/DefaultAuthorizationHandler.cs` (CSHARP) | Magnitude: 39.4 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 11), Documentation Blocks (doc: 10)
- `Jellyfin.Server/Migrations/PreStartupRoutines/MigrateEncodingOptions.cs` (CSHARP) | Magnitude: 90.18 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Variable Declarations (core_var_decl: 67), Public / Exported Surface (api: 48), PascalCase Names (design_pascal_case: 44)
- `Jellyfin.Api/Auth/FirstTimeSetupPolicy/FirstTimeSetupHandler.cs` (CSHARP) | Magnitude: 22.62 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Documentation Blocks (doc: 8), Branches & Conditionals (branch: 7)
- `MediaBrowser.Model/Dlna/ResolutionNormalizer.cs` (CSHARP) | Magnitude: 55.72 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Variable Declarations (core_var_decl: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/ci-compat.yml` -> Churn: **85.66%** | Cog Load: 3.9185% | Debt: 76.4313%
- `Jellyfin.Server.Implementations/Item/BaseItemRepository.cs` -> Churn: **69.27%** | Cog Load: 61.4556% | Debt: 37.701%
- `MediaBrowser.Controller/Entities/BaseItem.cs` -> Churn: **62.75%** | Cog Load: 25.3049% | Debt: 75.3596%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Emby.Server.Implementations/Dto/DtoService.cs` -> **theguymadmax** (100.0% isolated ownership) | Magnitude: 1320.52
- `MediaBrowser.Providers/Manager/MetadataService.cs` -> **MarcoCoreDuo** (100.0% isolated ownership) | Magnitude: 1211.66
- `Jellyfin.Api/Controllers/ItemsController.cs` -> **Bond_009** (100.0% isolated ownership) | Magnitude: 640.26
- `Jellyfin.Server.Implementations/Users/UserManager.cs` -> **Collin-Swish** (100.0% isolated ownership) | Magnitude: 614.98
- `MediaBrowser.Providers/Manager/ProviderManager.cs` -> **theguymadmax** (100.0% isolated ownership) | Magnitude: 590.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `MediaBrowser.Controller/Entities/BaseItem.cs` -> **Severity: 0.221** (Bridge: 0.0022 * Flux: 99.8961%)
- `Emby.Server.Implementations/Library/LibraryManager.cs` -> **Severity: 0.188** (Bridge: 0.0019 * Flux: 98.6578%)
- `MediaBrowser.Controller/Entities/Folder.cs` -> **Severity: 0.092** (Bridge: 0.0009 * Flux: 98.3467%)
- `MediaBrowser.Providers/Manager/ProviderManager.cs` -> **Severity: 0.082** (Bridge: 0.0009 * Flux: 93.1911%)
- `MediaBrowser.Controller/Entities/TV/Episode.cs` -> **Severity: 0.073** (Bridge: 0.0007 * Flux: 99.3559%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `MediaBrowser.Controller/Entities/BaseItem.cs` -> **Severity: 2.658** (Embedded: 0.0499 * Error Risk: 53.2408%)
- `MediaBrowser.Controller/Entities/InternalItemsQuery.cs` -> **Severity: 2.103** (Embedded: 0.0351 * Error Risk: 60.0038%)
- `MediaBrowser.Controller/Entities/Folder.cs` -> **Severity: 1.958** (Embedded: 0.0386 * Error Risk: 50.6813%)
- `src/Jellyfin.LiveTv/Channels/ChannelManager.cs` -> **Severity: 1.94** (Embedded: 0.0347 * Error Risk: 55.8826%)
- `Emby.Server.Implementations/Library/LibraryManager.cs` -> **Severity: 1.908** (Embedded: 0.0395 * Error Risk: 48.3086%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `MediaBrowser.Controller/Entities/BaseItem.cs` -> **Severity: 1704.182** (Blast Radius: 24.858 * Doc Risk: 68.5567%)
- `Emby.Server.Implementations/Library/LibraryManager.cs` -> **Severity: 832.973** (Blast Radius: 12.231 * Doc Risk: 68.1034%)
- `MediaBrowser.Controller/Entities/Folder.cs` -> **Severity: 546.896** (Blast Radius: 7.93 * Doc Risk: 68.9655%)
- `MediaBrowser.Controller/Entities/TV/Episode.cs` -> **Severity: 450.607** (Blast Radius: 5.026 * Doc Risk: 89.6552%)
- `tests/Jellyfin.Server.Integration.Tests/AuthHelper.cs` -> **Severity: 443.9** (Blast Radius: 4.439 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 443 literal sites + 11 sites through wrappers = 454

- `ThrowConflictingFilters` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `MediaBrowser.Controller/Entities/InternalItemsQuery.cs`
- `ThrowAuthenticationException` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `Jellyfin.Server.Implementations/Users/DefaultAuthenticationProvider.cs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 26499 call pairs -- scoped 21.3%, unique 0.6%, ambiguous 28.2%, external 50.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 26433 | 21.3% | 0.6% | 28.2% | 49.8% |
| html | 56 | 1.8% | 0.0% | 0.0% | 98.2% |
| shell | 10 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1344 source files by call graph, 0 headers by include count, 879 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/Jellyfin.Extensions/GuidExtensions.cs` | 226 | 567 | 988 |
| `src/Jellyfin.Extensions/ReadOnlyListExtension.cs` | 142 (+1 possible) | 278 | 386 |
| `Emby.Server.Implementations/IO/ManagedFileSystem.cs` | 90 (+4 possible) | 163 | 219 |
| `MediaBrowser.Controller/Entities/BaseItem.cs` | 66 (+30 possible) | 111 | 150 |
| `Emby.Server.Implementations/Library/LibraryManager.cs` | 59 (+34 possible) | 146 | 288 |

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
