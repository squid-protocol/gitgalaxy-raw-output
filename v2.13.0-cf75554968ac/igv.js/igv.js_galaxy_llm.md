# ARCHITECTURAL_BRIEF: igv.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/igvteam/igv.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 692 analyzed artifact(s), 79215 LOC.
- **Load-bearing artifact:** `js/index.js` -- 96 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `js/browser.js` -- pulls in 51 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `js/browser.js` at magnitude 1818.24 (structural weight, not risk).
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
| Total Artifacts | 3377 |
| Analyzed Artifacts (Scanned) | 692 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2685 |
| Total LOC | 79215 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 20.5% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5414 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2157 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4029 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 33 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 364 | 45775 | 52.6% |
| HTML | 207 | 28854 | 29.9% |
| PLAINTEXT | 50 | 0 | 7.2% |
| CSS | 34 | 3204 | 4.9% |
| JSON | 18 | 794 | 2.6% |
| XML | 9 | 0 | 1.3% |
| MARKDOWN | 5 | 0 | 0.7% |
| CSV | 2 | 13 | 0.3% |
| YAML | 1 | 18 | 0.1% |
| SHELL | 1 | 12 | 0.1% |
| TYPESCRIPT | 1 | 545 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 692 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 44%, Large Core Modules (3) 16%, Declarative / Non-Code 15%, Compute Cores Files 9%, State Mutators Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 637 | 92.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 55 | 7.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2685*

