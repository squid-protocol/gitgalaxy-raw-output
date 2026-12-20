# ARCHITECTURAL_BRIEF: jenkins
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jenkinsci/jenkins` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 11867 analyzed artifact(s), 250404 LOC.
- **Load-bearing artifact:** `core/src/main/java/jenkins/model/Jenkins.java` -- 545 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `core/src/main/java/jenkins/model/Jenkins.java` -- pulls in 317 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `core/src/main/java/jenkins/model/Jenkins.java` at magnitude 2299.84 (structural weight, not risk).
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
| Total Artifacts | 12362 |
| Analyzed Artifacts (Scanned) | 11867 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 495 |
| Total LOC | 250404 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.0% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4142 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1459 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.5219 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 155 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PLAINTEXT | 7511 | 0 | 63.3% |
| JAVA | 1906 | 203283 | 16.1% |
| XML | 1100 | 9 | 9.3% |
| HTML | 1019 | 21493 | 8.6% |
| JAVASCRIPT | 124 | 11233 | 1.0% |
| CSS | 88 | 10925 | 0.7% |
| GROOVY | 64 | 1209 | 0.5% |
| JSON | 29 | 1566 | 0.2% |
| YAML | 9 | 394 | 0.1% |
| MARKDOWN | 7 | 0 | 0.1% |
| SHELL | 4 | 98 | 0.0% |
| BATCH | 3 | 31 | 0.0% |
| RUBY | 1 | 39 | 0.0% |
| C | 1 | 15 | 0.0% |
| PYTHON | 1 | 109 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 7 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 11765 |
| utf-8 | bom | 95 |
| cp1252 | cp1252-fallback | 6 |
| latin-1 | latin-1-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 83%, Declarative / Non-Code 3%, Encapsulated Accessors Files 3%, Large Core Modules (3) 3%, State Mutators Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4347 | 36.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7518 | 63.4% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 495*

**Composition by Extension & Reason:**
- `.svg`: 124x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .idea), 1x Excluded (Embedded Array/Matrix Payload: 1787 commas in 521 LOC)
- `.gif`: 109x Excluded (Explicitly Denied Extension: '.gif')
- `.png`: 69x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 53x Unsupported Format (.undeterminable), 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .idea)
- `.zip`: 33x Excluded (Explicitly Denied Extension: '.zip')
- `.hpi`: 18x Excluded (Binary Format Detected)
- `.hint`: 14x Unsupported Format (.hint)
- `.properties`: 9x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Saturation: Line 8 exceeds 500 chars), 1x Excluded (Saturation: Line 28 exceeds 500 chars)
- `.xml`: 1x Excluded (ignored directory: .idea), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: site)
- `.jpi`: 5x Excluded (Binary Format Detected)
- `.js`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.g4`: 4x Unsupported Format (.g4)
- `.04`: 4x Unsupported Format (.04)
- `.yml`: 1x Excluded (Machine-Generated Source Code Signature: 15 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.config`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 5.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.5 | 21.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 92.6 | 1.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 86.6 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1816 | 624 | 0 | `core/src/main/java/hudson/Functions.java` |
| cleanup | 1569 | 497 | 0 | `core/src/main/java/hudson/FilePath.java` |
| guards | 20847 | 1704 | 3 | `core/src/main/java/hudson/FilePath.java` |
| danger | 11696 | 1380 | 1 | `core/src/main/java/jenkins/model/Jenkins.java` |
| concurrency | 1515 | 373 | 0 | `core/src/main/java/jenkins/model/Jenkins.java` |
| connectivity | 18295 | 1699 | 3 | `core/src/main/java/jenkins/model/Jenkins.java` |
| io | 1183 | 419 | 0 | `core/src/main/java/hudson/FilePath.java` |
| crypto | 0 | 0 | 0 | - |
| ipc | 25 | 9 | 0 | `core/src/main/java/hudson/Proc.java` |
| time | 864 | 170 | 0 | `core/src/test/java/hudson/scheduler/CronTabTest.java` |
| serialization | 31 | 17 | 0 | `core/src/main/java/hudson/console/AnnotatedLargeText.java` |
| regex | 422 | 171 | 0 | `war/src/main/webapp/scripts/hudson-behavior.js` |
| events | 1510 | 356 | 0 | `core/src/main/java/jenkins/model/Jenkins.java` |
| tests | 16716 | 624 | 0 | `core/src/test/java/jenkins/org/apache/commons/validator/routines/InetAddressValidatorTest.java` |
| docs | 8616 | 1542 | 1 | `core/src/main/java/jenkins/model/Jenkins.java` |
| debt | 1289 | 461 | 0 | `test/src/test/java/hudson/model/DirectoryBrowserSupportTest.java` |
| mutation | 41545 | 1942 | 5 | `core/src/main/java/jenkins/model/Jenkins.java` |
| dead_code | 5979 | 1080 | 0 | `test/src/test/java/jenkins/security/stapler/DoActionFilterTest.java` |
| credential | 56 | 27 | 0 | `test/src/test/resources/plugins/warnings-update-center-malformed.json` |
| threat | 12 | 6 | 0 | `core/src/test/java/jenkins/model/IdStrategyTest.java` |
| ml_ai | 189 | 76 | 0 | `core/src/main/java/hudson/slaves/NodeProvisioner.java` |
| ui | 1162 | 251 | 0 | `src/main/scss/pages/_dashboard.scss` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `core/src/main/java/hudson/FilePath.java` (Hits: 26)
- `core/src/test/java/jenkins/util/VirtualFileTest.java` (Hits: 20)
- `core/src/test/java/hudson/FilePathTest.java` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Jenkins.java** (`core/src/main/java/jenkins/model/Jenkins.java`) — 545 inbound connections
2. **Extension.java** (`core/src/main/java/hudson/Extension.java`) — 429 inbound connections
3. **ExtensionList.java** (`core/src/main/java/hudson/ExtensionList.java`) — 240 inbound connections
4. **Util.java** (`core/src/main/java/hudson/Util.java`) — 240 inbound connections
5. **Descriptor.java** (`core/src/main/java/hudson/model/Descriptor.java`) — 192 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Jenkins.java** (`core/src/main/java/jenkins/model/Jenkins.java`) — 317 outbound dependencies
2. **Functions.java** (`core/src/main/java/hudson/Functions.java`) — 167 outbound dependencies
3. **PluginManager.java** (`core/src/main/java/hudson/PluginManager.java`) — 154 outbound dependencies
4. **Run.java** (`core/src/main/java/hudson/model/Run.java`) — 125 outbound dependencies
5. **FilePath.java** (`core/src/main/java/hudson/FilePath.java`) — 118 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createPluginSetupWizard` **(Compute Cores)** (@ `src/main/js/pluginSetupWizardGui.js`) -> Impact: **345.3** | LOC: 1419
  * *Intent:* // Setup the dialog, exported
- `serveFile` **(Many-Argument Workhorses)** (@ `core/src/main/java/hudson/model/DirectoryBrowserSupport.java`) -> Impact: **121.1** | LOC: 217
- `_main` **(Compute Cores)** (@ `cli/src/main/java/hudson/cli/CLI.java`) -> Impact: **103.8** | LOC: 209
- `buildFormTree` **(Compute Cores)** (@ `core/src/main/resources/jenkins/formelementpath/form-element-path.js`) -> Impact: **80.1** | LOC: 188
  * *Intent:* // most of this is copied from hudson-behaviour.js
- `installIfNecessaryFrom` **(Many-Argument Workhorses)** (@ `core/src/main/java/hudson/FilePath.java`) -> Impact: **70.0** | LOC: 104
- `doXml` **(Many-Argument Workhorses)** (@ `core/src/main/java/hudson/model/Api.java`) -> Impact: **68.9** | LOC: 108
  * *Intent:* /** * Exposes the bean as XML. */
- `drawCategoryLabels` **(Many-Argument Workhorses)** (@ `core/src/main/java/hudson/util/NoOverlapCategoryAxis.java`) -> Impact: **66.6** | LOC: 115
- `doUnmarshal` **(Many-Argument Workhorses)** (@ `core/src/main/java/hudson/util/RobustReflectionConverter.java`) -> Impact: **64.2** | LOC: 125
- `buildFormTree` **(Compute Cores)** (@ `war/src/main/webapp/scripts/hudson-behavior.js`) -> Impact: **62.2** | LOC: 169
  * *Intent:* // // structured form submission handling // see https://www.jenkins.io/redirect/developer/structured-form-submission
- `hasMoreTokens` **(I/O & Config Routines)** (@ `cli/src/main/java/hudson/util/QuotedStringTokenizer.java`) -> Impact: **61.0** | LOC: 140
  * *Intent:* /* ------------------------------------------------------------ */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `core/src/main/java/hudson/model` | 170 | 19253.0 | 13.19% | 19.64% |
| `core/src/main/java/hudson` | 50 | 9237.64 | 13.48% | 19.7% |
| `core/src/main/java/hudson/util` | 122 | 7542.18 | 13.14% | 22.6% |
| `test/src/test/java/hudson/model` | 84 | 5964.58 | 11.46% | 0.0% |
| `core/src/main/java/jenkins/model` | 69 | 4358.12 | 7.08% | 24.4% |
| `war/src/main/webapp/scripts` | 9 | 2602.4 | 32.08% | 46.28% |
| `core/src/main/java/hudson/security` | 45 | 2254.82 | 9.71% | 32.32% |
| `core/src/main/java/hudson/slaves` | 33 | 2140.3 | 10.07% | 25.9% |
| `core/src/main/java/hudson/tasks` | 22 | 1905.68 | 17.85% | 4.78% |
| `core/src/main/java/jenkins/security` | 52 | 1873.02 | 8.72% | 16.79% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `core/src/main/java/hudson/PluginStrategy.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/cli/declarative/MethodBinder.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/model/queue/QueueTaskFilter.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/search/SearchItems.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/util/jna/Advapi32.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `war/src/main/webapp/WEB-INF/hudson` -> **100.0%** Exposure
- `cli/src/main/java/hudson/util/QuotedStringTokenizer.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/util/ArgumentListBuilder.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/util/ByteArrayOutputStream2.java` -> **100.0%** Exposure
- `core/src/main/java/hudson/util/ChartUtil.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/src/test/java/jenkins/security/stapler/DoActionFilterTest.java` -> **99** Orphaned Functions | **2** Duplicates
- `core/src/test/java/jenkins/util/VirtualFileTest.java` -> **89** Orphaned Functions | **4** Duplicates
- `test/src/test/java/jenkins/security/stapler/GetterMethodFilterTest.java` -> **81** Orphaned Functions | **4** Duplicates
- `test/src/test/java/hudson/model/DirectoryBrowserSupportTest.java` -> **24** Orphaned Functions | **48** Duplicates
- `test/src/test/java/hudson/model/ViewTest.java` -> **49** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/src/test/java/jenkins/install/SetupWizardTest.java` -> **86.6016%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `25` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `27737` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `core/src/main/java/jenkins/model/Jenkins.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.519)
- **Top Global Matches:** file_cluster_5: 7.519, file_cluster_12: 9.803, file_cluster_7: 10.528
- **Magnitude:** 2299.84 | **LOC:** 5991 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **545** in-repo importer(s); it depends on **317**; blast radius 15.459; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (93.5%), Guard Balance (formerly Safety Score) (68.5%), Complexity Load (formerly Cognitive Load) (19.9%)
- **Documentation Coverage:** 45.8607% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Jenkins` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* /** * If non-null, use existing plugin manager. create a new one. */
  * `loadTasks` **(I/O & Config Routines)** (Impact: 28.6)
  * `getItem` **(Defensive Guards)** (Impact: 24.7)
    * *Intent:* * Gets the item by its path name from the given context * * <p><strong>Path Names:</strong> * If the...
  * `executeReactor` **(Stateful Encapsulated Methods)** (Impact: 20.0)
    * *Intent:* /** * Executes a reactor. * * If non-null, this can be consulted for ignoring some tasks. Only used ...
  * `computeVersion` **(Stateful Encapsulated Methods)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 131 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 1275`, Calls & Signatures With Arguments `args: 437`, Function Declarations `func_start: 400`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 280`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 253`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 404`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 317`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 195`, Documentation Blocks `doc: 286`, Locks & Synchronization `sync_locks: 28`, Immutability (const/readonly/final) `immutability_locks: 105`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.459
  * `Betweenness (structural):` 0.004971 | `Closeness (structural):` 0.071972
  * `Imports (Out-Degree: 194):` com.google.common.annotations.VisibleForTesting, com.google.inject.Inject, com.google.inject.Injector, com.thoughtworks.xstream.XStream, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings...
  * `Imported By (In-Degree: 545):` (Excluded from Brief to save tokens)

### `war/src/main/webapp/scripts/hudson-behavior.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.02)
- **Top Global Matches:** file_cluster_4: 8.02, file_cluster_12: 8.176, file_cluster_15: 9.346
- **Magnitude:** 1796.66 | **LOC:** 2761 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (71.9%), Guard Balance (formerly Safety Score) (70.6%), Concurrency Surface (formerly Concurrency) (66.8%)
- **Documentation Coverage:** 77.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildFormTree` **(Compute Cores)** (Impact: 62.2)
    * *Intent:* // // structured form submission handling // see https://www.jenkins.io/redirect/developer/structure...
  * `registerMinMaxValidator` **(Compute Cores)** (Impact: 47.3)
    * *Intent:* /** * Add a validator for number fields which contains 'min', 'max' attribute */
  * `encode` **(Compute Cores)** (Impact: 33.7)
    * *Intent:* */ // eslint-disable-next-line no-unused-vars
  * `onchange` **(I/O & Config Routines)** (Impact: 31.8)
  * `findFormParent` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* /** * Finds the DOM node of the given DOM node that acts as a parent in the form submission. * * The...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 213 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 16
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 726
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 311`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 122`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 300`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 9`, Async & Concurrency `concurrency: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/main/java/hudson/FilePath.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.873)
- **Top Global Matches:** file_cluster_5: 7.873, file_cluster_12: 8.9, file_cluster_7: 10.687
- **Magnitude:** 1646.5 | **LOC:** 3937 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **123** in-repo importer(s); it depends on **118**; blast radius 3.529; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (67.5%), Connectivity (formerly Api Exposure) (58.9%), Guard Balance (formerly Safety Score) (57.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.4%)
- **Documentation Coverage:** 51.1583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `installIfNecessaryFrom` **(Many-Argument Workhorses)** (Impact: 70.0)
  * `invoke` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `readFromTar` **(Many-Argument Workhorses)** (Impact: 43.3)
    * *Intent:* /** * Reads from a tar stream and stores obtained files to the base dir. * Supports large files &gt;...
  * `normalize` **(Compute Cores)** (Impact: 41.0)
    * *Intent:* /** * {@link File#getParent()} etc cannot handle ".." and "." in the path component very well, * so ...
  * `validateRelativePath` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* * or {@link Jenkins#MANAGE} permission if no such ancestor is found. * * <p>Note that this permissio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 986`, Calls & Signatures With Arguments `args: 298`, Function Declarations `func_start: 293`, Class / Struct Declarations `class_start: 70`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 118`, State Mutation `state_mutation: 163`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 222`, Imports & Includes `import: 118`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Documentation Blocks `doc: 136`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 219`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.529
  * `Betweenness (structural):` 0.000367 | `Closeness (structural):` 0.054239
  * `Imports (Out-Degree: 30):` com.google.common.annotations.VisibleForTesting, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.Launcher.LocalLauncher, hudson.Launcher.RemoteLauncher, hudson.Util.fileToPath, hudson.Util.fixEmpty...
  * `Imported By (In-Degree: 123):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/Functions.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.276)
- **Top Global Matches:** file_cluster_5: 7.276, file_cluster_7: 10.05, file_cluster_12: 10.147
- **Magnitude:** 1377.58 | **LOC:** 2743 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **154** in-repo importer(s); it depends on **167**; blast radius 5.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (97.2%), Guard Balance (formerly Safety Score) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.7%)
- **Documentation Coverage:** 39.4089% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPasswordValue` **(Defensive Guards)** (Impact: 42.0)
    * *Intent:* /** * Used by {@code <f:password/>} so that we send an encrypted value to the client. */
  * `dumpThreadInfo` **(Compute Cores)** (Impact: 34.2)
    * *Intent:* // ThreadInfo.toString() truncates the stack trace by first 8, so needed my own version
  * `doPrintStackTrace` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `getRelativeNameFrom` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /** * Gets the relative name or display name to the given item from the specified group. * * If {@co...
  * `guessIcon` **(Compute Cores)** (Impact: 20.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 285`, Structural Keywords (return/def/void/export) `structural_boundaries: 593`, Calls & Signatures With Arguments `args: 219`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 184`, State Mutation `state_mutation: 104`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 194`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 167`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 114`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.034
  * `Betweenness (structural):` 0.00105 | `Closeness (structural):` 0.056236
  * `Imports (Out-Degree: 92):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.cli.CLICommand, hudson.console.ConsoleAnnotationDescriptor, hudson.console.ConsoleAnnotatorFactory, hudson.init.InitMilestone...
  * `Imported By (In-Degree: 154):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/PluginManager.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.92)
- **Top Global Matches:** file_cluster_5: 6.92, file_cluster_12: 9.342, file_cluster_7: 10.114
- **Magnitude:** 1300.56 | **LOC:** 2698 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **154**; blast radius 2.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Connectivity (formerly Api Exposure) (68.8%), Guard Balance (formerly Safety Score) (67.5%), Complexity Load (formerly Cognitive Load) (40.8%)
- **Documentation Coverage:** 54.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doPluginsSearch` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `install` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `initTasks` **(Stateful Encapsulated Methods)** (Impact: 29.4)
    * *Intent:* /** * Called immediately after the construction. * This is a separate method so that code executed f...
  * `dynamicLoad` **(Many-Argument Workhorses)** (Impact: 29.4)
    * *Intent:* /** * Try the dynamicLoad, removeExisting to attempt to dynamic load disabled plugins */
  * `addDependencies` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* //TODO: Consider refactoring in order to avoid DMI_COLLECTION_OF_URLS
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 387
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 652`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 143`, State Mutation `state_mutation: 195`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 129`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 154`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 75`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 52`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.293
  * `Betweenness (structural):` 0.00038 | `Closeness (structural):` 0.052604
  * `Imports (Out-Degree: 60):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.PluginWrapper.Dependency, hudson.init.InitMilestone, hudson.init.InitMilestone.COMPLETED, hudson.init.InitMilestone.PLUGINS_LISTED...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Queue.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.194)
- **Top Global Matches:** file_cluster_5: 8.194, file_cluster_12: 10.697, file_cluster_7: 11.224
- **Magnitude:** 1236.06 | **LOC:** 3253 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **112** in-repo importer(s); it depends on **115**; blast radius 2.325; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.0%), Connectivity (formerly Api Exposure) (79.6%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 43.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maintain` **(I/O & Config Routines)** (Impact: 57.9)
    * *Intent:* /** * Queue maintenance. * * <p> * Move projects between {@link #waitingList}, {@link #blockedProjec...
  * `makeFlyWeightTaskBuildable` **(Stateful Encapsulated Methods)** (Impact: 29.4)
    * *Intent:* /** * This method checks if the flyweight task can be run on any of the available executors */
  * `scheduleInternal` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* /** * Schedules an execution of a task. * * {@link hudson.model.queue.ScheduleResult.Existing} if th...
  * `getCauseOfBlockage` **(Compute Cores)** (Impact: 17.6)
  * `load` **(Defensive Guards)** (Impact: 17.0)
    * *Intent:* /** * Loads the queue contents that was {@link #save() saved}. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 610`, Calls & Signatures With Arguments `args: 228`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 162`, State Mutation `state_mutation: 108`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 186`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 145`, Locks & Synchronization `sync_locks: 37`, Immutability (const/readonly/final) `immutability_locks: 68`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.325
  * `Betweenness (structural):` 0.000492 | `Closeness (structural):` 0.052211
  * `Imports (Out-Degree: 70):` com.google.common.annotations.VisibleForTesting, com.google.common.cache.Cache, com.google.common.cache.CacheBuilder, com.infradna.tool.bridge_method_injector.WithBridgeMethods, com.thoughtworks.xstream.XStream, com.thoughtworks.xstream.converters.basic.AbstractSingleValueConverter, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull...
  * `Imported By (In-Degree: 112):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/UpdateCenter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.36)
- **Top Global Matches:** file_cluster_5: 7.36, file_cluster_12: 8.636, file_cluster_7: 9.128
- **Magnitude:** 1220.0 | **LOC:** 2956 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **111**; blast radius 0.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Debt Markers (formerly Tech Debt) (90.7%), Connectivity (formerly Api Exposure) (74.8%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 51.4986% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifyChecksums` **(Compute Cores)** (Impact: 44.6)
    * *Intent:* /** * Implements the checksum verification logic with fallback to weaker algorithm for {@link Downlo...
  * `download` **(Many-Argument Workhorses)** (Impact: 32.2)
    * *Intent:* /** * Download a plugin or core upgrade in preparation for installing it * into its final location. ...
  * `doConnectionStatusImpl` **(Stateful Encapsulated Methods)** (Impact: 22.2)
  * `getBadge` **(Type Conversions)** (Impact: 15.2)
  * `verifyChecksums` **(Stateful Encapsulated Methods)** (Impact: 15.1)
    * *Intent:* /** * Compare the provided values and return the appropriate {@link VerificationResult}. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 633`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 147`, State Mutation `state_mutation: 155`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 221`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 111`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 127`, Locks & Synchronization `sync_locks: 26`, Immutability (const/readonly/final) `immutability_locks: 60`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.501
  * `Betweenness (structural):` 6e-05 | `Closeness (structural):` 0.04343
  * `Imports (Out-Degree: 43):` com.google.common.annotations.VisibleForTesting, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.BulkChange, hudson.Extension, hudson.ExtensionPoint, hudson.Functions...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Run.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.724)
- **Top Global Matches:** file_cluster_5: 6.724, file_cluster_12: 8.612, file_cluster_7: 9.333
- **Magnitude:** 1098.66 | **LOC:** 2700 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **174** in-repo importer(s); it depends on **125**; blast radius 2.701; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Connectivity (formerly Api Exposure) (92.6%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (26.9%)
- **Documentation Coverage:** 32.7381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addArtifacts` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `execute` **(Defensive Guards)** (Impact: 18.3)
  * `getBuildStatusSummary` **(Compute Cores)** (Impact: 18.2)
    * *Intent:* /** * Gets an object which represents the single line summary of the status of this build * (especia...
  * `getLog` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* /** * Gets the log of the build as a list of strings (one per log line). * The number of lines retur...
  * `waitForCheckpoint` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 565`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 176`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 108`, State Mutation `state_mutation: 143`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 191`, Imports & Includes `import: 125`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Documentation Blocks `doc: 151`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 65`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.701
  * `Betweenness (structural):` 0.000681 | `Closeness (structural):` 0.048397
  * `Imports (Out-Degree: 83):` com.thoughtworks.xstream.XStream, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.AbortException, hudson.BulkChange, hudson.EnvVars, hudson.Extension...
  * `Imported By (In-Degree: 174):` (Excluded from Brief to save tokens)

### `src/main/js/pluginSetupWizardGui.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.834)
- **Top Global Matches:** file_cluster_4: 7.834, file_cluster_10: 10.848, file_cluster_15: 11.147
- **Magnitude:** 1093.24 | **LOC:** 1455 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.9%), Guard Balance (formerly Safety Score) (61.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPluginSetupWizard` **(Compute Cores)** (Impact: 345.3)
    * *Intent:* // Setup the dialog, exported
  * `setPanel` **(Many-Argument Workhorses)** (Impact: 48.0)
    * *Intent:* // call this to set the panel in the app, this performs some additional things & adds common transit...
  * `showInstallProgress` **(I/O & Config Routines)** (Impact: 46.8)
    * *Intent:* // Define actions
  * `updateStatus` **(I/O & Config Routines)** (Impact: 36.5)
    * *Intent:* // call to the installStatus, update progress bar & plugin details; transition on complete
  * `showInitialSetupWizard` **(I/O & Config Routines)** (Impact: 23.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 108`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 8.4e-05
  * `Imports (Out-Degree: 18):` pluginManager, securityConfig, id, bootstrap-detached, configureInstance.hbs, errorPanel.hbs, firstUserPanel.hbs, incompleteInstallationPanel.hbs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/AbstractProject.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.917)
- **Top Global Matches:** file_cluster_5: 6.917, file_cluster_7: 10.265, file_cluster_12: 10.629
- **Magnitude:** 900.9 | **LOC:** 2164 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **183** in-repo importer(s); it depends on **98**; blast radius 2.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.6%), Connectivity (formerly Api Exposure) (93.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (24.8%)
- **Documentation Coverage:** 43.1507% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `submitImpl` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `_poll` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* /** * {@link #poll(TaskListener)} method without the try/catch block that does listener notification...
  * `poll` **(Defensive Guards)** (Impact: 17.2)
    * *Intent:* /** * Checks if there's any update in SCM, and returns true if any is found. * * <p> * The implement...
  * `isAllSuitableNodesOffline` **(Stateful Encapsulated Methods)** (Impact: 15.4)
    * *Intent:* /** * Returns true if all suitable nodes for the job are offline. * */
  * `checkAndRecord` **(Stateful Encapsulated Methods)** (Impact: 12.8)
    * *Intent:* /** * Helper method for getDownstreamRelationship. * * For each given build, find the build number r...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 433`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 141`, State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 158`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 98`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 99`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.034
  * `Betweenness (structural):` 0.000728 | `Closeness (structural):` 0.053643
  * `Imports (Out-Degree: 82):` com.infradna.tool.bridge_method_injector.WithBridgeMethods, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, hudson.AbortException, hudson.CopyOnWrite, hudson.EnvVars, hudson.ExtensionList, hudson.ExtensionPoint...
  * `Imported By (In-Degree: 183):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/util/ProcessTree.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.006)
- **Top Global Matches:** file_cluster_5: 7.006, file_cluster_12: 7.599, file_cluster_7: 10.002
- **Magnitude:** 825.1 | **LOC:** 2141 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **51**; blast radius 0.331; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.2%), Guard Balance (formerly Safety Score) (57.7%), Complexity Load (formerly Cognitive Load) (33.9%)
- **Documentation Coverage:** 70.3518% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(I/O & Config Routines)** (Impact: 17.5)
  * `AIXProcess` **(I/O & Config Routines)** (Impact: 16.7)
  * `FreeBSD` **(Compute Cores)** (Impact: 16.2)
  * `get` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* /* package */ static volatile Boolean vetoersExist; /** * Gets the {@link ProcessTree} of the curren...
  * `Darwin` **(Defensive Guards)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 109`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 80`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 45`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 81`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.331
  * `Betweenness (structural):` 7.3e-05 | `Closeness (structural):` 0.040912
  * `Imports (Out-Degree: 13):` com.sun.jna.LastErrorException, com.sun.jna.Memory, com.sun.jna.Native, com.sun.jna.NativeLong, com.sun.jna.Pointer.NULL, com.sun.jna.ptr.IntByReference, com.sun.jna.ptr.NativeLongByReference, edu.umd.cs.findbugs.annotations.CheckForNull...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/Util.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.459)
- **Top Global Matches:** file_cluster_5: 7.459, file_cluster_12: 9.312, file_cluster_7: 10.401
- **Magnitude:** 821.54 | **LOC:** 1998 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **240** in-repo importer(s); it depends on **102**; blast radius 10.55; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.5%), Mutation Surface (formerly State Flux) (97.5%), Guard Balance (formerly Safety Score) (47.2%), Complexity Load (formerly Cognitive Load) (30.5%)
- **Documentation Coverage:** 20.197% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMethod` **(Defensive Guards)** (Impact: 40.3)
  * `encode` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `escape` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* /** * Escapes HTML unsafe characters like &lt;, &amp; to the respective character entities. */
  * `getTimeSpanString` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* /** * Returns a human readable text of the time duration, for example "3 minutes 40 seconds". * This...
  * `createDirectories` **(Defensive Guards)** (Impact: 23.1)
    * *Intent:* * * <p>If this method fails, * then it may do so after creating some, but not all, of the parent dir...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 57`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 97`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 102`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 200`, Documentation Blocks `doc: 87`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.55
  * `Betweenness (structural):` 0.00056 | `Closeness (structural):` 0.062653
  * `Imports (Out-Degree: 12):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.CheckReturnValue, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.model.TaskListener, hudson.util.QuotedStringTokenizer, hudson.util.VariableResolver...
  * `Imported By (In-Degree: 240):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Job.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.783)
- **Top Global Matches:** file_cluster_5: 6.783, file_cluster_12: 9.502, file_cluster_7: 9.953
- **Magnitude:** 779.54 | **LOC:** 1732 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **117** in-repo importer(s); it depends on **114**; blast radius 1.557; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Connectivity (formerly Api Exposure) (96.9%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (28.9%)
- **Documentation Coverage:** 44.0329% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBuildStabilityHealthReport` **(I/O & Config Routines)** (Impact: 25.1)
  * `getBuildHealthReports` **(I/O & Config Routines)** (Impact: 18.4)
  * `doRssChangelog` **(Generic / Templated Code)** (Impact: 17.6)
    * *Intent:* /** * RSS feed for changes in this project. * */
  * `onLoad` **(Defensive Guards)** (Impact: 15.9)
  * `onLocationChanged` **(Defensive Guards)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 417`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 96`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 124`, Imports & Includes `import: 114`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 74`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.557
  * `Betweenness (structural):` 0.000642 | `Closeness (structural):` 0.052817
  * `Imports (Out-Degree: 80):` com.infradna.tool.bridge_method_injector.WithBridgeMethods, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.BulkChange, hudson.EnvVars, hudson.Extension, hudson.ExtensionList...
  * `Imported By (In-Degree: 117):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/UpdateSite.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.049)
- **Top Global Matches:** file_cluster_5: 7.049, file_cluster_7: 9.16, file_cluster_12: 9.648
- **Magnitude:** 726.66 | **LOC:** 1768 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **66**; blast radius 0.336; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Connectivity (formerly Api Exposure) (84.3%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (29.8%)
- **Documentation Coverage:** 32.4176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deploy` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* * <p> * This is mainly intended to be called from the UI. The actual installation work happens * asy...
  * `Data` **(Defensive Guards)** (Impact: 26.1)
  * `Plugin` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `getNeededDependencies` **(I/O & Config Routines)** (Impact: 17.4)
    * *Intent:* /** * Returns a list of dependent plugins which need to be installed or upgraded for this plugin to ...
  * `verifySignatureInternal` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * Verifies the signature in the update center data file. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 309`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 109`, State Mutation `state_mutation: 96`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 132`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 106`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 63`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.336
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.038777
  * `Imports (Out-Degree: 23):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.ExtensionList, hudson.PluginManager, hudson.PluginWrapper, hudson.ProxyConfiguration...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Fingerprint.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.924)
- **Top Global Matches:** file_cluster_5: 6.924, file_cluster_12: 8.113, file_cluster_7: 9.541
- **Magnitude:** 716.52 | **LOC:** 1503 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **46**; blast radius 0.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Connectivity (formerly Api Exposure) (75.2%), Guard Balance (formerly Safety Score) (63.3%), Complexity Load (formerly Cognitive Load) (34.2%)
- **Documentation Coverage:** 45.7711% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromString` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* /** * Parses a {@link RangeSet} from a string like "1-3,5,7-9" */
  * `removeAll` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* /** * Updates this range set by removing all the values in the given range set. * */
  * `canDiscoverItem` **(Stateful Encapsulated Methods)** (Impact: 14.8)
    * *Intent:* /** * Checks if the current user can Discover the item. * If yes, it may be displayed as a text in F...
  * `retainAll` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* /** * Updates this range set by the intersection of this range and the given range. * */
  * `trim` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* /** * Trim off references to non-existent builds and jobs, thereby making the fingerprint smaller. *...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 63`, Locks & Synchronization `sync_locks: 19`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.442
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.048397
  * `Imports (Out-Degree: 23):` com.infradna.tool.bridge_method_injector.WithBridgeMethods, com.thoughtworks.xstream.converters.Converter, com.thoughtworks.xstream.converters.MarshallingContext, com.thoughtworks.xstream.converters.UnmarshallingContext, com.thoughtworks.xstream.converters.basic.DateConverter, com.thoughtworks.xstream.converters.collections.CollectionConverter, com.thoughtworks.xstream.io.HierarchicalStreamReader, com.thoughtworks.xstream.io.HierarchicalStreamWriter...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Descriptor.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.48)
- **Top Global Matches:** file_cluster_5: 6.48, file_cluster_7: 9.98, file_cluster_12: 10.196
- **Magnitude:** 603.34 | **LOC:** 1335 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **192** in-repo importer(s); it depends on **74**; blast radius 5.034; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Connectivity (formerly Api Exposure) (85.8%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (47.2%)
- **Documentation Coverage:** 26.8657% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newInstancesFromHeteroList` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* /** */
  * `getStaticHelpUrl` **(Generic / Templated Code)** (Impact: 15.2)
    * *Intent:* /** */
  * `buildFillDependencies` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `getHelpFile` **(Defensive Guards)** (Impact: 13.4)
  * `doHelpImpl` **(Stateful Encapsulated Methods)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 60`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 81`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 63`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.034
  * `Betweenness (structural):` 0.000228 | `Closeness (structural):` 0.056874
  * `Imports (Out-Degree: 22):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.BulkChange, hudson.DescriptorExtensionList, hudson.ExtensionList, hudson.PluginWrapper...
  * `Imported By (In-Degree: 192):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/Computer.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.051)
- **Top Global Matches:** file_cluster_5: 6.051, file_cluster_12: 8.759, file_cluster_7: 9.008
- **Magnitude:** 595.48 | **LOC:** 1802 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **144** in-repo importer(s); it depends on **115**; blast radius 2.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (81.3%), Guard Balance (formerly Safety Score) (68.0%), Complexity Load (formerly Cognitive Load) (15.3%)
- **Documentation Coverage:** 26.1803% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doConfigSubmit` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /** * Accepts the update to the node configuration. */
  * `doConfigDotXml` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* /** * Accepts {@code config.xml} submission, as well as serve it. */
  * `removeExecutor` **(Stateful Encapsulated Methods)** (Impact: 9.5)
    * *Intent:* /** * Called by {@link Executor} to kill excessive executors from this computer. */
  * `doRssLatest` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* /** * Retrieve the RSS feed for the last build for each project executed in this computer. * Only th...
  * `setNumExecutors` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* /** * Calling path, *means protected by Queue.withLock * * Computer.doConfigSubmit -> Computer.repla...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 404`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 132`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 90`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 43`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.579
  * `Betweenness (structural):` 0.00054 | `Closeness (structural):` 0.054526
  * `Imports (Out-Degree: 67):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.Nullable, edu.umd.cs.findbugs.annotations.OverrideMustInvoke, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.EnvVars, hudson.Extension, hudson.Launcher.ProcStarter...
  * `Imported By (In-Degree: 144):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/AbstractBuild.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.848)
- **Top Global Matches:** file_cluster_5: 6.848, file_cluster_7: 10.393, file_cluster_12: 10.548
- **Magnitude:** 584.88 | **LOC:** 1419 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **110** in-repo importer(s); it depends on **69**; blast radius 1.079; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (75.2%), Complexity Load (formerly Cognitive Load) (32.4%)
- **Documentation Coverage:** 39.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 25.3)
  * `reportError` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `createLauncher` **(Stateful Encapsulated Methods)** (Impact: 14.4)
    * *Intent:* /** * Creates a {@link Launcher} that this build will use. This can be overridden by derived types *...
  * `performAllBuildSteps` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /** * Runs all the given build steps, even if one of them fail. * * true for the post build processi...
  * `getUpstreamRelationship` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* /** * Gets the dependency relationship from this build (as the sink) * and that project (as the sour...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 48 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 83`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 60`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.079
  * `Betweenness (structural):` 0.00026 | `Closeness (structural):` 0.044844
  * `Imports (Out-Degree: 56):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, hudson.AbortException, hudson.EnvVars, hudson.FilePath, hudson.Functions, hudson.Launcher, hudson.Util...
  * `Imported By (In-Degree: 110):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/Launcher.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.462)
- **Top Global Matches:** file_cluster_5: 6.462, file_cluster_12: 8.748, file_cluster_7: 9.621
- **Magnitude:** 557.0 | **LOC:** 1500 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **100** in-repo importer(s); it depends on **41**; blast radius 2.344; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (96.3%), Guard Balance (formerly Safety Score) (59.0%), Mutation Surface (formerly State Flux) (54.5%), Debt Markers (formerly Tech Debt) (36.6%)
- **Documentation Coverage:** 50.2058% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printCommandLine` **(Stateful Encapsulated Methods)** (Impact: 16.8)
    * *Intent:* /** * Prints out the command line to the listener so that users know what we are doing. */
  * `call` **(Annotated & Test Methods)** (Impact: 12.9)
  * `launch` **(Defensive Guards)** (Impact: 11.5)
  * `launch` **(Compute Cores)** (Impact: 11.1)
  * `maskedPrintCommandLine` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* /** * Prints out the command line to the listener with some portions masked to prevent sensitive inf...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 294`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 136`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 64`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.344
  * `Betweenness (structural):` 0.000241 | `Closeness (structural):` 0.053004
  * `Imports (Out-Degree: 22):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.Proc.LocalProc, hudson.Proc.ProcWithJenkins23271Patch, hudson.model.Computer, hudson.model.Node, hudson.model.Run...
  * `Imported By (In-Degree: 100):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/PluginWrapper.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.752)
- **Top Global Matches:** file_cluster_5: 6.752, file_cluster_12: 9.114, file_cluster_7: 9.658
- **Magnitude:** 545.96 | **LOC:** 1441 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **59**; blast radius 0.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.3%), Connectivity (formerly Api Exposure) (86.1%), Guard Balance (formerly Safety Score) (66.8%), Complexity Load (formerly Cognitive Load) (18.3%)
- **Documentation Coverage:** 48.5981% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolvePluginDependencies` **(I/O & Config Routines)** (Impact: 26.1)
    * *Intent:* /** * Makes sure that all the dependencies exist, and then accept optional dependencies * as real de...
  * `disable` **(Defensive Guards)** (Impact: 23.5)
    * *Intent:* /** * Disable this plugin using a strategy. */
  * `Dependency` **(Compute Cores)** (Impact: 9.6)
  * `versionDependencyError` **(Stateful Encapsulated Methods)** (Impact: 8.3)
    * *Intent:* /** * Called when there appears to be a core or plugin version which is too old for a stated depende...
  * `getIssueTrackerReportUrl` **(I/O & Config Routines)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 52`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 115`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 75`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.923
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.049078
  * `Imports (Out-Degree: 16):` com.google.common.collect.Sets, edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, hudson.PluginManager.PluginInstanceStore, hudson.PluginWrapper.PluginDisableStatus.ALREADY_DISABLED, hudson.PluginWrapper.PluginDisableStatus.DISABLED, hudson.PluginWrapper.PluginDisableStatus.ERROR_DISABLING, hudson.PluginWrapper.PluginDisableStatus.NOT_DISABLED_DEPENDANTS...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/model/View.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.126)
- **Top Global Matches:** file_cluster_5: 6.126, file_cluster_12: 8.413, file_cluster_7: 9.714
- **Magnitude:** 531.62 | **LOC:** 1286 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **97**; blast radius 1.216; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.1%), Connectivity (formerly Api Exposure) (91.1%), Guard Balance (formerly Safety Score) (60.2%), Complexity Load (formerly Cognitive Load) (22.8%)
- **Documentation Coverage:** 29.2929% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* /** */
  * `doItemCategories` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* /** * An API REST method to get the allowed {$link TopLevelItem}s and its categories. * */
  * `filterQueueItemTest` **(Stateful Encapsulated Methods)** (Impact: 13.6)
  * `isRelevant` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `copy` **(Stateful Encapsulated Methods)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 102`, Imports & Includes `import: 97`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 65`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.216
  * `Betweenness (structural):` 0.000257 | `Closeness (structural):` 0.048955
  * `Imports (Out-Degree: 63):` com.thoughtworks.xstream.converters.ConversionException, com.thoughtworks.xstream.io.StreamException, edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.DescriptorExtensionList, hudson.Extension, hudson.ExtensionPoint, hudson.Functions...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

### `core/src/main/java/hudson/security/HudsonPrivateSecurityRealm.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.689)
- **Top Global Matches:** file_cluster_5: 7.689, file_cluster_12: 8.557, file_cluster_7: 9.348
- **Magnitude:** 486.42 | **LOC:** 1189 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **77**; blast radius 0.248; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.6%), Guard Balance (formerly Safety Score) (63.3%), Connectivity (formerly Api Exposure) (56.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.1%)
- **Documentation Coverage:** 68.0473% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateAccountCreationForm` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* /** * * SignupInfo#errors} containing errors (keyed by field name), if any of the supported fields a...
  * `newInstance` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `doFilter` **(Type Conversions)** (Impact: 12.8)
  * `createAccountWithHashedPassword` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * Creates a new user account by registering a Hashed password with the user. * */
  * `isPasswordHashed` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /** * Returns true if the supplied password starts with a prefix indicating it is already hashed. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 4.2e-05 | `Closeness (structural):` 0.03421
  * `Imports (Out-Degree: 26):` edu.umd.cs.findbugs.annotations.NonNull, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, hudson.Extension, hudson.ExtensionList, hudson.Util, hudson.model.Descriptor, hudson.model.ManagementLink, hudson.model.ModelObject...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `test/src/test/java/hudson/model/QueueTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.798)
