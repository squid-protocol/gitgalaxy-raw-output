# ARCHITECTURAL_BRIEF: mediawiki
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/wikimedia/mediawiki.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 9391 analyzed artifact(s), 1149604 LOC.
- **Load-bearing artifact:** `tests/phpunit/MediaWikiIntegrationTestCase.php` -- 739 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `includes/ServiceWiring.php` -- pulls in 302 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `includes/Parser/Parser.php` at magnitude 5439.66 (structural weight, not risk).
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
| Total Artifacts | 12231 |
| Analyzed Artifacts (Scanned) | 9391 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2840 |
| Total LOC | 1149604 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.8% |
| Dominant Lang | PHP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4458 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1244 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.3247 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 341 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PHP | 5409 | 698017 | 57.6% |
| JSON | 2879 | 360436 | 30.7% |
| JAVASCRIPT | 458 | 68843 | 4.9% |
| CSS | 234 | 9661 | 2.5% |
| XML | 121 | 0 | 1.3% |
| SQLITE | 104 | 8054 | 1.1% |
| PLAINTEXT | 57 | 2 | 0.6% |
| POSTGRESQL | 45 | 331 | 0.5% |
| MARKDOWN | 37 | 0 | 0.4% |
| HTML | 37 | 3423 | 0.4% |
| SHELL | 5 | 63 | 0.1% |
| YAML | 3 | 430 | 0.0% |
| MAKEFILE | 1 | 2 | 0.0% |
| PYTHON | 1 | 342 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 9388 |
| unknown | unknown | 2 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 43%, Declarative / Non-Code 12%, Large Core Modules (3) 11%, Interface Declarations Files 8%, Parameter Forwarders Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 9145 | 97.4% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 152 | 1.6% |
| Static: Literature & Documentation | 92 | 1.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2840*