**Composition by Extension & Reason:**
- `no_extension`: 2436x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.FusionJuncSpan'), 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.bed`: 28x Excluded (Unsupported Extension: '.bed')
- `.vcf`: 20x Excluded (Unsupported Extension: '.vcf')
- `.bam`: 14x Excluded (Unsupported Extension: '.bam')
- `.gz`: 14x Excluded (Explicitly Denied Extension: '.gz')
- `.bai`: 13x Excluded (Unsupported Extension: '.bai')
- `.git-id`: 10x Excluded (Unsupported Extension: '.git-id')
- `.tbi`: 8x Excluded (Unsupported Extension: '.tbi')
- `.html`: 2x Excluded (Saturation: Line 29 exceeds 500 chars), 1x Excluded (Saturation: Line 30 exceeds 500 chars), 1x Excluded (Saturation: Line 27 exceeds 500 chars)
- `.png`: 7x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 4x Excluded (ignored directory: vendor), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.wig`: 7x Excluded (Unsupported Extension: '.wig')
- `.bedpe`: 7x Excluded (Unsupported Extension: '.bedpe')
- `.gff3`: 7x Excluded (Unsupported Extension: '.gff3')
- `.bedgraph`: 6x Excluded (Unsupported Extension: '.bedgraph')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 27.2 | 7.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.5 | 36.3 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 84.5 | 17.4 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 24.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 41.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 91.2 | 5.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.4 | 12.5 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 90 | 48 | 0 | `js/feature/decode/ucsc.js` |
| cleanup | 106 | 30 | 0 | `js/browser.js` |
| guards | 357 | 141 | 2 | `dev/sessions/sessionTestHarness.html` |
| danger | 432 | 111 | 1 | `dev/dev.html` |
| concurrency | 1825 | 367 | 8 | `js/browser.js` |
| connectivity | 2013 | 489 | 7 | `js/igv.d.ts` |
| io | 818 | 123 | 2 | `dev/dev.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 10 | 3 | 0 | `dev/ucsc/localFile/file-picker.html` |
| time | 30 | 12 | 0 | `dev/misc/interactive-filtering.html` |
| serialization | 39 | 25 | 0 | `dev/ucsc/localFile/trackJS_additions.js` |
| regex | 188 | 61 | 0 | `js/feature/featureParser.js` |
| events | 361 | 124 | 2 | `test/utils/w3XMLHttpRequest.js` |
| tests | 1274 | 70 | 1 | `test/testBaseMods.js` |
| docs | 836 | 385 | 2 | `test/utils/w3XMLHttpRequest.js` |
| debt | 485 | 236 | 2 | `test/testDynseq.js` |
| mutation | 20632 | 566 | 76 | `js/cnvpytor/MeanShiftUtil.js` |
| dead_code | 572 | 106 | 1 | `js/feature/intervalTree.js` |
| credential | 213 | 78 | 1 | `dev/misc/functional-url.html` |
| threat | 16 | 6 | 0 | `test/utils/mockObjects.js` |
| ml_ai | 1 | 1 | 0 | `findLarge.sh` |
| ui | 906 | 238 | 3 | `css/_navbar.scss` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `dev/dev.html` (Hits: 312)
- `examples/index.html` (Hits: 94)
- `test/utils/w3XMLHttpRequest.js` (Hits: 39)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`js/index.js`) — 96 inbound connections
2. **mockObjects.js** (`test/utils/mockObjects.js`) — 59 inbound connections
3. **dom-utils.js** (`js/ui/utils/dom-utils.js`) — 46 inbound connections
4. **igvUtils.js** (`js/util/igvUtils.js`) — 46 inbound connections
5. **_variables.scss** (`css/_variables.scss`) — 28 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **browser.js** (`js/browser.js`) — 51 outbound dependencies
2. **igv.scss** (`css/igv.scss`) — 28 outbound dependencies
3. **trackFactory.js** (`js/trackFactory.js`) — 18 outbound dependencies
4. **index.js** (`js/index.js`) — 15 outbound dependencies
5. **responsiveNavbar.js** (`js/responsiveNavbar.js`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `renderJunction` **(Many-Argument Workhorses)** (@ `js/feature/spliceJunctionTrack.js`) -> Impact: **273.0** | LOC: 221
  * *Intent:* /** * */
- `draw` **(Compute Cores)** (@ `js/bam/alignmentTrack.js`) -> Impact: **176.1** | LOC: 467
- `drawSingleAlignment` **(Many-Argument Workhorses)** (@ `js/bam/alignmentTrack.js`) -> Impact: **171.2** | LOC: 303
- `call_2d` **(Many-Argument Workhorses)** (@ `js/cnvpytor/CombinedCaller.js`) -> Impact: **166.7** | LOC: 336
- `renderAminoAcidSequence` **(Many-Argument Workhorses)** (@ `js/feature/render/renderFeature.js`) -> Impact: **127.0** | LOC: 152
- `createHGVSAnnotation` **(Many-Argument Workhorses)** (@ `js/genome/hgvs.js`) -> Impact: **117.3** | LOC: 141
  * *Intent:* /** * Returns HGVS annotation for the position, for ref and alt bases. If a MANE transcript is available that is * used with coding notation (c.), oth...
- `search` **(Many-Argument Workhorses)** (@ `js/genome/hgvs.js`) -> Impact: **116.1** | LOC: 244
  * *Intent:* /** * Searches for the given HGVS notation in the provided genome. * Returns a SearchResult with the corresponding chromosome and position if found, *...
- `decodeBed` **(Many-Argument Workhorses)** (@ `js/feature/decode/ucsc.js`) -> Impact: **107.8** | LOC: 115
  * *Intent:* /** * Decode the UCSC bed format. Only the first 3 columns (chr, start, end) are required. The remaining columns * must follow standard bed order, but...
- `readAlignments` **(Many-Argument Workhorses)** (@ `js/cram/cramReader.js`) -> Impact: **100.5** | LOC: 210
- `renderFeature` **(Many-Argument Workhorses)** (@ `js/feature/render/renderFeature.js`) -> Impact: **99.8** | LOC: 144
  * *Intent:* /** * */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `js` | 29 | 7620.51 | 57.53% | 7.1% |
| `js/feature` | 26 | 6641.62 | 66.05% | 6.12% |
| `js/bam` | 25 | 5634.92 | 63.58% | 5.99% |
| `js/cnvpytor` | 8 | 3131.76 | 65.48% | 4.84% |
| `js/genome` | 21 | 2562.26 | 53.16% | 2.59% |
| `test` | 62 | 2337.24 | 8.88% | 0.0% |
| `examples` | 36 | 1994.43 | 4.59% | 0.0% |
| `js/bigwig` | 9 | 1635.3 | 73.62% | 2.36% |
| `js/ui` | 20 | 1512.58 | 55.97% | 5.48% |
| `js/variant` | 3 | 1387.18 | 82.6% | 2.87% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `js/ui/igvTable.js` -> **99.9665%** Exposure
- `js/igv.d.ts` -> **97.8757%** Exposure
- `dev/cbio/cbio.js` -> **97.0688%** Exposure
- `js/bam/packedAlignments.js` -> **97.0688%** Exposure
- `js/sample/sampleInfoViewport.js` -> **58.775%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `js/aed/AEDParser.js` -> **100.0%** Exposure
- `js/bam/alignmentContainer.js` -> **100.0%** Exposure
- `js/bam/bamIndex.js` -> **100.0%** Exposure
- `js/bam/bamReaderNonIndexed.js` -> **100.0%** Exposure
- `js/bam/bamSource.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/testDynseq.js` -> **3** Orphaned Functions | **24** Duplicates
- `js/igv.d.ts` -> **22** Orphaned Functions | **0** Duplicates
- `test/testSearch.js` -> **5** Orphaned Functions | **0** Duplicates
- `test/old/testTribble.js` -> **4** Orphaned Functions | **0** Duplicates
- `dev/cbio/cbio.js` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `62` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `318` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `js/browser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.258)
- **Top Global Matches:** file_cluster_4: 7.258, file_cluster_15: 8.738, file_cluster_16: 9.652
- **Magnitude:** 1818.24 | **LOC:** 2683 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **51**; blast radius 9.208; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (74.8%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadSessionObject` **(Compute Cores)** (Impact: 79.0)
    * *Intent:* /** * Note: public API function */
  * `createTrack` **(Compute Cores)** (Impact: 49.2)
    * *Intent:* /** * Create a Track object. */
  * `loadGenome` **(Compute Cores)** (Impact: 38.1)
    * *Intent:* /** * Load a genome, defined by a string ID or a json-like configuration object. This includes a fas...
  * `keyUpHandler` **(Compute Cores)** (Impact: 33.6)
    * *Intent:* /** * Handle keyup event, used for navigating feature tracks with hot keys. This will get bound to t...
  * `_validateAndWarnResources` **(Compute Cores)** (Impact: 30.5)
    * *Intent:* /** * Validate reference genome and warn about problematic resources in the session. * * Reference g...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 181 instances
* *Async & Concurrency (weighted view):* 279
* *State Mutation (weighted view):* 625
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 327`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 263`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.208
  * `Betweenness (structural):` 0.052267 | `Closeness (structural):` 0.120283
  * `Imports (Out-Degree: 50):` index.js, blatTrack.js, canvas2svg.js, embedCss.js, events.js, featureSource.js, genbankParser.js, genome.js...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `js/bam/alignmentTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.436)
- **Top Global Matches:** file_cluster_4: 6.436, file_cluster_6: 10.167, file_cluster_15: 12.024
- **Magnitude:** 1477.56 | **LOC:** 1587 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.895; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%)
- **Documentation Coverage:** 89.5833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 176.1)
  * `drawSingleAlignment` **(Many-Argument Workhorses)** (Impact: 171.2)
  * `drawBlock` **(Many-Argument Workhorses)** (Impact: 79.9)
  * `contextMenuItemList` **(Compute Cores)** (Impact: 77.1)
  * `getAlignmentColor` **(Compute Cores)** (Impact: 56.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 149 instances
* *State Mutation (weighted view):* 511
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 213`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.895
  * `Betweenness (structural):` 0.002135 | `Closeness (structural):` 0.063727
  * `Imports (Out-Degree: 16):` index.js, blatTrack.js, igv-canvas.js, igv-icons.js, trackBase.js, dom-utils.js, colorPalletes.js, getChrColor.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/cnvpytor/MeanShiftUtil.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.764)
- **Top Global Matches:** file_cluster_8: 6.764, file_cluster_6: 13.798, file_cluster_4: 22.209
- **Magnitude:** 1056.44 | **LOC:** 1089 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.074; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.6%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `meanShiftCaller` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `call_mean_shift` **(Compute Cores)** (Impact: 60.6)
  * `cnv_calling` **(Compute Cores)** (Impact: 57.3)
  * `cnvCalling` **(Compute Cores)** (Impact: 57.1)
  * `partition` **(Compute Cores)** (Impact: 55.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 208 instances
* *State Mutation (weighted view):* 659
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 243`, Commented-Out Code `dead_code: 31`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.074
  * `Betweenness (structural):` 0.000669 | `Closeness (structural):` 0.05236
  * `Imports (Out-Degree: 2):` baseCNVpytorVCF.js, t_dist.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/feature/interactionTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.111)
- **Top Global Matches:** file_cluster_6: 6.111, file_cluster_4: 10.263, file_cluster_8: 15.21
- **Magnitude:** 993.98 | **LOC:** 1034 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 1.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.0%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawProportional` **(Compute Cores)** (Impact: 70.4)
  * `drawNested` **(Compute Cores)** (Impact: 55.6)
  * `getWGFeatures` **(Compute Cores)** (Impact: 42.3)
    * *Intent:* /** * Called in the context of FeatureSource (i.e. this == the feature source (a TextFeatureSource) ...
  * `init` **(Compute Cores)** (Impact: 34.3)
  * `popupData` **(Compute Cores)** (Impact: 30.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 144 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 457
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.119
  * `Betweenness (structural):` 0.000645 | `Closeness (structural):` 0.081633
  * `Imports (Out-Degree: 12):` index.js, igv-canvas.js, igv-icons.js, circularViewUtils.js, trackBase.js, dom-utils.js, colorPalletes.js, getChrColor.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `js/canvas2svg.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.414)
- **Top Global Matches:** file_cluster_15: 6.414, file_cluster_11: 7.983, file_cluster_4: 8.062
- **Magnitude:** 896.98 | **LOC:** 1398 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); blast radius 9.023; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%), Connectivity (formerly Api Exposure) (59.4%)
- **Documentation Coverage:** 29.8077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `arcTo` **(Many-Argument Workhorses)** (Impact: 38.6)
    * *Intent:* /** * Adds the arcTo to the current path * */
  * `__applyStyleToCurrentElement` **(Compute Cores)** (Impact: 32.9)
    * *Intent:* /** * Apples the current styles to the current SVG element. On "ctx.fill" or "ctx.stroke" */
  * `arc` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* /** * Arc command! */
  * `drawImage` **(I/O & Config Routines)** (Impact: 26.2)
    * *Intent:* /** * Draws a canvas, image or mock context to this canvas. * Note that all svg dom manipulation use...
  * `constructor` **(I/O & Config Routines)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 458
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 208`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 33`
* *Defense:* Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.023
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.096661
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `js/bam/bamUtils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.526)
- **Top Global Matches:** file_cluster_8: 7.526, file_cluster_3: 17.382, file_cluster_6: 19.384
- **Magnitude:** 873.72 | **LOC:** 700 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 2.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.4%), Complexity Load (formerly Cognitive Load) (68.9%), Connectivity (formerly Api Exposure) (38.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bam_tag2cigar` **(Many-Argument Workhorses)** (Impact: 90.2)
  * `decodeBamRecords` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* /** * * */
  * `decodeSamRecords` **(Many-Argument Workhorses)** (Impact: 61.9)
  * `decodeBamTags` **(Compute Cores)** (Impact: 51.1)
    * *Intent:* /** * Decode bam tags from the supplied UInt8Array * * A [!-~] Printable character * i [-+]?[0-9]+ S...
  * `makeBlocks` **(Many-Argument Workhorses)** (Impact: 33.7)
    * *Intent:* /** * Split the alignment record into blocks as specified in the cigarArray. Each aligned block cont...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 142 instances
* *State Mutation (weighted view):* 453
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.11
  * `Betweenness (structural):` 0.000967 | `Closeness (structural):` 0.046628
  * `Imports (Out-Degree: 4):` index.js, alignmentBlock.js, bamAlignment.js, bamFilter.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `js/variant/variantTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.367)
- **Top Global Matches:** file_cluster_4: 7.367, file_cluster_15: 8.678, file_cluster_11: 9.553
- **Magnitude:** 838.22 | **LOC:** 1031 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 1.196; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 74.7)
  * `postInit` **(I/O & Config Routines)** (Impact: 27.6)
  * `sortSamplesByGenotype` **(Compute Cores)** (Impact: 24.2)
  * `getFeatures` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `getColorForFeature` **(Compute Cores)** (Impact: 21.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 103 instances
* *Async & Concurrency (weighted view):* 79
* *State Mutation (weighted view):* 327
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 121`, Commented-Out Code `dead_code: 27`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.196
  * `Betweenness (structural):` 0.00062 | `Closeness (structural):` 0.081869
  * `Imports (Out-Degree: 13):` index.js, featureSource.js, featureUtils.js, igv-canvas.js, igv-icons.js, circularViewUtils.js, sampleInfo.js, sampleUtils.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `js/cnvpytor/cnvpytorTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.385)
- **Top Global Matches:** file_cluster_4: 6.385, file_cluster_6: 9.967, file_cluster_15: 12.024
- **Magnitude:** 815.78 | **LOC:** 699 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 48.9)
  * `paintAxis` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `postInit` **(I/O & Config Routines)** (Impact: 26.1)
  * `getFeatures` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `recreate_tracks` **(Compute Cores)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 109 instances
* *Async & Concurrency (weighted view):* 132
* *State Mutation (weighted view):* 361
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 143`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.034
  * `Betweenness (structural):` 0.003075 | `Closeness (structural):` 0.081398
  * `Imports (Out-Degree: 7):` featureSource.js, igv-canvas.js, igv-icons.js, trackBase.js, trackClassRegistry.js, HDF5IndexedReader.js, cnvpytorVCF.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/bigwig/bwReader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.727)
- **Top Global Matches:** file_cluster_4: 6.727, file_cluster_6: 8.731, file_cluster_15: 12.932
- **Magnitude:** 811.8 | **LOC:** 744 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 2.914; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 65.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFeatures` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `decodeWigData` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `decodeZoomData` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `loadHeader` **(I/O & Config Routines)** (Impact: 23.5)
    * *Intent:* /** * The BB header consists of * (1) the common header * (2) the zoom headers * (3) autosql * (4) t...
  * `search` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* /** * Search the extended BP tree for the search term, and return any matching features. This only w...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 178
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 112`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 58`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.914
  * `Betweenness (structural):` 0.004104 | `Closeness (structural):` 0.061181
  * `Imports (Out-Degree: 9):` index.js, binary.js, igvUtils.js, ucscUtils.js, bbDecoders.js, bpTree.js, chromTree.js, rpTree.js...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `js/bam/alignmentContainer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.874)
- **Top Global Matches:** file_cluster_4: 6.874, file_cluster_15: 8.369, file_cluster_9: 9.366
- **Magnitude:** 717.94 | **LOC:** 763 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 2.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (72.0%), Guard Balance (formerly Safety Score) (70.8%), Connectivity (formerly Api Exposure) (45.6%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `packAlignmentRows` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `incCounts` **(Compute Cores)** (Impact: 31.6)
  * `getPosCount` **(Compute Cores)** (Impact: 27.3)
  * `getNegCount` **(Compute Cores)** (Impact: 27.3)
  * `sortRows` **(Compute Cores)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 132`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.11
  * `Betweenness (structural):` 0.000937 | `Closeness (structural):` 0.046667
  * `Imports (Out-Degree: 4):` igvUtils.js, bamAlignmentRow.js, baseModificationCounts.js, pairedAlignment.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `dev/misc/interactive-filtering.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.653)
- **Top Global Matches:** file_cluster_15: 6.653, file_cluster_10: 7.94, file_cluster_16: 8.428
- **Magnitude:** 641.32 | **LOC:** 1500 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.809; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateFilterCounts` **(Many-Argument Workhorses)** (Impact: 33.7)
    * *Intent:* /** Get counts for each filter, in each facet */
  * `buildFilter` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* /** * Build a filter function taking an igvFeature as an argument and returning true for "pass" (sho...
  * `initFacets` **(Compute Cores)** (Impact: 25.3)
    * *Intent:* * // For integer or float: numeric values observed for this facet * "filterNumbers": [<Number>], * *...
  * `handleBrushMove` **(Many-Argument Workhorses)** (Impact: 17.9)
    * *Intent:* /** Handle slider move event (i.e., drag or resize) */
  * `getInputStyle` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* /** * Get width and font size for input, to help keep full value glanceable */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 82 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 102`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.809
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` popper.min.js, crossfilter2@1.5.4, d3.js, tippy-bundle.umd.js, favicon.ico
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/trackViewport.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.301)
- **Top Global Matches:** file_cluster_4: 7.301, file_cluster_15: 7.933, file_cluster_11: 9.009
- **Magnitude:** 638.24 | **LOC:** 1100 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 1.561; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (74.9%), Guard Balance (formerly Safety Score) (64.0%)
- **Documentation Coverage:** 85.4839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addViewportClickHandler` **(Compute Cores)** (Impact: 38.5)
  * `checkZoomIn` **(I/O & Config Routines)** (Impact: 21.5)
    * *Intent:* /** * Test to determine if we are zoomed in far enough to see features. Applicable to tracks with vi...
  * `containsRange` **(Compute Cores)** (Impact: 20.0)
  * `renderSVGContext` **(Many-Argument Workhorses)** (Impact: 18.8)
  * `repaint` **(I/O & Config Routines)** (Impact: 15.6)
    * *Intent:* /** * Repaint the canvas using the cached features * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 120`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.561
  * `Betweenness (structural):` 0.00106 | `Closeness (structural):` 0.085321
  * `Imports (Out-Degree: 11):` index.js, canvas2svg.js, genomeUtils.js, sequenceTrack.js, popover.js, dom-utils.js, draggable.js, icons.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `js/feature/render/renderFeature.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.154)
- **Top Global Matches:** file_cluster_3: 11.154, file_cluster_8: 32.409, file_cluster_1: 37.726
- **Magnitude:** 621.18 | **LOC:** 510 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.302; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (74.6%)
- **Documentation Coverage:** 64.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderAminoAcidSequence` **(Many-Argument Workhorses)** (Impact: 127.0)
  * `renderFeature` **(Many-Argument Workhorses)** (Impact: 99.8)
    * *Intent:* /** * */
  * `getAminoAcidLetterWithExonGap` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `renderFeatureLabel` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* /** */
  * `doPaint` **(Many-Argument Workhorses)** (Impact: 47.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 80`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.302
  * `Betweenness (structural):` 0.00069 | `Closeness (structural):` 0.065044
  * `Imports (Out-Degree: 5):` igv-canvas.js, sequenceUtils.js, translationDict.js, exonUtils.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `js/feature/segTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.634)