- **Top Global Matches:** file_cluster_5: 6.798, file_cluster_12: 7.323, file_cluster_7: 9.029
- **Magnitude:** 475.68 | **LOC:** 1562 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **114**; blast radius 0.091; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.7%), Guard Balance (formerly Safety Score) (51.6%), Complexity Load (formerly Cognitive Load) (20.8%), Concurrency Surface (formerly Concurrency) (13.8%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pendingsConsistenceAfterErrorDuringMaintain` **(Annotated & Test Methods)** (Impact: 11.9)
  * `queueApiOutputShouldBeFilteredByUserPermission` **(I/O & Config Routines)** (Impact: 10.2)
  * `waitUntilWaitingListIsEmpty` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `flyweightTasks` **(Annotated & Test Methods)** (Impact: 6.2)
  * `checkCancelOperationUsingUrl` **(Stateful Encapsulated Methods)** (Impact: 5.9)
    * *Intent:* /** * * Or it uses the newer response codes introduced by JENKINS-21311 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 444`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 103`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 92`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 114`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 9`, Test Assertions `test: 181`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 34`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.091
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000337
  * `Imports (Out-Degree: 50):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, hudson.ExtensionList, hudson.Functions, hudson.Launcher, hudson.XmlFile, hudson.matrix.AxisList, hudson.matrix.MatrixBuild...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `core/src/main/java/jenkins/util/VirtualFile.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.257)
- **Top Global Matches:** file_cluster_5: 6.257, file_cluster_12: 7.586, file_cluster_7: 9.865
- **Magnitude:** 461.74 | **LOC:** 1197 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **48**; blast radius 0.233; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.7%), Connectivity (formerly Api Exposure) (72.0%), Debt Markers (formerly Tech Debt) (61.1%), Guard Balance (formerly Safety Score) (50.5%)
- **Documentation Coverage:** 62.2449% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zip` **(Many-Argument Workhorses)** (Impact: 14.2)
    * *Intent:* * * <p>The default implementation calls other existing methods to list the folders/files, then retri...
  * `isDescendant` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* /** * TODO un-restrict it in a weekly after the patch */
  * `collectFiles` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `isDescendant` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* /** * TODO un-restrict it in a weekly after the patch */
  * `list` **(Generic / Templated Code)** (Impact: 9.7)
    * *Intent:* * Implementations may wish to override this more efficiently. * This method allows the user to speci...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 91`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.040733
  * `Imports (Out-Degree: 12):` edu.umd.cs.findbugs.annotations.CheckForNull, edu.umd.cs.findbugs.annotations.NonNull, hudson.FilePath, hudson.Util, hudson.model.DirectoryBrowserSupport, hudson.remoting.Callable, hudson.remoting.Channel, hudson.remoting.RemoteInputStream...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `test/src/test/java/hudson/model/DirectoryBrowserSupportTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.744)