**Composition by Extension & Reason:**
- `.svg`: 1122x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 297x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: dist), 2x Excluded (Static Asset Blob without Intent: 1121 LOC)
- `.js`: 360x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Excluded (ignored directory: dist), 10x Excluded (ignored directory: docs)
- `.css`: 128x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: dist), 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.png`: 80x Excluded (Explicitly Denied Extension: '.png')
- `.php`: 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 21x Excluded (ignored directory: Site), 9x Excluded (ignored directory: Debug)
- `no_extension`: 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 2x Excluded (Unsupported Extension: '.data-parsoid')
- `.cjs`: 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: dist)
- `.md`: 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: docs), 1x Excluded (Machine-Generated Source Code Signature: 56 LOC)
- `.less`: 30x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: dist)
- `.jpg`: 32x Excluded (Explicitly Denied Extension: '.jpg')
- `.mustache`: 22x Excluded (Unsupported Extension: '.mustache')
- `.txt`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 4348 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 18083 LOC)
- `.manual`: 16x Excluded (Unsupported Extension: '.manual')
- `.xsd`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.0 | 30.4 | 48.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 89.5 | 3.4 | 1.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.5 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 6.5 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 13.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 93.2 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 19190 | 2777 | 5 | `includes/ServiceWiring.php` |
| cleanup | 1144 | 518 | 0 | `resources/lib/sinonjs/sinon.js` |
| guards | 38357 | 3403 | 11 | `includes/MainConfigSchema.php` |
| danger | 6031 | 1491 | 1 | `resources/lib/sinonjs/sinon.js` |
| concurrency | 6414 | 637 | 0 | `tests/phpunit/unit/includes/libs/Leximorph/Handler/PluralTest.php` |
| connectivity | 33805 | 4885 | 9 | `includes/MainConfigSchema.php` |
| io | 1115 | 368 | 0 | `tests/uidesign/confirmable.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 52 | 25 | 0 | `tests/phan/TaintCheckAnnotationsTest.php` |
| time | 846 | 271 | 0 | `tests/phpunit/includes/Language/LanguageIntegrationTest.php` |
| serialization | 686 | 321 | 0 | `tests/phpunit/includes/Revision/RevisionStoreDbTest.php` |
| regex | 2370 | 537 | 0 | `resources/lib/sinonjs/sinon.js` |
| events | 538 | 165 | 0 | `resources/lib/qunitjs/qunit.js` |
| tests | 20246 | 1401 | 3 | `tests/phpunit/includes/Auth/AuthManagerTest.php` |
| docs | 46639 | 5621 | 12 | `includes/MainConfigSchema.php` |
| debt | 4025 | 1667 | 1 | `tests/phan/TaintCheckAnnotationsTest.php` |
| mutation | 142627 | 5001 | 34 | `resources/lib/sinonjs/sinon.js` |
| dead_code | 25827 | 3872 | 8 | `includes/HookContainer/HookRunner.php` |
| credential | 730 | 136 | 0 | `includes/Installer/i18n/zh-hans.json` |
| threat | 5241 | 218 | 0 | `languages/i18n/jv-java.json` |
| ml_ai | 251 | 70 | 0 | `includes/Api/ApiUpload.php` |
| ui | 447 | 151 | 0 | `tests/phpunit/includes/Page/ArticleViewTest.php` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/uidesign/confirmable.html` (Hits: 75)
- `includes/Media/GIFMetadataExtractor.php` (Hits: 27)
- `resources/src/mediawiki.special.block/components/BlockLog.vue` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **MediaWikiIntegrationTestCase.php** (`tests/phpunit/MediaWikiIntegrationTestCase.php`) — 739 inbound connections
2. **GlobalFunctions.php** (`includes/GlobalFunctions.php`) — 685 inbound connections
3. **Title.php** (`includes/Title/Title.php`) — 583 inbound connections
4. **MediaWikiServices.php** (`includes/MediaWikiServices.php`) — 485 inbound connections
5. **User.php** (`includes/User/User.php`) — 407 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ServiceWiring.php** (`includes/ServiceWiring.php`) — 302 outbound dependencies
2. **MediaWikiServices.php** (`includes/MediaWikiServices.php`) — 241 outbound dependencies
3. **SpecialPageFactory.php** (`includes/SpecialPage/SpecialPageFactory.php`) — 159 outbound dependencies
4. **sinon.js** (`resources/lib/sinonjs/sinon.js`) — 157 outbound dependencies
5. **EditPage.php** (`includes/EditPage/EditPage.php`) — 104 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `makeFormattedData` **(Many-Argument Workhorses)** (@ `includes/Media/FormatMetadata.php`) -> Impact: **534.7** | LOC: 709
  * *Intent:* /** * Numbers given by Exif user agents are often magical, that is they * should be replaced by a detailed explanation depending on their * value whic...
- `sprintfDate` **(Many-Argument Workhorses)** (@ `includes/Language/Language.php`) -> Impact: **463.8** | LOC: 510
  * *Intent:* * $ts is UTC if $zone is not given. * * @param string $format * @param string $ts 14-character timestamp * YYYYMMDDHHMMSS * 01234567890123 * @param Da...
- `withGlobal` **(Many-Argument Workhorses)** (@ `resources/lib/sinonjs/sinon.js`) -> Impact: **449.0** | LOC: 1710
  * *Intent:* */ /* eslint-enable jsdoc/require-property-description */ /* eslint-disable complexity */ /** * Mocks available features in the specified global names...
- `fuzzysortNew` **(Compute Cores)** (@ `resources/lib/qunitjs/qunit.js`) -> Impact: **341.5** | LOC: 636
- `buildDomTreeArrayFromText` **(Many-Argument Workhorses)** (@ `includes/Parser/Preprocessor_Hash.php`) -> Impact: **287.4** | LOC: 655
  * *Intent:* /** * @param string $text Wikitext * @param int $flags Bit field of Preprocessor::DOM_* flags * @return array JSON-serializable document object model ...
- `UMD` **(Compute Cores)** (@ `resources/lib/qunitjs/qunit.js`) -> Impact: **274.4** | LOC: 727
- `expand` **(Many-Argument Workhorses)** (@ `includes/Parser/CoreMagicVariables.php`) -> Impact: **260.8** | LOC: 242
  * *Intent:* /** * Expand the magic variable given by $index. * @internal * @param Parser $parser * @param string $id The name of the variable, and equivalently, t...
- `convertGrammarKk_cyrl` **(Many-Argument Workhorses)** (@ `includes/Languages/LanguageKk_cyrl.php`) -> Impact: **223.2** | LOC: 238
  * *Intent:* /** * Convert from the nominative form of a noun to some other case * Invoked with {{GRAMMAR:case|word}} * * Cases: genitive, dative, accusative, loca...
- `process` **(Many-Argument Workhorses)** (@ `includes/libs/Leximorph/Handler/Overrides/Grammar/GrammarKk_cyrl.php`) -> Impact: **220.4** | LOC: 252
  * *Intent:* /** * Applies Cyrillic Kazakh-specific grammatical transformations. * * Convert from the nominative form of a noun to some other case * Invoked with {...
- `fakeXMLHttpRequestFor` **(Compute Cores)** (@ `resources/lib/sinonjs/sinon.js`) -> Impact: **216.2** | LOC: 760

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `includes/Api` | 147 | 31320.42 | 40.4% | 74.88% |
| `includes/Specials` | 132 | 19095.72 | 25.42% | 74.03% |
| `maintenance` | 201 | 17757.32 | 35.58% | 28.48% |
| `includes/Parser` | 44 | 17126.95 | 26.6% | 66.92% |
| `includes/Language` | 32 | 10275.59 | 21.59% | 66.22% |
| `languages/messages` | 519 | 10182.28 | 0.0% | 0.05% |
| `tests/phpunit/integration/includes/Json` | 3 | 10024.16 | 3.59% | 0.0% |
| `includes/Page` | 49 | 10005.24 | 20.67% | 48.48% |
| `languages/i18n/datetime` | 578 | 9541.42 | 0.0% | 0.0% |
| `includes/Media` | 38 | 7935.14 | 27.72% | 60.38% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `resources/src/moment/moment-locale-overrides.js` -> **100.0%** Exposure
- `includes/Api/ApiLinkAccount.php` -> **100.0%** Exposure
- `includes/Auth/AbstractPrimaryAuthenticationProvider.php` -> **100.0%** Exposure
- `includes/Auth/AbstractSecondaryAuthenticationProvider.php` -> **100.0%** Exposure
- `includes/Category/CategoriesRdf.php` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `resources/lib/CLDRPluralRuleParser/CLDRPluralRuleParser.js` -> **100.0%** Exposure
- `resources/lib/jquery.i18n/src/languages/fi.js` -> **100.0%** Exposure
- `resources/lib/jquery.i18n/src/languages/ga.js` -> **100.0%** Exposure
- `resources/lib/jquery.i18n/src/languages/la.js` -> **100.0%** Exposure
- `resources/lib/jquery.i18n/src/languages/ml.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `includes/HookContainer/HookRunner.php` -> **540** Orphaned Functions | **0** Duplicates
- `includes/MediaWikiServices.php` -> **244** Orphaned Functions | **0** Duplicates
- `tests/phpunit/includes/Title/TitleTest.php` -> **149** Orphaned Functions | **0** Duplicates
- `includes/libs/Rdbms/Database/DBConnRef.php` -> **135** Orphaned Functions | **0** Duplicates
- `tests/phpunit/includes/Output/OutputPageTest.php` -> **123** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/phpunit/includes/Api/ApiLoginTest.php` -> **93.201%** Exposure
- `tests/phpunit/includes/Auth/TemporaryPasswordPrimaryAuthenticationProviderTest.php` -> **34.68%** Exposure
- `tests/phpunit/includes/Auth/LocalPasswordPrimaryAuthenticationProviderTest.php` -> **17.6514%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `23` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `29018` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `includes/Parser/Parser.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.571)
- **Top Global Matches:** file_cluster_4: 5.571, file_cluster_6: 9.128, file_cluster_12: 12.305
- **Magnitude:** 5439.66 | **LOC:** 6513 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 27.8%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **82**; blast radius 1.534; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.5%), Debt Markers (formerly Tech Debt) (75.0%)
- **Documentation Coverage:** 2.7237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `braceSubstitution` **(Many-Argument Workhorses)** (Impact: 185.8)
    * *Intent:* /** * Return the text of a template, after recursively * replacing any variables or templates within...
  * `finalizeHeadings` **(Many-Argument Workhorses)** (Impact: 116.9)
    * *Intent:* * This function accomplishes several tasks: * 1) Auto-number headings if that option is enabled * 2)...
  * `handleInternalLinks2` **(Many-Argument Workhorses)** (Impact: 115.5)
    * *Intent:* /** * Process [[ ]] wikilinks (RIL) * @param string &$s * @return LinkHolderArray */
  * `makeImageInternal` **(Many-Argument Workhorses)** (Impact: 108.9)
    * *Intent:* /** * Parse image options text and use it to make an image * * @param LinkTarget $link * @param stri...
  * `doQuotes` **(Compute Cores)** (Impact: 82.3)
    * *Intent:* /** * Helper function for handleAllQuotes() * * @param string $text * * @return string * @internal *...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1027 instances
* *State Mutation (weighted view):* 3320
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 727`, Structural Keywords (return/def/void/export) `structural_boundaries: 480`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 1266`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 129`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 193`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.534
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.137974
  * `Imports (Out-Degree: 68):` BadMethodCallException, DateTime, DateTimeZone, DeprecationHelper, Exception, InvalidArgumentException, LogicException, MediaWiki\Category\TrackingCategories...
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `tests/phpunit/integration/includes/Json/key1.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/phpunit/integration/includes/Json/key2.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `includes/Language/Language.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.863)
- **Top Global Matches:** file_cluster_4: 7.863, file_cluster_12: 9.461, file_cluster_15: 11.667
- **Magnitude:** 4570.52 | **LOC:** 5079 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 14.3%
- **Blast Radius:** changing it is visible to **199** in-repo importer(s); it depends on **38**; blast radius 6.301; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Debt Markers (formerly Tech Debt) (85.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (54.0%)
- **Documentation Coverage:** 0.7168% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sprintfDate` **(Many-Argument Workhorses)** (Impact: 463.8)
    * *Intent:* * $ts is UTC if $zone is not given. * * @param string $format * @param string $ts 14-character times...
  * `convertDateFormatToJs` **(Many-Argument Workhorses)** (Impact: 191.2)
    * *Intent:* * Convert a format string as consumed by sprintfDate() to an options array * as used by the client-s...
  * `truncateHtml` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* * Truncate a string of valid HTML to a specified length in bytes, * appending an optional string (e....
  * `tsToHebrew` **(Compute Cores)** (Impact: 55.9)
    * *Intent:* * Converting Gregorian dates to Hebrew dates. * * Based on a JavaScript code by Abu Mami and Yisrael...
  * `formatTimePeriod` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* /** * Formats a time given in seconds into a string representation of that time. * * @param int|floa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 832 instances
* *State Mutation (weighted view):* 2586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 719`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 68`, State Mutation `state_mutation: 922`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 139`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 198`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.301
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.160794
  * `Imports (Out-Degree: 23):` CLDRPluralRuleParser\Evaluator, DateTime, DateTimeImmutable, DateTimeInterface, DateTimeZone, DebugInfoTrait, InvalidArgumentException, Locale...
  * `Imported By (In-Degree: 199):` (Excluded from Brief to save tokens)

### `includes/Output/OutputPage.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.911)
- **Top Global Matches:** file_cluster_12: 6.911, file_cluster_15: 7.039, file_cluster_16: 7.799
- **Magnitude:** 2974.28 | **LOC:** 5226 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **100** in-repo importer(s); it depends on **62**; blast radius 2.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.3%), Guard Balance (formerly Safety Score) (77.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.8%)
- **Documentation Coverage:** 1.5789% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addParserOutputMetadata` **(Compute Cores)** (Impact: 47.1)
    * *Intent:* /** * Add all metadata associated with a ParserOutput object, but without the actual HTML. This * in...
  * `getJSVars` **(I/O & Config Routines)** (Impact: 45.6)
    * *Intent:* * in other words, page-independent/site-wide variables (without state). * These would add a blocking...
  * `output` **(Compute Cores)** (Impact: 45.5)
    * *Intent:* /** * Finally, all the text has been munged and accumulated into * the object, let's actually output...
  * `showPermissionStatus` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* /** * Output a standard permission error page * * @param PermissionStatus $status * @param string|nu...
  * `getHeadLinksArray` **(I/O & Config Routines)** (Impact: 28.6)
    * *Intent:* /** * @return array Array in format "link name or number => 'link html'". */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 494 instances