- **Top Global Matches:** file_cluster_4: 6.634, file_cluster_15: 10.08, file_cluster_9: 10.576
- **Magnitude:** 617.1 | **LOC:** 760 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (87.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.9%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 55.1)
  * `computeRegionScores` **(Compute Cores)** (Impact: 24.6)
  * `filter` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* /** * Filter function for sample keys. Applies multiple filters in pipeline fashion. * Each filter m...
  * `getFeatures` **(Compute Cores)** (Impact: 22.9)
  * `init` **(Compute Cores)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 82 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 104`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.034
  * `Betweenness (structural):` 0.000794 | `Closeness (structural):` 0.081281
  * `Imports (Out-Degree: 11):` index.js, hicColorScale.js, igv-canvas.js, igv-icons.js, sampleInfo.js, sampleUtils.js, trackBase.js, colorPalletes.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/trackView.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.896)
- **Top Global Matches:** file_cluster_15: 7.896, file_cluster_4: 8.052, file_cluster_10: 8.756
- **Magnitude:** 615.18 | **LOC:** 1030 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.965; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateViews` **(I/O & Config Routines)** (Impact: 41.5)
    * *Intent:* /** * Update viewports to reflect current genomic state, possibly loading additional data. * */
  * `addTrackDragMouseHandlers` **(Compute Cores)** (Impact: 30.0)
  * `presentColorPicker` **(Compute Cores)** (Impact: 26.8)
  * `setTrackHeight` **(Compute Cores)** (Impact: 16.0)
  * `createTrackGearPopup` **(Compute Cores)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 107`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.965
  * `Betweenness (structural):` 0.001346 | `Closeness (structural):` 0.08481
  * `Imports (Out-Degree: 13):` index.js, sampleInfoViewport.js, sampleNameViewport.js, menuPopup.js, menuUtils.js, overlayTrackButton.js, dom-utils.js, icons.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/trackBase.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_4: 7.296, file_cluster_6: 8.43, file_cluster_15: 13.859
- **Magnitude:** 608.58 | **LOC:** 721 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **5**; blast radius 8.927; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%), Connectivity (formerly Api Exposure) (71.1%)
- **Documentation Coverage:** 36.7347% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setTrackProperties` **(Compute Cores)** (Impact: 74.7)
    * *Intent:* /** * Set certain track properties, usually from a "track" line. Not all UCSC properties are support...
  * `extractPopupData` **(Compute Cores)** (Impact: 42.1)
    * *Intent:* /** * Default popup text function -- just extracts string and number properties in random order. */
  * `init` **(Compute Cores)** (Impact: 39.7)
    * *Intent:* /** * Initialize track properties from the config object. This method is typically overriden in subc...
  * `getState` **(I/O & Config Routines)** (Impact: 21.5)
    * *Intent:* /** * Used to create session object for bookmarking, sharing. Only simple property values (string, n...
  * `description` **(I/O & Config Routines)** (Impact: 15.9)
    * *Intent:* /** * Default track description -- displayed on click of track label. This can be overriden in the t...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 83 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.927
  * `Betweenness (structural):` 0.004765 | `Closeness (structural):` 0.121054
  * `Imports (Out-Degree: 7):` index.js, featureUtils.js, igv-icons.js, igvUtils.js, sessionResourceValidator.js
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `test/utils/w3XMLHttpRequest.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.868)
- **Top Global Matches:** file_cluster_12: 6.868, file_cluster_7: 7.679, file_cluster_5: 9.521
- **Magnitude:** 585.68 | **LOC:** 1295 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.451; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.0%), Complexity Load (formerly Cognitive Load) (49.5%), Connectivity (formerly Api Exposure) (41.9%)
- **Documentation Coverage:** 76.1468% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 38.7)
    * *Intent:* /** */
  * `dispatchEvent` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* /** */
  * `setRequestHeader` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* /** */
  * `send` **(Callbacks & Closures)** (Impact: 14.5)
    * *Intent:* /** */
  * `getResponseHeader` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 167`, TODO / Stub Markers `planned_debt: 19`
* *Architecture:* File & Network I/O `io: 39`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 71`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.451
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.029873
  * `Imports (Out-Degree: 0):` http, https, perf_hooks
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/feature/featureTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.483)
- **Top Global Matches:** file_cluster_6: 6.483, file_cluster_4: 11.194, file_cluster_8: 14.657
- **Magnitude:** 561.42 | **LOC:** 577 | **CtrlFlow:** 38.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 1.477; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 46.5)
    * *Intent:* * pixelXOffset, * pixelWidth, * pixelHeight, * pixelTop, * bpStart, * bpEnd: bpEnd, * bpPerPixel, * ...
  * `popupData` **(Compute Cores)** (Impact: 46.5)
    * *Intent:* /** * Return "popup data" for feature @ genomic location. Data is an array of key-value pairs */
  * `getColorForFeature` **(Compute Cores)** (Impact: 40.5)
    * *Intent:* /** * Return color for feature. */
  * `init` **(Compute Cores)** (Impact: 39.4)
  * `contextMenuItemList` **(Defensive Guards)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 64 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 86`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.477
  * `Betweenness (structural):` 0.002407 | `Closeness (structural):` 0.082826
  * `Imports (Out-Degree: 12):` index.js, igv-canvas.js, igv-icons.js, trackBase.js, colorPalletes.js, igvUtils.js, sequenceUtils.js, featureSource.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `js/feature/featureParser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.833)