- **Top Global Matches:** file_cluster_5: 6.744, file_cluster_7: 8.56, file_cluster_12: 8.946
- **Magnitude:** 459.48 | **LOC:** 1538 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **77**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.6%), Complexity Load (formerly Cognitive Load) (15.3%), Connectivity (formerly Api Exposure) (10.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.4%)
- **Documentation Coverage:** 98.8764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `root` **(Annotated & Test Methods)** (Impact: 12.6)
  * `root` **(Annotated & Test Methods)** (Impact: 12.3)
  * `zipDownloadFileLeakMx` **(I/O & Config Routines)** (Impact: 11.8)
  * `symlink_outsideWorkspace_areNotAllowed` **(I/O & Config Routines)** (Impact: 9.0)
  * `symlink_insideWorkspace_areNotAllowedAnymore` **(I/O & Config Routines)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, State Mutation `state_mutation: 66`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 48`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 80`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`, Test Assertions `test: 131`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` com.sun.management.UnixOperatingSystemMXBean, edu.umd.cs.findbugs.annotations.NonNull, hudson.ExtensionList, hudson.FilePath, hudson.Functions, hudson.Launcher, hudson.Util, hudson.model.WindowsUtil.isWindowsSymlinkSupported...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `core/src/main/java/hudson/util/HttpResponses.java` (JAVA) | Magnitude: 51.9 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Decorators, Annotations & Attributes (decorators: 20), Calls & Signatures With Arguments (args: 18)