* *State Mutation (weighted view):* 1705
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 375`, Structural Keywords (return/def/void/export) `structural_boundaries: 498`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 717`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 85`
* *Architecture:* Public / Exported Surface `api: 181`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 272`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.256
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.128125
  * `Imports (Out-Degree: 47):` CSSJanus, DeprecationHelper, Exception, InvalidArgumentException, MediaWiki\Config\Config, MediaWiki\Content\Content, MediaWiki\Content\JavaScriptContent, MediaWiki\Content\TextContent...
  * `Imported By (In-Degree: 100):` (Excluded from Brief to save tokens)

### `includes/EditPage/EditPage.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.627)
- **Top Global Matches:** file_cluster_4: 5.627, file_cluster_6: 8.596, file_cluster_16: 12.113
- **Magnitude:** 2768.44 | **LOC:** 4507 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 63.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **104**; blast radius 0.613; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Guard Balance (formerly Safety Score) (73.2%), Complexity Load (formerly Cognitive Load) (44.5%)
- **Documentation Coverage:** 15.9664% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `internalAttemptSave` **(Many-Argument Workhorses)** (Impact: 140.3)
    * *Intent:* * @param bool $markAsBot True if edit is being made under the bot right * and the bot wishes the edi...
  * `handleStatus` **(Many-Argument Workhorses)** (Impact: 85.5)
    * *Intent:* /** * Handle status, such as after attempt save * * @param EditPageStatus $status * @param array|fal...
  * `importFormDataPosted` **(I/O & Config Routines)** (Impact: 63.8)
  * `generateUndoEditSummary` **(Many-Argument Workhorses)** (Impact: 46.3)
    * *Intent:* /** * When using the "undo" action, generate a default edit summary and save it * to $this->summary ...
  * `edit` **(I/O & Config Routines)** (Impact: 45.5)
    * *Intent:* /** * This is the function that gets called for "action=edit". It * sets up various member variables...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 461 instances
* *State Mutation (weighted view):* 1586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 440`, Structural Keywords (return/def/void/export) `structural_boundaries: 382`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 664`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 104`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 157`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.613
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.085602
  * `Imports (Out-Degree: 93):` BadMethodCallException, DeprecationHelper, MediaWiki\Actions\WatchAction, MediaWiki\Auth\AuthManager, MediaWiki\CommentStore\CommentStore, MediaWiki\CommentStore\CommentStoreComment, MediaWiki\Config\Config, MediaWiki\Content\Content...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `includes/libs/Rdbms/Database/Database.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.8)
- **Top Global Matches:** file_cluster_15: 6.8, file_cluster_16: 7.04, file_cluster_12: 7.695
- **Magnitude:** 2364.82 | **LOC:** 3606 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **19**; blast radius 0.588; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (70.2%), Complexity Load (formerly Cognitive Load) (44.3%)
- **Documentation Coverage:** 1.4793% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sourceStream` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* /** @inheritDoc */
  * `assessConnectionLoss` **(Many-Argument Workhorses)** (Impact: 48.3)
    * *Intent:* * is considered acceptable for DBO_TRX logic. * * If state was lost, but that loss was discovered du...
  * `__construct` **(Defensive Guards)** (Impact: 37.0)
    * *Intent:* /** * @note exceptions for missing libraries/drivers should be thrown in initConnection() * @param a...
  * `attemptQuery` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* * - write callers * - last write time * - affected row count of the last write * - whether writes oc...
  * `handleErroredQuery` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 330 instances
* *Api Near Db Sink:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 82
* *State Mutation (weighted view):* 1115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 455`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 107`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 156`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 254`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.588
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.129459
  * `Imports (Out-Degree: 30):` Exception, InvalidArgumentException, LogicException, Psr\Log\LoggerAwareInterface, Psr\Log\LoggerInterface, Psr\Log\NullLogger, RuntimeException, Stringable...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `tests/Common/Parser/ParserTestRunner.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_4: 6.767, file_cluster_6: 7.351, file_cluster_16: 13.936
- **Magnitude:** 2157.22 | **LOC:** 3281 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 63.6%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **75**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.5%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 20.4301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addParserOutputInfo` **(Many-Argument Workhorses)** (Impact: 119.8)
    * *Intent:* /** * Add information from the parser output to the result string * * @param string &$out The "actua...
  * `processResults` **(Many-Argument Workhorses)** (Impact: 69.6)
    * *Intent:* /** * This processes test results and updates the known failures info for the test * * @param Parser...
  * `runParsoidTest` **(Many-Argument Workhorses)** (Impact: 58.2)
    * *Intent:* * running in 'integrated' mode, and compare the output against the * expected results. * * Prints st...
  * `wt2html` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* /** * Run wt2html on the test * * @param Parsoid $parsoid * @param PageConfig $pageConfig * @param P...
  * `runLegacyTest` **(Defensive Guards)** (Impact: 46.7)
    * *Intent:* /** * Run a given wikitext input through a freshly-constructed instance * of the legacy wiki parser,...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 316 instances
* *Manual Memory Allocation (weighted view):* 61
* *State Mutation (weighted view):* 1134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 325`, Structural Keywords (return/def/void/export) `structural_boundaries: 395`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 502`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 30`, Imports & Includes `import: 75`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Documentation Blocks `doc: 71`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000479
  * `Imports (Out-Degree: 52):` BadMethodCallException, MediaWikiIntegrationTestCase, MediaWiki\Config\ServiceOptions, MediaWiki\Content\WikitextContent, MediaWiki\Context\IContextSource, MediaWiki\Context\RequestContext, MediaWiki\FileRepo\RepoGroup, MediaWiki\HookContainer\HookRunner...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `includes/Linker/Linker.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.323)
- **Top Global Matches:** file_cluster_4: 5.323, file_cluster_12: 9.559, file_cluster_15: 10.241
- **Magnitude:** 2121.92 | **LOC:** 2040 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **26**; blast radius 0.582; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Debt Markers (formerly Tech Debt) (61.3%), Complexity Load (formerly Cognitive Load) (43.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeImageLink` **(Many-Argument Workhorses)** (Impact: 189.8)
    * *Intent:* * link-url URL to link to * link-title LinkTarget object to link to * link-target Value for the targ...
  * `makeThumbLink2` **(Many-Argument Workhorses)** (Impact: 186.6)
    * *Intent:* /** * @param LinkTarget $title * @param File|false $file * @param array $frameParams * @param array ...
  * `makeBrokenImageLinkObj` **(Many-Argument Workhorses)** (Impact: 42.0)
    * *Intent:* /** * Make a "broken" link to an image * * @since 1.16.3 * @param LinkTarget $title * @param string ...
  * `userToolLinkArray` **(Many-Argument Workhorses)** (Impact: 39.8)
    * *Intent:* * @param int $userId User identifier * @param string $userText User name or IP address * @param bool...
  * `normalizeSubpageLink` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* /** * @param LinkTarget|null $contextTitle * @param string $target * @param string &$text * @return ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 367 instances
* *State Mutation (weighted view):* 1152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 418`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 49`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.582
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.111575
  * `Imports (Out-Degree: 22):` MediaWiki\Context\ContextSource, MediaWiki\Context\DerivativeContext, MediaWiki\Context\IContextSource, MediaWiki\Context\RequestContext, MediaWiki\FileRepo\File\File, MediaWiki\HookContainer\HookRunner, MediaWiki\Html\Html, MediaWiki\Html\HtmlHelper...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `includes/Title/Title.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.726)
- **Top Global Matches:** file_cluster_12: 6.726, file_cluster_15: 7.565, file_cluster_16: 7.961
- **Magnitude:** 2092.88 | **LOC:** 3898 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **583** in-repo importer(s); it depends on **49**; blast radius 6.936; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.3%), Guard Balance (formerly Safety Score) (76.0%), Complexity Load (formerly Cognitive Load) (33.8%)
- **Documentation Coverage:** 2.2801% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertByteClassToUnicodeClass` **(Compute Cores)** (Impact: 38.6)
    * *Intent:* /** * Utility method for converting a character sequence from bytes to Unicode. * * Primary usecase ...
  * `getLocalURL` **(Compute Cores)** (Impact: 36.4)
    * *Intent:* * $wgServer is prepended to make an absolute URL. * * @see self::getFullURL to always get an absolut...
  * `getLinksTo` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* /** * Get an array of Title objects linking to this Title * Also stores the IDs in the link cache. *...
  * `getLinksFrom` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* /** * Get an array of Title objects linked from this Title * Also stores the IDs in the link cache. ...
  * `makeName` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* /** * Make a prefixed DB key from a DB key and a namespace index * * @param int $ns Numerical repres...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 351 instances
* *State Mutation (weighted view):* 1145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 498`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 163`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 443`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 147`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 190`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.936
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.173203
  * `Imports (Out-Degree: 39):` InvalidArgumentException, LinkTargetTrait, MediaWiki\Context\RequestContext, MediaWiki\DAO\WikiAwareEntityTrait, MediaWiki\Deferred\AutoCommitUpdate, MediaWiki\Deferred\DeferredUpdates, MediaWiki\Deferred\LinksUpdate\CategoryLinksTable, MediaWiki\Deferred\LinksUpdate\ImageLinksTable...
  * `Imported By (In-Degree: 583):` (Excluded from Brief to save tokens)

### `includes/Revision/RevisionStore.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.202)
- **Top Global Matches:** file_cluster_4: 5.202, file_cluster_16: 8.359, file_cluster_15: 8.785
- **Magnitude:** 2063.92 | **LOC:** 3443 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **57**; blast radius 0.433; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.9%), Debt Markers (formerly Tech Debt) (60.1%), Complexity Load (formerly Cognitive Load) (41.7%)
- **Documentation Coverage:** 5.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newRevisionsFromBatch` **(Many-Argument Workhorses)** (Impact: 87.8)
    * *Intent:* * always be loaded. * 'content' - whether the actual content of the slots should be * preloaded. * '...
  * `newRevisionFromRowAndSlots` **(Many-Argument Workhorses)** (Impact: 69.0)
    * *Intent:* * @param stdClass $row A database row generated from a query based on RevisionSelectQueryBuilder * @...
  * `getSlotRowsForBatch` **(Many-Argument Workhorses)** (Impact: 46.9)
    * *Intent:* * all slots are fetched * 'blobs' - whether the serialized content of each slot should be loaded. * ...
  * `newRevisionFromArchiveRowAndSlots` **(Many-Argument Workhorses)** (Impact: 44.5)
    * *Intent:* * @param stdClass $row * @param null|stdClass[]|RevisionSlots $slots * - Database rows generated fro...
  * `getRevisionIdsBetween` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* * @param string|array $options Single option, or an array of options: * RevisionStore::INCLUDE_OLD I...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 307 instances
* *State Mutation (weighted view):* 1002
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 388`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 91`, Documentation Blocks `doc: 75`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.433
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.13439
  * `Imports (Out-Degree: 54):` InvalidArgumentException, LegacyArticleIdAccess, LogicException, MediaWiki\CommentStore\CommentStore, MediaWiki\CommentStore\CommentStoreComment, MediaWiki\Content\Content, MediaWiki\Content\FallbackContent, MediaWiki\Content\IContentHandlerFactory...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `includes/Parser/ParserOutput.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.716)
- **Top Global Matches:** file_cluster_15: 7.716, file_cluster_4: 8.067, file_cluster_16: 8.375
- **Magnitude:** 1897.44 | **LOC:** 3448 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **159** in-repo importer(s); it depends on **24**; blast radius 2.588; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.6%), Connectivity (formerly Api Exposure) (49.1%)
- **Documentation Coverage:** 5.3872% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initFromJson` **(Defensive Guards)** (Impact: 109.8)
    * *Intent:* /** * Initialize member fields from an array returned by jsonSerialize(). * @param array $jsonData *...
  * `getLinkList` **(Many-Argument Workhorses)** (Impact: 94.2)
    * *Intent:* * the metadata. * * Each element of the returned array has a LinkTarget as the 'link' * property. Lo...
  * `collectMetadata` **(Compute Cores)** (Impact: 71.2)
    * *Intent:* /** * Adds the metadata collected in this ParserOutput to the supplied * ContentMetadataCollector. T...
  * `mergeMapStrategy` **(Stateful Encapsulated Methods)** (Impact: 33.5)
  * `mergeInternalMetaDataFrom` **(Compute Cores)** (Impact: 27.4)
    * *Intent:* /** * Merges internal metadata such as flags, accessed options, and profiling info * from $source in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 843
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 358`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 155`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 331`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 144`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 188`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.588
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.13018
  * `Imports (Out-Degree: 17):` ContentMetadataCollectorCompat, InvalidArgumentException, LogicException, MediaWiki\DAO\WikiAwareEntity, MediaWiki\Edit\ParsoidRenderID, MediaWiki\Json\JsonDeserializable, MediaWiki\MainConfigNames, MediaWiki\MediaWikiServices...
  * `Imported By (In-Degree: 159):` (Excluded from Brief to save tokens)

### `includes/libs/Rdbms/Platform/SQLPlatform.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.412)
- **Top Global Matches:** file_cluster_12: 7.412, file_cluster_4: 8.716, file_cluster_15: 9.966
- **Magnitude:** 1855.16 | **LOC:** 2144 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **18**; blast radius 0.564; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.1%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 2.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selectSQLText` **(Many-Argument Workhorses)** (Impact: 136.8)
    * *Intent:* /** @inheritDoc */
  * `makeList` **(Many-Argument Workhorses)** (Impact: 101.1)
    * *Intent:* /** @inheritDoc */
  * `tableNamesWithIndexClauseOrJOIN` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* /** * Get the aliased table name clause for a FROM clause * which might have a JOIN and/or USE INDEX...
  * `assertValidUpsertSetArray` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /** * @param array $set Combined column/literal assignment map and SQL assignment list * @param stri...
  * `buildSuperlative` **(Stateful Encapsulated Methods)** (Impact: 25.3)
    * *Intent:* /** * Build a superlative function statement comparing columns/values * * Integer and float values i...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 275 instances
* *Manual Memory Allocation (weighted view):* 64
* *State Mutation (weighted view):* 851
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 301`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 76`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 100`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.564
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.099104
  * `Imports (Out-Degree: 11):` InvalidArgumentException, Psr\Log\LoggerInterface, Psr\Log\NullLogger, RuntimeException, Throwable, Wikimedia\Assert\Assert, Wikimedia\Rdbms\DBLanguageError, Wikimedia\Rdbms\DatabaseDomain...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `includes/HookContainer/HookRunner.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.779)
- **Top Global Matches:** file_cluster_15: 7.779, file_cluster_11: 9.231, file_cluster_16: 9.442
- **Magnitude:** 1854.36 | **LOC:** 5264 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 30.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.049; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.3%), Guard Balance (formerly Safety Score) (48.8%), Connectivity (formerly Api Exposure) (14.7%)
- **Documentation Coverage:** 0.1852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onBeforeParserFetchTemplateRevisionRecord` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* /** @inheritDoc */
  * `onAuthenticationAttemptThrottled` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* /** @inheritDoc */
  * `onUserRequirementsCondition` **(Many-Argument Workhorses)** (Impact: 5.3)
    * *Intent:* /** @inheritDoc */
  * `onOutputPageRenderCategoryLink` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* /** @inheritDoc */
  * `onAuthManagerVerifyAuthentication` **(Parameter Forwarders)** (Impact: 5.0)
    * *Intent:* /** @inheritDoc */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 1073`, Calls & Signatures With Arguments `args: 540`, Function Declarations `func_start: 540`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 540`