- **Top Global Matches:** file_cluster_3: 6.833, file_cluster_8: 20.614, file_cluster_6: 33.463
- **Magnitude:** 529.06 | **LOC:** 413 | **CtrlFlow:** 39.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.987; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setDecoder` **(Compute Cores)** (Impact: 79.8)
  * `parseHeader` **(Compute Cores)** (Impact: 48.7)
    * *Intent:* /** * Parse metadata from the file. A variety of conventions are in use to supply metadata about fil...
  * `parseFeatures` **(Compute Cores)** (Impact: 36.7)
  * `parseTrackLine` **(Compute Cores)** (Impact: 30.6)
  * `constructor` **(Compute Cores)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 96`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.987
  * `Betweenness (structural):` 0.003748 | `Closeness (structural):` 0.049959
  * `Imports (Out-Degree: 13):` gcnvDecoder.js, decodeShoebox.js, fileFormats.js, bedpe.js, custom.js, decodeError.js, fusionJuncSpan.js, gtexGWAS.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.336)
- **Top Global Matches:** file_cluster_13: 7.336, file_cluster_12: 7.826, file_cluster_10: 7.997
- **Magnitude:** 511.87 | **LOC:** 257 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.7%), Complexity Load (formerly Cognitive Load) (7.4%), Connectivity (formerly Api Exposure) (4.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 94`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.809
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/feature/spliceJunctionTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.056)
- **Top Global Matches:** file_cluster_4: 6.056, file_cluster_15: 10.828, file_cluster_6: 10.897
- **Magnitude:** 511.22 | **LOC:** 407 | **CtrlFlow:** 40.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (93.5%), Complexity Load (formerly Cognitive Load) (86.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderJunction` **(Many-Argument Workhorses)** (Impact: 273.0)
    * *Intent:* /** * */
  * `popupData` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* /** * Return "popup data" for feature @ genomic location. Data is an array of key-value pairs */
  * `draw` **(Compute Cores)** (Impact: 11.9)
  * `postInit` **(I/O & Config Routines)** (Impact: 9.1)
  * `init` **(Compute Cores)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 56`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.034
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.081398
  * `Imports (Out-Degree: 5):` igv-canvas.js, trackBase.js, colorPalletes.js, featureSource.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/genome/hgvs.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_6: 7.967, file_cluster_8: 9.922, file_cluster_4: 15.737
- **Magnitude:** 494.92 | **LOC:** 599 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 1.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.8%), Concurrency Surface (formerly Concurrency) (70.8%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createHGVSAnnotation` **(Many-Argument Workhorses)** (Impact: 117.3)
    * *Intent:* /** * Returns HGVS annotation for the position, for ref and alt bases. If a MANE transcript is avail...
  * `search` **(Many-Argument Workhorses)** (Impact: 116.1)
    * *Intent:* /** * Searches for the given HGVS notation in the provided genome. * Returns a SearchResult with the...
  * `transcriptPositionToGenomicPosition` **(Compute Cores)** (Impact: 24.8)
    * *Intent:* /** * Convert a transcript position (1-based, from transcription start) to genomic position * for no...
  * `getHGVSPosition` **(Defensive Guards)** (Impact: 23.3)
    * *Intent:* /** * Returns genomic HGVS notation: <RefSeqAccession>:g.<position> * Example: NC_000001.11:g.123456...
  * `codingToGenomePosition` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* /** * Translate a 1-based coding position to a 0-based genomic position. Supports HGVS parsing * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 54`, Commented-Out Code `dead_code: 19`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.652
  * `Betweenness (structural):` 0.000294 | `Closeness (structural):` 0.068754
  * `Imports (Out-Degree: 2):` exonUtils.js, searchFeatures.js
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `js/aed/AEDParser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.994)
- **Top Global Matches:** file_cluster_8: 9.994, file_cluster_3: 15.175, file_cluster_6: 22.057
- **Magnitude:** 494.48 | **LOC:** 472 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.987; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.4%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AedFeature` **(Compute Cores)** (Impact: 44.6)
    * *Intent:* /** * AED file feature. * * * Other values are parsed one by one */
  * `parseFeatures` **(Compute Cores)** (Impact: 41.3)
  * `decodeAed` **(Compute Cores)** (Impact: 33.8)
    * *Intent:* /** * Decode the AED file format */
  * `parseHeader` **(Compute Cores)** (Impact: 25.6)
  * `readTokensAed` **(I/O & Config Routines)** (Impact: 19.4)
    * *Intent:* // Double quoted strings can contain newlines in AED // "" is an escape for a ". // Parse all this, ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.987
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049915
  * `Imports (Out-Degree: 1):` index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/feature/wigTrack.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.888)