- `core/src/main/java/hudson/model/FreeStyleBuild.java` (JAVA) | Magnitude: 9.0 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `core/src/main/java/jenkins/model/item_category/Category.java` (JAVA) | Magnitude: 25.22 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 8), Decorators, Annotations & Attributes (decorators: 8)
- `core/src/main/java/jenkins/SlaveToMasterFileCallable.java` (JAVA) | Magnitude: 11.64 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 7), Public / Exported Surface (api: 4)
- `test/src/test/java/jenkins/tasks/SimpleBuildWrapperTest.java` (JAVA) | Magnitude: 121.2 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 160), Imports & Includes (import: 48), Decorators, Annotations & Attributes (decorators: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `core/src/main/resources/jenkins/management/AsynchronousAdministrativeMonitor/log.groovy` (GROOVY) | Magnitude: 15.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Variable Declarations (core_var_decl: 2)
- `core/src/main/resources/lib/form/link/link.js` (JAVASCRIPT) | Magnitude: 0.11 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), State Mutation (state_mutation: 2)
- `core/src/main/java/jenkins/security/ResourceDomainFilter.java` (JAVA) | Magnitude: 16.04 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Space Indentation (indent_spaces: 19), Imports & Includes (import: 13), Calls & Signatures With Arguments (args: 4)
- `src/main/scss/components/_breadcrumbs.scss` (CSS) | Magnitude: 1.14 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Closures & Lambdas (closures: 29), UI Components (ui_framework: 17), Immutability (const/readonly/final) (immutability_locks: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `core/src/main/java/hudson/scm/EditType.java` (JAVA) | Magnitude: 16.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 9), Immutability (const/readonly/final) (immutability_locks: 5)
- `src/main/scss/components/_notifications.scss` (CSS) | Magnitude: 0.44 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Closures & Lambdas (closures: 8), Class / Struct Declarations (class_start: 6), Function Declarations (func_start: 4)
- `src/main/scss/pages/_about.scss` (CSS) | Magnitude: 0.36 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), UI Components (ui_framework: 7), Closures & Lambdas (closures: 6), Class / Struct Declarations (class_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `core/src/test/java/hudson/FilePathTest.java` (JAVA) | Magnitude: 244.1 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 906), Structural Keywords (return/def/void/export) (structural_boundaries: 338), Variable Declarations (core_var_decl: 243), Test Assertions (test: 226)
- `core/src/main/java/jenkins/model/GlobalNodePropertiesConfiguration.java` (JAVA) | Magnitude: 6.58 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 13), Imports & Includes (import: 7), Decorators, Annotations & Attributes (decorators: 3)
- `core/src/main/java/jenkins/agents/WebSocketAgents.java` (JAVA) | Magnitude: 80.36 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Imports & Includes (import: 36), Calls & Signatures With Arguments (args: 26)
- `core/src/main/java/hudson/slaves/CloudRetentionStrategy.java` (JAVA) | Magnitude: 17.88 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 8), Public / Exported Surface (api: 5)
- `test/src/test/java/jenkins/model/NodeListenerTest.java` (JAVA) | Magnitude: 11.58 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Space Indentation (indent_spaces: 31), Imports & Includes (import: 19), Test Assertions (test: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `core/src/main/java/hudson/cli/CliCrumbExclusion.java` (JAVA) | Magnitude: 6.96 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 9), Space Indentation (indent_spaces: 9), Server Response Boundaries (ssr_boundaries: 4)
- `core/src/main/java/jenkins/util/URLClassLoader2.java` (JAVA) | Magnitude: 24.96 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Public / Exported Surface (api: 9), Calls & Signatures With Arguments (args: 8)
- `core/src/main/java/hudson/model/PersistenceRoot.java` (JAVA) | Magnitude: 3.2 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `core/src/main/java/hudson/security/AbstractPasswordBasedSecurityRealm.java` (JAVA) | Magnitude: 45.62 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Defensive Checks (assert/try/guards) (safety: 16), Imports & Includes (import: 15)
- `core/src/main/java/hudson/util/HudsonIsRestarting.java` (JAVA) | Magnitude: 14.28 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 6), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `war/src/main/webapp/help/system-config/systemMessage.html` (HTML) | Magnitude: 13.12 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), File & Network I/O (io: 2), Calls & Signatures With Arguments (args: 1)
- `war/src/main/webapp/help/system-config/systemMessage_it.html` (HTML) | Magnitude: 13.12 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), File & Network I/O (io: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `core/src/main/java/jenkins/I18n.java` (JAVA) | Magnitude: 50.86 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 12), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `core/src/main/java/org/acegisecurity/userdetails/UserDetailsService.java` (JAVA) | Magnitude: 8.56 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 5), Defensive Checks (assert/try/guards) (safety: 5)
- `src/main/js/sortable-drag-drop.js` (JAVASCRIPT) | Magnitude: 39.14 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 7), camelCase Names (design_camel_case: 7)
- `core/src/main/java/hudson/util/ChunkedOutputStream.java` (JAVA) | Magnitude: 55.36 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Public / Exported Surface (api: 12), Documentation Blocks (doc: 12)
- `core/src/main/java/jenkins/security/stapler/StaplerFilteredActionListener.java` (JAVA) | Magnitude: 16.82 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 12), Calls & Signatures With Arguments (args: 5)
- `core/src/main/java/jenkins/org/apache/commons/validator/routines/DomainValidator.java` (JAVA) | Magnitude: 260.38 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1817), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Variable Declarations (core_var_decl: 74), Branches & Conditionals (branch: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `core/src/main/java/hudson/scheduler/BaseParser.java` (JAVA) | Magnitude: 82.02 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 15), Public / Exported Surface (api: 12)
- `core/src/main/java/hudson/tasks/_maven/MavenConsoleAnnotator.java` (JAVA) | Magnitude: 28.64 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 6)
- `core/src/main/java/hudson/console/PlainTextConsoleOutputStream.java` (JAVA) | Magnitude: 18.98 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/main/js/app.js` (JAVASCRIPT) | Magnitude: 15.4 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 10)
- `core/src/main/java/jenkins/util/xstream/CriticalXStreamException.java` (JAVA) | Magnitude: 3.78 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `core/src/main/java/hudson/AbortException.java` (JAVA) | Magnitude: 5.9 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `src/main/scss/components/_index.scss` (CSS) | Magnitude: 0.78 | Delta: **0.261** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/main/scss/form/_select.scss` (CSS) | Magnitude: 0.82 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Closures & Lambdas (closures: 8), UI Components (ui_framework: 3), Class / Struct Declarations (class_start: 2)
- `src/main/js/pages/cloud-set/index.scss` (CSS) | Magnitude: 0.83 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), UI Components (ui_framework: 5), Closures & Lambdas (closures: 3), Class / Struct Declarations (class_start: 2)
- `core/src/main/resources/hudson/PluginWrapper/uninstall.groovy` (GROOVY) | Magnitude: 15.34 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `core/src/main/java/hudson/security/UserMayOrMayNotExistException2.java` (JAVA) | Magnitude: 6.72 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `.github/workflows/label-conflicting-pr.yml` (YAML) | Magnitude: 16.38 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `core/src/main/java/jenkins/model/queue/ItemDeletion.java` (JAVA) | Magnitude: 89.6 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Branches & Conditionals (branch: 29), Imports & Includes (import: 28)
- `core/src/main/java/jenkins/widgets/HistoryPageFilter.java` (JAVA) | Magnitude: 200.46 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Branches & Conditionals (branch: 58), Variable Declarations (core_var_decl: 32)
- `war/src/main/webapp/scripts/hudson-behavior.js` (JAVASCRIPT) | Magnitude: 1796.66 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1892), Structural Keywords (return/def/void/export) (structural_boundaries: 352), Variable Declarations (core_var_decl: 319), Branches & Conditionals (branch: 311)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `core/src/main/java/jenkins/websocket/WebSockets.java` (JAVA) | Magnitude: 54.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Imports & Includes (import: 15), Calls & Signatures With Arguments (args: 12)
- `core/src/test/java/hudson/cli/handlers/ViewOptionHandlerTest.java` (JAVA) | Magnitude: 51.16 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Test Assertions (test: 59), Variable Declarations (core_var_decl: 39)
- `test/src/test/java/lib/layout/StopButtonTest.java` (JAVA) | Magnitude: 41.24 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Imports & Includes (import: 20), Variable Declarations (core_var_decl: 14)
- `test/src/test/java/test/security/realm/InMemorySecurityRealm.java` (JAVA) | Magnitude: 43.12 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)
- `test/src/test/java/hudson/PluginManagerTest.java` (JAVA) | Magnitude: 237.14 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 634), Structural Keywords (return/def/void/export) (structural_boundaries: 248), Test Assertions (test: 112), Variable Declarations (core_var_decl: 110)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/src/test/java/hudson/model/AbstractItemSecurityTest.java` (JAVA) | Magnitude: 8.7 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 15), Variable Declarations (core_var_decl: 9)
- `core/src/main/java/jenkins/DailyCheck.java` (JAVA) | Magnitude: 24.74 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 15), Branches & Conditionals (branch: 7)
- `test/src/test/java/hudson/PluginManagerUtil.java` (JAVA) | Magnitude: 31.06 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Imports & Includes (import: 12), Calls & Signatures With Arguments (args: 10)
- `core/src/main/java/jenkins/security/ImpersonatingUserDetailsService.java` (JAVA) | Magnitude: 14.86 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 7), Public / Exported Surface (api: 4)
- `test/src/test/java/hudson/model/ComputerTest.java` (JAVA) | Magnitude: 65.18 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 128), Variable Declarations (core_var_decl: 70), Test Assertions (test: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `cli/src/main/java/hudson/cli/HexDump.java` (JAVA) | Magnitude: 37.0 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `core/src/main/java/jenkins/model/Jenkins.java` -> **strangelookingnerd** (100.0% isolated ownership) | Magnitude: 2299.84
- `core/src/main/java/hudson/PluginManager.java` -> **strangelookingnerd** (100.0% isolated ownership) | Magnitude: 1300.56
- `core/src/main/java/hudson/model/Queue.java` -> **strangelookingnerd** (100.0% isolated ownership) | Magnitude: 1236.06
- `core/src/main/java/hudson/model/UpdateCenter.java` -> **strangelookingnerd** (100.0% isolated ownership) | Magnitude: 1220.0
- `core/src/main/java/hudson/util/ProcessTree.java` -> **strangelookingnerd** (100.0% isolated ownership) | Magnitude: 825.1

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `core/src/main/java/jenkins/model/Jenkins.java` -> **Severity: 0.465** (Bridge: 0.005 * Flux: 93.5394%)
- `core/src/main/java/hudson/Functions.java` -> **Severity: 0.102** (Bridge: 0.001 * Flux: 97.1796%)
- `core/src/main/java/hudson/model/AbstractProject.java` -> **Severity: 0.071** (Bridge: 0.0007 * Flux: 97.5779%)
- `core/src/main/java/hudson/model/Run.java` -> **Severity: 0.067** (Bridge: 0.0007 * Flux: 99.0929%)
- `core/src/main/java/hudson/model/Job.java` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 99.3408%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `core/src/main/java/jenkins/model/Jenkins.java` -> **Severity: 4.932** (Embedded: 0.072 * Error Risk: 68.5248%)
- `core/src/main/java/hudson/model/Descriptor.java` -> **Severity: 4.504** (Embedded: 0.0569 * Error Risk: 79.1914%)
- `core/src/main/java/hudson/Functions.java` -> **Severity: 4.499** (Embedded: 0.0562 * Error Risk: 80.0%)
- `core/src/main/java/jenkins/util/SystemProperties.java` -> **Severity: 4.39** (Embedded: 0.0582 * Error Risk: 75.4545%)
- `core/src/main/java/hudson/model/AbstractProject.java` -> **Severity: 4.291** (Embedded: 0.0536 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `core/src/main/java/jenkins/YesNoMaybe.java` -> **Severity: 920.0** (Blast Radius: 9.2 * Doc Risk: 100.0%)
- `core/src/main/java/jenkins/model/Jenkins.java` -> **Severity: 708.961** (Blast Radius: 15.459 * Doc Risk: 45.8607%)
- `core/src/main/java/org/acegisecurity/Authentication.java` -> **Severity: 317.937** (Blast Radius: 3.289 * Doc Risk: 96.6667%)
- `core/src/main/java/hudson/Util.java` -> **Severity: 213.078** (Blast Radius: 10.55 * Doc Risk: 20.197%)
- `core/src/main/java/hudson/ExtensionList.java` -> **Severity: 210.707** (Blast Radius: 5.916 * Doc Risk: 35.6164%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 283 literal sites + 19 sites through wrappers = 302
- **`panics_and_aborts`:** 1628 literal sites + 72 sites through wrappers = 1700

- `fileToPath` (function, panics_and_aborts, primitive): 32 call sites in 4 files -- `core/src/main/java/hudson/Util.java`
- `assertPrintThrowable` (function, debug_prints, primitive): 10 call sites in 1 files -- `core/src/test/java/hudson/FunctionsTest.java`
- `check` (function, debug_prints, primitive): 7 call sites in 1 files -- `cli/src/test/java/hudson/util/QuotedStringTokenizerTest.java`
- `error` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `core/src/main/java/hudson/scheduler/BaseParser.java`
- `assertReachableWithoutOk` (function, panics_and_aborts, primitive): 4 call sites in 2 files -- `test/src/test/java/jenkins/security/stapler/StaplerAbstractTest.java`
- `_onModified` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `core/src/main/java/hudson/util/PersistedList.java`
- `checkChannel` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `core/src/main/java/hudson/cli/CLICommand.java`
- `throwVerificationFailure` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `core/src/main/java/hudson/model/UpdateCenter.java`
- `toPath` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `core/src/main/java/hudson/util/AtomicFileWriter.java`
- `_swap` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `core/src/main/java/jenkins/slaves/StandardOutputSwapper.java`
- `asPath` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `core/src/main/java/hudson/util/StreamTaskListener.java`
- `doBuild` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `core/src/main/java/hudson/model/AbstractProject.java`
*(+13 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 76875 call pairs -- scoped 35.0%, unique 0.7%, ambiguous 14.6%, external 49.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 74088 | 35.6% | 0.7% | 15.1% | 48.6% |
| javascript | 2658 | 19.2% | 0.0% | 1.5% | 79.3% |
| groovy | 73 | 1.4% | 1.4% | 20.5% | 76.7% |
| python | 29 | 17.2% | 0.0% | 0.0% | 82.8% |
| shell | 14 | 0.0% | 0.0% | 0.0% | 100.0% |
| ruby | 10 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1979 source files by call graph, 0 headers by include count, 9888 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `core/src/main/java/jenkins/model/Jenkins.java` | 442 (+163 possible) | 1149 | 860 |
| `core/src/main/java/hudson/Util.java` | 197 (+44 possible) | 467 | 482 |
| `core/src/main/java/hudson/model/Project.java` | 101 | 302 | 89 |
| `core/src/main/java/hudson/ExtensionList.java` | 99 (+135 possible) | 173 | 44 |
| `core/src/main/java/hudson/model/AbstractProject.java` | 79 (+67 possible) | 201 | 126 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| edu.umd | 619 | 934 | 0 |
| org.junit | 617 | 2555 | 0 |
| org.jvnet | 573 | 1872 | 0 |
| org.hamcrest | 331 | 1175 | 0 |
| org.jenkinsci | 222 | 235 | 0 |
| org.htmlunit | 200 | 665 | 0 |
| jakarta.servlet | 187 | 433 | 0 |
| net.sf | 174 | 212 | 0 |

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