* *Architecture:* Public / Exported Surface `api: 540`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 540`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` MediaWiki\Auth\AuthManager, MediaWiki\Auth\AuthenticationResponse, MediaWiki\Content\ContentHandler, MediaWiki\Content\JsonContent, MediaWiki\Context\IContextSource, MediaWiki\FileRepo\File\File, MediaWiki\Linker\LinkRenderer, MediaWiki\Linker\LinkTarget...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `includes/FileRepo/File/LocalFile.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.421)
- **Top Global Matches:** file_cluster_4: 5.421, file_cluster_12: 8.728, file_cluster_16: 8.812
- **Magnitude:** 1846.66 | **LOC:** 2809 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **45**; blast radius 0.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.5%), Debt Markers (formerly Tech Debt) (51.8%), Complexity Load (formerly Cognitive Load) (33.3%)
- **Documentation Coverage:** 2.2901% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recordUpload3` **(Many-Argument Workhorses)** (Impact: 123.6)
    * *Intent:* * @since 1.35 * @stable to override * @param string $oldver * @param string $comment * @param string...
  * `upload` **(Many-Argument Workhorses)** (Impact: 67.1)
    * *Intent:* * @param array|false $props File properties, if known. This can be used to * reduce the upload time ...
  * `publishTo` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* * object with the archive name in the "value" member on success. * * The archive name should be pass...
  * `getHistory` **(Many-Argument Workhorses)** (Impact: 25.1)
    * *Intent:* /** purgeDescription inherited */ /** purgeEverything inherited */ /** * @stable to override * @para...
  * `maybeUpgradeRow` **(I/O & Config Routines)** (Impact: 22.4)
    * *Intent:* /** * Upgrade a row if it needs it * @internal */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 333 instances
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 1080
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 251`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 414`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 56`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 158`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.251
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.092565
  * `Imports (Out-Degree: 47):` InvalidArgumentException, MediaWiki\Content\ContentHandler, MediaWiki\Context\RequestContext, MediaWiki\Deferred\AutoCommitUpdate, MediaWiki\Deferred\DeferredUpdates, MediaWiki\Deferred\LinksUpdate\LinksUpdate, MediaWiki\Deferred\SiteStatsUpdate, MediaWiki\FileRepo\FileBackendDBRepoWrapper...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `includes/Skin/Skin.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.916)
- **Top Global Matches:** file_cluster_4: 4.916, file_cluster_16: 9.91, file_cluster_15: 10.129
- **Magnitude:** 1840.3 | **LOC:** 2584 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **79** in-repo importer(s); it depends on **31**; blast radius 1.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Debt Markers (formerly Tech Debt) (77.1%), Complexity Load (formerly Cognitive Load) (34.4%)
- **Documentation Coverage:** 1.7857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildNavUrls` **(I/O & Config Routines)** (Impact: 47.8)
    * *Intent:* /** * Build array of common navigation links. * Assumes thispage property has been set before execut...
  * `makeToolbox` **(Defensive Guards)** (Impact: 30.2)
    * *Intent:* /** * Create an array of common toolbox items from the data in the quicktemplate * stored by SkinTem...
  * `getDefaultModules` **(I/O & Config Routines)** (Impact: 26.9)
    * *Intent:* /** * Defines the ResourceLoader modules that should be added to the skin * It is recommended that s...
  * `createSidebarItem` **(Many-Argument Workhorses)** (Impact: 25.4)
    * *Intent:* /** * Generates an array item for the sidebar * @param string $target Target link in the form of an ...
  * `addToSidebarPlain` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* /** * Add content from plain text * @since 1.17 * @param array &$bar * @param string $text * @return...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 380 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 1225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 465`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 80`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.532
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.127321
  * `Imports (Out-Degree: 31):` MediaWiki\Context\ContextSource, MediaWiki\HookContainer\ProtectedHookAccessorTrait, MediaWiki\Html\Html, MediaWiki\Language\Language, MediaWiki\Language\LanguageCode, MediaWiki\MainConfigNames, MediaWiki\MediaWikiServices, MediaWiki\Output\OutputPage...
  * `Imported By (In-Degree: 79):` (Excluded from Brief to save tokens)

### `tests/phpunit/includes/Auth/AuthManagerTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.022)
- **Top Global Matches:** file_cluster_4: 7.022, file_cluster_16: 10.051, file_cluster_11: 10.429
- **Magnitude:** 1837.28 | **LOC:** 4607 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 28.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **82**; blast radius 0.049; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (54.0%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (26.6%), Connectivity (formerly Api Exposure) (6.2%)
- **Documentation Coverage:** 61.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testAuthentication` **(Many-Argument Workhorses)** (Impact: 96.7)
    * *Intent:* /** * @dataProvider provideAuthentication */
  * `testAccountCreation` **(Many-Argument Workhorses)** (Impact: 95.3)
    * *Intent:* /** * @dataProvider provideAccountCreation */
  * `testAccountLink` **(Many-Argument Workhorses)** (Impact: 54.8)
    * *Intent:* /** * @dataProvider provideAccountLink */
  * `initializeManager` **(Defensive Guards)** (Impact: 40.7)
    * *Intent:* /** * Initialize $this->manager * @param bool $regen Force a call to $this->initializeConfig() */
  * `testGetAuthenticationRequests` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* /** * @dataProvider provideGetAuthenticationRequests * @param string $action * @param array $expect ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 186 instances
* *Async & Concurrency (weighted view):* 8
* *Manual Memory Allocation (weighted view):* 72
* *State Mutation (weighted view):* 1065
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 495`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 693`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 34`, Test Assertions `test: 389`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 64):` Closure, DomainException, DummySessionProvider, Exception, InvalidArgumentException, LogicException, MediaWikiIntegrationTestCase, MediaWiki\Auth\AbstractPreAuthenticationProvider...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `includes/Auth/AuthManager.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.025)
- **Top Global Matches:** file_cluster_6: 6.025, file_cluster_4: 7.692, file_cluster_16: 15.461
- **Magnitude:** 1804.16 | **LOC:** 3021 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **51**; blast radius 0.63; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (52.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.5%)
- **Documentation Coverage:** 10.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `autoCreateUser` **(Many-Argument Workhorses)** (Impact: 128.2)
    * *Intent:* * - the ID of a PrimaryAuthenticationProvider, * - one of the self::AUTOCREATE_SOURCE_* constants * ...
  * `continueAuthentication` **(Many-Argument Workhorses)** (Impact: 117.2)
    * *Intent:* * new AuthenticationRequests should be made (if any), then * AuthManager::continueAuthentication() s...
  * `continueAccountCreation` **(Many-Argument Workhorses)** (Impact: 113.9)
    * *Intent:* /** * Continue an account creation flow * @param AuthenticationRequest[] $reqs * @return Authenticat...
  * `getAuthenticationRequestsInternal` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* /** * Internal request lookup for self::getAuthenticationRequests * * @param string $providerAction ...
  * `getAuthenticationRequests` **(Compute Cores)** (Impact: 44.6)
    * *Intent:* * - ACTION_LOGIN: Valid for passing to beginAuthentication * - ACTION_LOGIN_CONTINUE: Valid for pass...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 332`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 85`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 45`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.63
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.136665
  * `Imports (Out-Degree: 51):` InvalidArgumentException, LogicException, MediaWiki\Auth\Hook\AuthManagerVerifyAuthenticationHook, MediaWiki\Block\AbstractBlock, MediaWiki\Block\BlockManager, MediaWiki\ChangeTags\ChangeTagsStore, MediaWiki\Config\Config, MediaWiki\Context\RequestContext...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `includes/Parser/CoreParserFunctions.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.1)
- **Top Global Matches:** file_cluster_15: 6.1, file_cluster_12: 7.114, file_cluster_4: 7.525
- **Magnitude:** 1772.5 | **LOC:** 2116 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.5%), Complexity Load (formerly Cognitive Load) (35.1%)
- **Documentation Coverage:** 1.7045% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `displaytitle` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* /** * Override the title of the page when viewed, provided we've been given a * title which will nor...
  * `revisionid` **(Compute Cores)** (Impact: 31.8)
    * *Intent:* /** * Get the id from the last revision of a specified page. * @param Parser $parser * @param string...
  * `getCachedRevisionObject` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* /** * Fetched the current revision of the given title and return this. * Will increment the expensiv...
  * `tagObj` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /** * Parser function to extension tag adaptor * @param Parser $parser * @param PPFrame $frame * @pa...
  * `filepath` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /** * Usage {{filepath|300}}, {{filepath|nowiki}}, {{filepath|nowiki|300}} * or {{filepath|300|nowik...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 288 instances
* *State Mutation (weighted view):* 928
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 305`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 352`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 94`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.102948
  * `Imports (Out-Degree: 18):` InvalidArgumentException, MediaWiki\Category\Category, MediaWiki\Config\ServiceOptions, MediaWiki\Content\ContentHandler, MediaWiki\Language\Language, MediaWiki\Language\LanguageCode, MediaWiki\Language\LanguageNameUtils, MediaWiki\Linker\Linker...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `includes/User/User.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.392)
- **Top Global Matches:** file_cluster_15: 6.392, file_cluster_12: 7.095, file_cluster_16: 7.456
- **Magnitude:** 1697.92 | **LOC:** 3429 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **407** in-repo importer(s); it depends on **59**; blast radius 6.668; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.3%), Guard Balance (formerly Safety Score) (70.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.9%)
- **Documentation Coverage:** 1.9011% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadFromRow` **(Many-Argument Workhorses)** (Impact: 53.7)
    * *Intent:* /** * Initialize this object from a row from the user table. * * @param stdClass $row Row from the u...
  * `load` **(Compute Cores)** (Impact: 46.0)
    * *Intent:* /** * Load the user table data for this object from the source given by mFrom. * * @param int $flags...
  * `newSystemUser` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* * - validate: Type of validation to use: * - false No validation * - 'valid' Valid for batch process...
  * `setEmailWithConfirmation` **(Compute Cores)** (Impact: 20.9)
    * *Intent:* /** * Set the user's e-mail address and send a confirmation mail if needed. * * @since 1.20 * @param...
  * `clearInstanceCache` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* /** * Clear various cached data stored in this object. The cache of the user table * data (i.e. self...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 247 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 841
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 347`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 137`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 168`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.668
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.152583
  * `Imports (Out-Degree: 45):` AllowDynamicProperties, ArrayIterator, BadMethodCallException, DebugInfoTrait, InvalidArgumentException, MWCryptHash, MediaWiki\Auth\AuthManager, MediaWiki\Auth\AuthenticationRequest...
  * `Imported By (In-Degree: 407):` (Excluded from Brief to save tokens)

### `includes/Page/WikiPage.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.774)
- **Top Global Matches:** file_cluster_12: 6.774, file_cluster_15: 7.934, file_cluster_16: 8.336
- **Magnitude:** 1665.26 | **LOC:** 2985 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **105** in-repo importer(s); it depends on **63**; blast radius 1.999; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%), Connectivity (formerly Api Exposure) (48.5%)
- **Documentation Coverage:** 1.0929% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doUpdateRestrictions` **(Many-Argument Workhorses)** (Impact: 124.3)
    * *Intent:* /** * Update the article's restriction field, and leave a log entry. * This works for protection bot...
  * `doUserEditContent` **(Many-Argument Workhorses)** (Impact: 34.6)
    * *Intent:* * edit-already-exists: In creation mode, but the article already exists. * * Extensions may define a...
  * `getDerivedDataUpdater` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* * * @since 1.32 * * @param UserIdentity|null $forUser The user that will be used for, or was used fo...
  * `replaceSectionAtRev` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* /** * @param string|int|null|false $sectionId Section identifier as a number or string * (e.g. 0, 1 ...
  * `updateRevisionOn` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* * @internal Low level interface, not safe for use in extensions! * * @todo Factor out into a PageSto...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 247 instances
* *State Mutation (weighted view):* 840
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 346`, TODO / Stub Markers `planned_debt: 28`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 112`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.999
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.142487
  * `Imports (Out-Degree: 53):` BadMethodCallException, InvalidArgumentException, MediaWiki\Actions\InfoAction, MediaWiki\Category\Category, MediaWiki\CommentStore\CommentStoreComment, MediaWiki\Content\Content, MediaWiki\Content\ContentHandler, MediaWiki\Context\IContextSource...
  * `Imported By (In-Degree: 105):` (Excluded from Brief to save tokens)

### `includes/Preferences/DefaultPreferencesFactory.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.973)
- **Top Global Matches:** file_cluster_6: 6.973, file_cluster_4: 7.264, file_cluster_9: 14.153
- **Magnitude:** 1638.98 | **LOC:** 2302 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **56**; blast radius 0.057; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.3%), Complexity Load (formerly Cognitive Load) (46.1%)
- **Documentation Coverage:** 4.878% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `profilePreferences` **(Many-Argument Workhorses)** (Impact: 128.1)
    * *Intent:* /** * @todo Inject user Language instead of using context. * @param User $user * @param IContextSour...
  * `getResetKinds` **(Defensive Guards)** (Impact: 65.8)
    * *Intent:* /** * @param User $user * @param IContextSource $context * @param array|null $options * @return stri...
  * `__construct` **(Many-Argument Workhorses)** (Impact: 50.6)
    * *Intent:* * @param AuthManager $authManager * @param LinkRenderer $linkRenderer * @param NamespaceInfo $nsInfo...
  * `getOptionFromUser` **(Defensive Guards)** (Impact: 50.1)
    * *Intent:* /** * Pull option from a user account. Handles stuff like array-type preferences. * * @deprecated si...
  * `watchlistPreferences` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* /** * @param User $user * @param IContextSource $context * @param array &$defaultPreferences */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 258 instances
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 891
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 375`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.057
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000474
  * `Imports (Out-Degree: 45):` LoggerAwareTrait, MediaWiki\Actions\WatchAction, MediaWiki\Auth\AuthManager, MediaWiki\Auth\PasswordAuthenticationRequest, MediaWiki\Config\ServiceOptions, MediaWiki\Context\IContextSource, MediaWiki\HTMLForm\Field\HTMLCheckMatrix, MediaWiki\HTMLForm\Field\HTMLInfoField...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `includes/libs/FileBackend/SwiftFileBackend.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.865)