- **Top Global Matches:** file_cluster_4: 5.888, file_cluster_15: 10.032, file_cluster_11: 11.118
- **Magnitude:** 475.38 | **LOC:** 575 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 1.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.3%), Complexity Load (formerly Cognitive Load) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Compute Cores)** (Impact: 68.1)
  * `getFeatures` **(Many-Argument Workhorses)** (Impact: 35.8)
  * `drawSVGPath` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `init` **(Compute Cores)** (Impact: 24.7)
  * `renderDynSeq` **(Many-Argument Workhorses)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.52
  * `Betweenness (structural):` 0.003334 | `Closeness (structural):` 0.082345
  * `Imports (Out-Degree: 12):` index.js, bwSource.js, igv-canvas.js, igv-icons.js, tdfSource.js, trackBase.js, colorScaleEditor.js, colorScale.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `js/feature/featureFileReader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_4: 7.645, file_cluster_9: 10.88, file_cluster_6: 11.381
- **Magnitude:** 471.48 | **LOC:** 389 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **12**; blast radius 2.517; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `readFeatures` **(Compute Cores)** (Impact: 23.6)
    * *Intent:* /** * Return a promise to load features for the genomic interval */
  * `loadFeaturesWithIndex` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `readHeader` **(Callbacks & Closures)** (Impact: 20.5)
  * `constructor` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 164
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 50`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.517
  * `Betweenness (structural):` 0.010824 | `Closeness (structural):` 0.060141
  * `Imports (Out-Degree: 12):` index.js, AEDParser.js, bgzBlockLoader.js, indexFactory.js, gwasParser.js, qtlParser.js, bgzLineReader.js, igvUtils.js...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `dev/events/custom-track-click.html` (HTML) | Magnitude: 271.41 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 23)
- `dev/misc/tabs.html` (HTML) | Magnitude: 69.74 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 15)
- `dev/interact/svg-ellipse.html` (HTML) | Magnitude: 40.5 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `dev/alignment/groupby.html` (HTML) | Magnitude: 27.74 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `dev/cnvpytor/old/not_indexed.html` (HTML) | Magnitude: 13.16 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Variable Declarations (core_var_decl: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `js/bam/bamReaderNonIndexed.js` (JAVASCRIPT) | Magnitude: 101.64 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 21), State Mutation (state_mutation: 17)
- `js/ui/regionTableBase.js` (JAVASCRIPT) | Magnitude: 120.0 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), State Mutation (state_mutation: 46), Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `js/sample/plinkSampleInformation.js` (JAVASCRIPT) | Magnitude: 38.18 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `js/bam/bamReader.js` (JAVASCRIPT) | Magnitude: 135.1 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 22), Branches & Conditionals (branch: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `dev/igvjs.html` (HTML) | Magnitude: 44.57 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `dev/interact/bedpe-inter.html` (HTML) | Magnitude: 18.52 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `dev/annotation/bigbed.html` (HTML) | Magnitude: 26.9 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6)
- `dev/annotation/searchableGFF.html` (HTML) | Magnitude: 50.41 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 6), Calls & Signatures With Arguments (args: 5)
- `dev/annotation/clinvar.html` (HTML) | Magnitude: 26.86 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `js/util/defaultOptions.js` (JAVASCRIPT) | Magnitude: 15.16 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2)
- `js/util/getChrColor.js` (JAVASCRIPT) | Magnitude: 16.16 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4), Variable Declarations (core_var_decl: 3)
- `examples/variant-custom-draw.html` (HTML) | Magnitude: 55.18 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `js/htsget/htsgetReader.js` (JAVASCRIPT) | Magnitude: 140.46 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Branches & Conditionals (branch: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 22)
- `js/igv-canvas.js` (JAVASCRIPT) | Magnitude: 249.0 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `js/ui/components/segFilterDialog.js` (JAVASCRIPT) | Magnitude: 118.32 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/testEmbed.html` (HTML) | Magnitude: 15.48 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `examples/copyNumber.html` (HTML) | Magnitude: 27.5 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 8)
- `dev/gcnv/gcnv.html` (HTML) | Magnitude: 59.41 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `js/ui/viewportCenterLine.js` (JAVASCRIPT) | Magnitude: 43.96 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `js/feature/decode/ucsc.js` (JAVASCRIPT) | Magnitude: 422.62 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 391), Variable Declarations (core_var_decl: 95), Branches & Conditionals (branch: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `js/util/ucscUtils.js` (JAVASCRIPT) | Magnitude: 33.48 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Branches & Conditionals (branch: 12), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 8)
- `js/bam/indexUtils.js` (JAVASCRIPT) | Magnitude: 50.32 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7)
- `js/htsget/htsgetBamReader.js` (JAVASCRIPT) | Magnitude: 58.86 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 9), Branches & Conditionals (branch: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `js/feature/wigTrack.js` -> Churn: **62.23%** | Cog Load: 82.3261% | Debt: 8.455%
- `js/browser.js` -> Churn: **59.96%** | Cog Load: 74.7546% | Debt: 12.112%
- `js/bam/alignmentTrack.js` -> Churn: **57.88%** | Cog Load: 90.2964% | Debt: 16.0858%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `js/bam/alignmentTrack.js` -> **jrobinso** (100.0% isolated ownership) | Magnitude: 1477.56
- `js/variant/variantTrack.js` -> **jrobinso** (100.0% isolated ownership) | Magnitude: 838.22
- `js/cnvpytor/cnvpytorTrack.js` -> **jrobinso** (100.0% isolated ownership) | Magnitude: 815.78
- `js/bam/alignmentContainer.js` -> **jrobinso** (100.0% isolated ownership) | Magnitude: 717.94
- `js/trackViewport.js` -> **jrobinso** (100.0% isolated ownership) | Magnitude: 638.24

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `js/browser.js` -> **Severity: 5.227** (Bridge: 0.0523 * Flux: 99.9994%)
- `js/trackFactory.js` -> **Severity: 3.32** (Bridge: 0.0337 * Flux: 98.6166%)
- `js/index.js` -> **Severity: 1.279** (Bridge: 0.0791 * Flux: 16.1747%)
- `js/bam/bamTrack.js` -> **Severity: 1.141** (Bridge: 0.0114 * Flux: 99.9905%)
- `js/feature/featureFileReader.js` -> **Severity: 1.082** (Bridge: 0.0108 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `js/index.js` -> **Severity: 9.203** (Embedded: 0.1816 * Error Risk: 50.6849%)
- `js/util/igvUtils.js` -> **Severity: 9.148** (Embedded: 0.1256 * Error Risk: 72.8225%)
- `js/ui/components/alertDialog.js` -> **Severity: 9.045** (Embedded: 0.1136 * Error Risk: 79.6481%)
- `js/trackBase.js` -> **Severity: 8.834** (Embedded: 0.1211 * Error Risk: 72.9743%)
- `js/ui/components/dataRangeDialog.js` -> **Severity: 8.644** (Embedded: 0.1145 * Error Risk: 75.5208%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `js/index.js` -> **Severity: 5960.5** (Blast Radius: 59.605 * Doc Risk: 100.0%)
- `js/ui/utils/dom-utils.js` -> **Severity: 3463.846** (Blast Radius: 37.525 * Doc Risk: 92.3077%)
- `js/util/igvUtils.js` -> **Severity: 1515.13** (Blast Radius: 17.424 * Doc Risk: 86.9565%)
- `test/utils/mockObjects.js` -> **Severity: 1437.1** (Blast Radius: 14.371 * Doc Risk: 100.0%)
- `js/ui/utils/icons.js` -> **Severity: 1195.4** (Blast Radius: 11.954 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 310 literal sites + 4 sites through wrappers = 314

- `getParserFor` (function, debug_prints, primitive): 4 call sites in 1 files -- `js/bigwig/bpTree.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10260 call pairs -- scoped 30.9%, unique 0.0%, ambiguous 21.7%, external 47.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 8770 | 35.2% | 0.0% | 25.4% | 39.4% |
| html | 1489 | 6.0% | 0.0% | 0.0% | 94.0% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 335 source files by call graph, 0 headers by include count, 357 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `js/bam/alignmentContainer.js` | 124 | 289 | 431 |
| `js/ucsc/hub/trackConfigContainer.js` | 86 | 136 | 92 |
| `js/util/lruCache.js` | 77 (+1 possible) | 133 | 494 |
| `js/ui/utils/dom-utils.js` | 45 (+1 possible) | 92 | 99 |
| `js/bam/bamTrack.js` | 44 | 58 | 118 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| chai | 60 | 60 | 0 |
| @rollup/plugin-strip | 2 | 2 | 0 |
| @rollup/plugin-terser | 2 | 2 | 0 |
| @xmldom/xmldom | 1 | 1 | 0 |
| atob | 1 | 1 | 0 |
| btoa | 1 | 1 | 0 |
| fs-extra | 1 | 1 | 0 |
| hic-straw | 1 | 1 | 0 |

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