- **Top Global Matches:** file_cluster_4: 5.865, file_cluster_16: 8.899, file_cluster_9: 9.189
- **Magnitude:** 1606.78 | **LOC:** 2042 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 0.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.6%), Debt Markers (formerly Tech Debt) (70.9%), Complexity Load (formerly Cognitive Load) (36.0%)
- **Documentation Coverage:** 2.9412% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDirListPageInternal` **(Many-Argument Workhorses)** (Impact: 54.9)
    * *Intent:* /** * Do not call this function outside of SwiftFileBackendFileList * * @param string $fullCont Reso...
  * `getFileListPageInternal` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* /** * Do not call this function outside of SwiftFileBackendFileList * * @param string $fullCont Reso...
  * `requestMultiWithAuth` **(Stateful Encapsulated Methods)** (Impact: 31.4)
    * *Intent:* /** * Perform a batch of authenticated HTTP requests * * @param array $reqs An array of request data...
  * `objectListing` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* /** * Get a list of objects under a container. * Either just the names or a list of stdClass objects...
  * `__construct` **(Defensive Guards)** (Impact: 26.3)
    * *Intent:* * - rgwS3SecretKey : Rados Gateway S3 "secret key" value on the account. * Do not set this until it ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 281 instances
* *State Mutation (weighted view):* 872
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 284`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 310`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 87`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.161
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000426
  * `Imports (Out-Degree: 14):` Exception, Psr\Log\LoggerInterface, Shellbox\Command\BoxedCommand, StatusValue, Wikimedia\FileBackend\FSFile\TempFSFile, Wikimedia\FileBackend\FileIteration\SwiftFileBackendDirList, Wikimedia\FileBackend\FileIteration\SwiftFileBackendFileList, Wikimedia\FileBackend\FileOpHandle\SwiftFileOpHandle...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `includes/libs/ObjectCache/WANObjectCache.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.441)
- **Top Global Matches:** file_cluster_4: 5.441, file_cluster_16: 8.575, file_cluster_15: 9.082
- **Magnitude:** 1576.28 | **LOC:** 3089 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **76** in-repo importer(s); it depends on **14**; blast radius 1.167; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.7%), Debt Markers (formerly Tech Debt) (42.1%), Complexity Load (formerly Cognitive Load) (34.8%)
- **Documentation Coverage:** 2.5974% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchOrRegenerate` **(Many-Argument Workhorses)** (Impact: 131.1)
    * *Intent:* * * @see WANObjectCache::getWithSetCallback() * * @param string $key Cache key made with makeKey()/m...
  * `setMainValue` **(Many-Argument Workhorses)** (Impact: 119.3)
    * *Intent:* * @param string $key Cache key made with makeKey()/makeGlobalKey() * @param mixed $value * @param in...
  * `fetchKeys` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* * Fetch the value and key metadata of several keys from cache * * $checkKeys holds the "check" keys ...
  * `getMultiWithUnionSetCallback` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* * return $rows; * }, * ] * ); * $files = array_map( self::newFromRow( ... ), $rows ); * @endcode * *...
  * `getWithSetCallback` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* * most sense for values that are moderately to highly expensive to regenerate and easy * to query fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 820
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 308`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 138`, Immutability (const/readonly/final) `immutability_locks: 68`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.167
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.141041
  * `Imports (Out-Degree: 7):` ArrayIterator, Closure, Exception, Psr\Log\LoggerAwareInterface, Psr\Log\LoggerInterface, Psr\Log\NullLogger, RuntimeException, UnexpectedValueException...
  * `Imported By (In-Degree: 76):` (Excluded from Brief to save tokens)

### `includes/libs/Rdbms/LoadBalancer/LoadBalancer.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.575)
- **Top Global Matches:** file_cluster_4: 5.575, file_cluster_16: 8.207, file_cluster_15: 8.434
- **Magnitude:** 1563.56 | **LOC:** 2046 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **13**; blast radius 0.375; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.3%), Debt Markers (formerly Tech Debt) (45.9%), Complexity Load (formerly Cognitive Load) (35.8%)
- **Documentation Coverage:** 9.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reallyOpenConnection` **(Many-Argument Workhorses)** (Impact: 47.4)
    * *Intent:* /** * Open a new network connection to a server (uncached) * * Returns a Database object whether or ...
  * `reuseOrOpenConnectionForNewRef` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* * * This will reuse an existing tracked connection when possible. In some cases, this * involves swi...
  * `configure` **(Defensive Guards)** (Impact: 40.5)
    * *Intent:* /** * @param array $params A database configuration array, see $wgLBFactoryConf. * * @return void */
  * `getReaderIndex` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* /** @inheritDoc */
  * `awaitSessionPrimaryPos` **(Many-Argument Workhorses)** (Impact: 26.3)
    * *Intent:* /** * Wait for a given replica DB to catch up to the primary DB pos stored in "waitForPos" * * @see ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 265 instances
* *Manual Memory Allocation (weighted view):* 32
* *State Mutation (weighted view):* 829
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 299`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 128`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.375
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.098427
  * `Imports (Out-Degree: 16):` InvalidArgumentException, LogicException, Psr\Log\LoggerInterface, Psr\Log\NullLogger, RuntimeException, Throwable, UnexpectedValueException, Wikimedia\ArrayUtils\ArrayUtils...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `includes/Search/StringPrefixSearch.php` (PHP) | Magnitude: 3.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Tab Indentation (indent_tabs: 8), Documentation Blocks (doc: 5), Calls & Signatures With Arguments (args: 3)
- `tests/phpunit/integration/includes/Html/TemplateParserIntegrationTest.php` (PHP) | Magnitude: 88.82 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 36), Test Assertions (test: 35)
- `tests/phpunit/integration/includes/User/Options/UserOptionsManagerTest.php` (PHP) | Magnitude: 175.02 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 465), Structural Keywords (return/def/void/export) (structural_boundaries: 83), State Mutation (state_mutation: 72), Test Assertions (test: 52)
- `resources/src/jquery.spinner/spinner.less` (CSS) | Magnitude: 3.66 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 108), Closures & Lambdas (closures: 15), Sleeps & Timed Waits (thread_sleeps: 12), Class / Struct Declarations (class_start: 9)
- `tests/qunit/resources/mediawiki.jqueryMsg.test.js` (JAVASCRIPT) | Magnitude: 192.74 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1295), Test Assertions (test: 182), State Mutation (state_mutation: 147), Variable Declarations (core_var_decl: 129)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `maintenance/migrateRevisionCommentTemp.php` (PHP) | Magnitude: 52.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 12), Branches & Conditionals (branch: 7)
- `includes/Auth/ButtonAuthenticationRequest.php` (PHP) | Magnitude: 74.1 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 9)
- `includes/User/BotPassword.php` (PHP) | Magnitude: 264.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 84), State Mutation (state_mutation: 53), Documentation Blocks (doc: 34)
- `tests/phpunit/includes/Api/Query/ApiQueryLanguageinfoTest.php` (PHP) | Magnitude: 57.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 16), Calls & Signatures With Arguments (args: 13)
- `includes/Context/DerivativeContext.php` (PHP) | Magnitude: 127.26 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Documentation Blocks (doc: 31), Calls & Signatures With Arguments (args: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `includes/HTMLForm/Field/HTMLSelectAndOtherField.php` (PHP) | Magnitude: 198.84 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 198), State Mutation (state_mutation: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Branches & Conditionals (branch: 25)
- `tests/phpunit/includes/SpecialPage/AbstractChangesListSpecialPageTestCase.php` (PHP) | Magnitude: 57.3 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 14), Imports & Includes (import: 8)
- `includes/libs/FileBackend/FileBackendStore.php` (PHP) | Magnitude: 1234.12 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1083), Structural Keywords (return/def/void/export) (structural_boundaries: 272), State Mutation (state_mutation: 231), Branches & Conditionals (branch: 214)
- `includes/Revision/RevisionArchiveRecord.php` (PHP) | Magnitude: 119.86 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 19), Documentation Blocks (doc: 15)
- `includes/Watchlist/ClearWatchlistNotificationsJob.php` (PHP) | Magnitude: 55.8 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), State Mutation (state_mutation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `resources/src/mediawiki.page.ready/teleportTarget.less` (CSS) | Magnitude: 12.6 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), UI Components (ui_framework: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `includes/FileRepo/FileBackendDBRepoWrapper.php` (PHP) | Magnitude: 254.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 90), State Mutation (state_mutation: 45), Documentation Blocks (doc: 43)
- `tests/phpunit/includes/Parser/SanitizerTest.php` (PHP) | Magnitude: 106.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 269), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 25), Calls & Signatures With Arguments (args: 23)
- `tests/phpunit/includes/Permissions/PermissionManagerTest.php` (PHP) | Magnitude: 564.66 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1475), Structural Keywords (return/def/void/export) (structural_boundaries: 204), State Mutation (state_mutation: 176), Test Assertions (test: 70)
- `includes/OutputTransform/OutputTransformPipeline.php` (PHP) | Magnitude: 39.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 6)
- `tests/phpunit/unit/includes/Page/PageStoreFactoryTest.php` (PHP) | Magnitude: 7.86 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 11), State Mutation (state_mutation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `includes/Utils/GitInfo.php` (PHP) | Magnitude: 291.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 260), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 40)
- `tests/phpunit/includes/ResourceLoader/ClientHtmlTest.php` (PHP) | Magnitude: 67.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 25), State Mutation (state_mutation: 25)
- `includes/libs/LockManager/NullLockManager.php` (PHP) | Magnitude: 33.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 8), Documentation Blocks (doc: 5)
- `tests/phpunit/MediaWikiLoggerPHPUnitExtension.php` (PHP) | Magnitude: 70.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Documentation Blocks (doc: 14), Math & Scientific Calls (scientific: 14)
- `includes/Installer/Task/Task.php` (PHP) | Magnitude: 81.58 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Documentation Blocks (doc: 25), Calls & Signatures With Arguments (args: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `includes/Api/Hook/ApiCheckCanExecuteHook.php` (PHP) | Magnitude: 19.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `includes/Api/Hook/ApiQueryCheckCanExecuteHook.php` (PHP) | Magnitude: 19.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `includes/Revision/RevisionLookup.php` (PHP) | Magnitude: 177.97 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 12), Documentation Blocks (doc: 11)
- `includes/Content/Transform/PreSaveTransformParams.php` (PHP) | Magnitude: 28.2 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Public / Exported Surface (api: 3)
- `includes/Hook/MediaWikiPerformActionHook.php` (PHP) | Magnitude: 21.9 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Tab Indentation (indent_tabs: 3), Documentation Blocks (doc: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/phpunit/unit/includes/Cache/BacklinkCacheFactoryTest.php` (PHP) | Magnitude: 11.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 9), State Mutation (state_mutation: 8)
- `tests/phpunit/integration/includes/libs/LockManager/LockManagerIntegrationTestBase.php` (PHP) | Magnitude: 40.6 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 63), State Mutation (state_mutation: 32), Locks & Synchronization (sync_locks: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `includes/libs/Rdbms/Exception/DBQueryError.php` (PHP) | Magnitude: 25.26 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Documentation Blocks (doc: 7), State Mutation (state_mutation: 6), Public / Exported Surface (api: 5)
- `tests/phpunit/unit/maintenance/MWDoxygenFilterTest.php` (PHP) | Magnitude: 23.68 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Async & Concurrency (concurrency: 8), Documentation Blocks (doc: 3)
- `resources/src/mediawiki.special.block/components/BlockTypeField.vue` (HTML) | Magnitude: 8.36 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 71), Calls & Signatures With Arguments (args: 11), Class / Struct Declarations (class_start: 11), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `maintenance/categoryChangesAsRdf.php` (PHP) | Magnitude: 306.16 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 74), State Mutation (state_mutation: 65), Branches & Conditionals (branch: 45)
- `includes/Settings/Config/ConfigSchemaAggregator.php` (PHP) | Magnitude: 256.78 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 242), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Branches & Conditionals (branch: 43), State Mutation (state_mutation: 43)
- `includes/Media/FormatMetadata.php` (PHP) | Magnitude: 1546.42 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1100), Branches & Conditionals (branch: 448), State Mutation (state_mutation: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 118)
- `includes/Media/ExifBitmapHandler.php` (PHP) | Magnitude: 144.94 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 29), State Mutation (state_mutation: 18)
- `includes/Specials/Forms/UploadForm.php` (PHP) | Magnitude: 307.42 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 337), State Mutation (state_mutation: 70), Branches & Conditionals (branch: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `includes/Page/UndeletePage.php` (PHP) | Magnitude: 406.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 422), State Mutation (state_mutation: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Branches & Conditionals (branch: 47)
- `maintenance/storage/moveToExternal.php` (PHP) | Magnitude: 263.86 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 245), State Mutation (state_mutation: 65), Branches & Conditionals (branch: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `resources/src/mediawiki.rcfilters/styles/mw.rcfilters.ui.FilterWrapperWidget.less` (CSS) | Magnitude: 10.6 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 84), Class / Struct Declarations (class_start: 16), Branches & Conditionals (branch: 4), Function Declarations (func_start: 3)
- `resources/src/mediawiki.skinning/interface.category.less` (CSS) | Magnitude: 15.7 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Class / Struct Declarations (class_start: 5), Documentation Blocks (doc: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `includes/Actions/McrRestoreAction.php` (PHP) | Magnitude: 27.98 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `mw-config/config.js` (JAVASCRIPT) | Magnitude: 84.98 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 202), Branches & Conditionals (branch: 27), Calls & Signatures With Arguments (args: 23), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `maintenance/lag.php` (PHP) | Magnitude: 44.34 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), State Mutation (state_mutation: 10), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `maintenance/CheckSignatures.php` (PHP) | Magnitude: 58.44 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), State Mutation (state_mutation: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 7)
- `maintenance/formatInstallDoc.php` (PHP) | Magnitude: 50.2 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 7)
- `maintenance/mediawiki.Title/generatePhpCharToUpperMappings.php` (PHP) | Magnitude: 55.98 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), State Mutation (state_mutation: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8)
- `maintenance/removeInvalidEmails.php` (PHP) | Magnitude: 50.96 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), State Mutation (state_mutation: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `includes/Parser/Parser.php` -> Churn: **76.48%** | Cog Load: 46.2742% | Debt: 74.9702%
- `includes/MediaWikiServices.php` -> Churn: **70.34%** | Cog Load: 4.8198% | Debt: 100.0%
- `includes/HookContainer/HookRunner.php` -> Churn: **62.28%** | Cog Load: 2.4303% | Debt: 99.9971%
- `includes/Specials/SpecialMovePage.php` -> Churn: **62.28%** | Cog Load: 73.1896% | Debt: 21.789%
- `includes/Specials/Pager/EditWatchlistPager.php` -> Churn: **60.56%** | Cog Load: 30.5656% | Debt: 78.1356%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `includes/libs/Rdbms/Platform/SQLPlatform.php` -> **Umherirrender** (100.0% isolated ownership) | Magnitude: 1855.16
- `includes/libs/FileBackend/SwiftFileBackend.php` -> **Ori Livneh** (100.0% isolated ownership) | Magnitude: 1606.78
- `includes/libs/FileBackend/FileBackendStore.php` -> **Ori Livneh** (100.0% isolated ownership) | Magnitude: 1234.12
- `includes/Language/LanguageConverter.php` -> **C. Scott Ananian** (100.0% isolated ownership) | Magnitude: 1065.1
- `includes/libs/ObjectCache/Utils/MemcachedClient.php` -> **Ori Livneh** (100.0% isolated ownership) | Magnitude: 985.76

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `includes/GlobalFunctions.php` -> **Severity: 16.663** (Embedded: 0.2029 * Error Risk: 82.1113%)
- `includes/Language/Language.php` -> **Severity: 13.99** (Embedded: 0.1608 * Error Risk: 87.0048%)
- `includes/Title/Title.php` -> **Severity: 13.168** (Embedded: 0.1732 * Error Risk: 76.025%)
- `includes/Request/WebRequest.php` -> **Severity: 12.074** (Embedded: 0.1582 * Error Risk: 76.3117%)
- `includes/Parser/Parser.php` -> **Severity: 11.763** (Embedded: 0.138 * Error Risk: 85.2533%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `includes/libs/Message/ListParam.php` -> **Severity: 193.25** (Blast Radius: 7.73 * Doc Risk: 25.0%)
- `includes/libs/Message/ScalarParam.php` -> **Severity: 155.267** (Blast Radius: 4.658 * Doc Risk: 33.3333%)
- `includes/Context/RequestContext.php` -> **Severity: 68.661** (Blast Radius: 4.014 * Doc Risk: 17.1053%)
- `includes/libs/Rdbms/Exception/DBExpectedError.php` -> **Severity: 67.267** (Blast Radius: 1.009 * Doc Risk: 66.6667%)
- `includes/Title/TitleValue.php` -> **Severity: 66.917** (Blast Radius: 1.606 * Doc Risk: 41.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 693 literal sites + 1 sites through wrappers = 694
- **`panics_and_aborts`:** 3037 literal sites + 22 sites through wrappers = 3059

- `encoderError` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `resources/lib/sinonjs/sinon.js`
- `chdir` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `resources/lib/sinonjs/sinon.js`
- `rethrow` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `resources/src/mediawiki.base/mediawiki.base.js`
- `throwLoggedError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `resources/lib/sinonjs/sinon.js`
- `__construct` (function, debug_prints, primitive): 1 call sites in 1 files -- `maintenance/TableCleanup.php`
- `__construct` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `maintenance/lag.php`
- `_nonIterableRest` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `resources/lib/qunitjs/qunit.js`
- `_nonIterableSpread` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `resources/lib/qunitjs/qunit.js`
- `_nonIterableSpread` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `resources/lib/sinonjs/sinon.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 188834 call pairs -- scoped 47.2%, unique 1.6%, ambiguous 23.5%, external 27.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| php | 174375 | 49.9% | 1.7% | 25.1% | 23.2% |
| javascript | 13922 | 14.2% | 0.0% | 4.1% | 81.7% |
| html | 380 | 8.9% | 0.0% | 0.0% | 91.1% |
| python | 135 | 18.5% | 0.0% | 0.0% | 81.5% |
| shell | 20 | 20.0% | 0.0% | 0.0% | 80.0% |
| postgresql | 2 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4351 source files by call graph, 0 headers by include count, 5040 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `includes/MediaWikiServices.php` | 733 (+246 possible) | 1669 | 1797 |
| `includes/GlobalFunctions.php` | 685 | 1487 | 2754 |
| `includes/libs/Rdbms/QueryBuilder/SelectQueryBuilder.php` | 383 (+19 possible) | 801 | 849 |
| `includes/libs/StatusValue.php` | 319 (+92 possible) | 547 | 1165 |
| `includes/Title/Title.php` | 278 (+408 possible) | 582 | 854 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| wdio-mediawiki | 17 | 33 | 0 |
| @vue/test-utils | 15 | 15 | 0 |
| chai | 10 | 10 | 0 |
| chai-openapi-response-validator | 10 | 10 | 0 |
| @pinia/testing | 7 | 7 | 0 |
| mediawiki.rcfilters.filters.ui | 5 | 5 | 0 |
| pinia | 4 | 4 | 0 |
| jest-fetch-mock | 2 | 2 | 0 |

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
