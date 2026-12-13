# ARCHITECTURAL_BRIEF: magento2
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/magento/magento2.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 40290 analyzed artifact(s), 2170021 LOC.
- **Load-bearing artifact:** `dev/tests/integration/framework/Magento/TestFramework/Indexer/TestCase.php` -- 5873 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `app/code/Magento/Catalog/Test/Unit/Model/ProductTest.php` -- pulls in 79 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/web/prototype/prototype.js` at magnitude 6362.52 (structural weight, not risk).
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
| Total Artifacts | 41590 |
| Analyzed Artifacts (Scanned) | 40290 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1300 |
| Total LOC | 2170021 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.9% |
| Dominant Lang | PHP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5064 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0721 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1105 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PHP | 26251 | 1898350 | 65.2% |
| XML | 9896 | 13 | 24.6% |
| JAVASCRIPT | 1343 | 149936 | 3.3% |
| PLAINTEXT | 721 | 2 | 1.8% |
| CSS | 502 | 79382 | 1.2% |
| MARKDOWN | 435 | 0 | 1.1% |
| HTML | 403 | 8831 | 1.0% |
| JSON | 397 | 19864 | 1.0% |
| CSV | 337 | 13457 | 0.8% |
| YAML | 4 | 186 | 0.0% |
| SQLITE | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 40282 |
| utf-8 | bom | 7 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 36%, Declarative / Non-Code 13%, Large Core Modules 12%, Encapsulated Accessors Files 8%, Interface Declarations Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 39111 | 97.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1155 | 2.9% |
| Static: Minified & Vendor Opaque Mass | 24 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1300*

**Composition by Extension & Reason:**
- `.png`: 225x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 197x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (ignored directory: Vendor), 2x Excluded (Saturation: Line 8 exceeds 500 chars)
- `no_extension`: 126x Unsupported Format (.undeterminable), 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unresolved Ambiguity (No Retainable Structure)
- `.gif`: 114x Excluded (Explicitly Denied Extension: '.gif')
- `.php`: 89x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (ignored directory: Vendor), 5x Excluded (ignored directory: Log)
- `.jpg`: 65x Excluded (Explicitly Denied Extension: '.jpg')
- `.css`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: Vendor), 3x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.graphqls`: 48x Excluded (Unsupported Extension: '.graphqls')
- `.xml`: 15x Excluded (ignored directory: Vendor), 3x Excluded (Saturation: Line 57 exceeds 500 chars), 2x Excluded (Saturation: Line 12 exceeds 500 chars)
- `.html`: 15x Excluded (Saturation: Line 9 exceeds 500 chars), 2x Excluded (ignored directory: Vendor), 1x Excluded (Saturation: Line 24 exceeds 500 chars)
- `.dist`: 23x Excluded (Unsupported Extension: '.dist')
- `.less`: 7x Excluded (ignored directory: Vendor), 1x Excluded (Lexical Monotony: High structural repetition detected in 7378 LOC), 1x Zero-Density Threshold (LOC: 127, Signals: 0)
- `.sample`: 14x Excluded (Unsupported Extension: '.sample'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: vendor)
- `.json`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1150 LOC), 1x Excluded (Static Asset Blob without Intent: 1278 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.5 | 31.5 | 48.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 0.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 7.0 | 1.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 74.3 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 24.9 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 22248 | 9627 | 1 | `dev/tests/integration/testsuite/Magento/Framework/Jwt/JwtManagerTest.php` |
| cleanup | 1825 | 976 | 0 | `dev/tests/api-functional/testsuite/Magento/Downloadable/Api/ProductRepositoryTest.php` |
| guards | 133962 | 19532 | 9 | `lib/internal/Magento/Framework/Measure/Length.php` |
| danger | 14038 | 4938 | 1 | `lib/web/fotorama/fotorama.js` |
| concurrency | 981 | 375 | 0 | `lib/web/vimeo/player.js` |
| connectivity | 88279 | 21903 | 5 | `app/code/Magento/Sales/Model/Order.php` |
| io | 1831 | 687 | 0 | `lib/web/prototype/windows/themes/lighting.css` |
| crypto | 0 | 0 | 0 | - |
| ipc | 85 | 40 | 0 | `lib/web/vimeo/player.js` |
| time | 2626 | 935 | 0 | `lib/web/jquery/timepicker.js` |
| serialization | 2260 | 1170 | 0 | `dev/tests/integration/testsuite/Magento/Csp/Model/SubresourceIntegrity/Storage/FileTest.php` |
| regex | 2190 | 705 | 0 | `lib/web/prototype/prototype.js` |
| events | 2576 | 1184 | 0 | `lib/web/magnifier/magnify.js` |
| tests | 107878 | 8506 | 8 | `dev/tests/js/jasmine/tests/lib/mage/validation.test.js` |
| docs | 224126 | 27946 | 13 | `app/code/Magento/Sales/Model/Order.php` |
| debt | 1501 | 758 | 0 | `dev/tests/js/jasmine/tests/app/code/Magento/Ui/base/js/form/components/tab_group.test.js` |
| mutation | 312407 | 23749 | 19 | `lib/web/prototype/prototype.js` |
| dead_code | 47286 | 13268 | 4 | `app/code/Magento/Catalog/Test/Unit/Model/ResourceModel/CategoryTest.php` |
| credential | 405 | 191 | 0 | `app/code/Magento/Integration/Test/Unit/Oauth/OauthTest.php` |
| threat | 419 | 213 | 0 | `dev/tests/api-functional/testsuite/Magento/GraphQl/Catalog/CategoryListTest.php` |
| ml_ai | 370 | 144 | 0 | `lib/internal/Magento/Framework/Setup/BackupRollback.php` |
| ui | 11175 | 1720 | 0 | `lib/web/css/docs/docs.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/web/prototype/windows/themes/lighting.css` (Hits: 52)
- `lib/web/prototype/windows/themes/mac_os_x.css` (Hits: 22)
- `lib/internal/Magento/Framework/Filesystem/Io/File.php` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TestCase.php** (`dev/tests/integration/framework/Magento/TestFramework/Indexer/TestCase.php`) — 5873 inbound connections
2. **Bootstrap.php** (`dev/tests/integration/framework/Magento/TestFramework/Helper/Bootstrap.php`) — 3258 inbound connections
3. **ObjectManager.php** (`lib/internal/Magento/Framework/TestFramework/Unit/Helper/ObjectManager.php`) — 2521 inbound connections
4. **LocalizedException.php** (`lib/internal/Magento/Framework/Exception/LocalizedException.php`) — 1712 inbound connections
5. **ObjectManager.php** (`lib/internal/Magento/Framework/App/ObjectManager.php`) — 1507 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ProductTest.php** (`app/code/Magento/Catalog/Test/Unit/Model/ProductTest.php`) — 79 outbound dependencies
2. **AccountManagementTest.php** (`app/code/Magento/Customer/Test/Unit/Model/AccountManagementTest.php`) — 70 outbound dependencies
3. **ProductTest.php** (`app/code/Magento/CatalogImportExport/Test/Unit/Model/Import/ProductTest.php`) — 66 outbound dependencies
4. **InstallerTest.php** (`setup/src/Magento/Setup/Test/Unit/Model/InstallerTest.php`) — 64 outbound dependencies
5. **MultishippingTest.php** (`app/code/Magento/Multishipping/Test/Unit/Model/Checkout/Type/MultishippingTest.php`) — 62 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Fotorama` **(Many-Argument Workhorses)** (@ `lib/web/fotorama/fotorama.js`) -> Impact: **878.8** | LOC: 2127
- `newContext` **(Compute Cores)** (@ `lib/web/requirejs/require.js`) -> Impact: **473.1** | LOC: 1571
- `spectrum` **(Many-Argument Workhorses)** (@ `lib/web/jquery/spectrum/spectrum.js`) -> Impact: **273.9** | LOC: 802
- `Magnify` **(Many-Argument Workhorses)** (@ `lib/web/magnifier/magnifier.js`) -> Impact: **225.1** | LOC: 588
- `__construct` **(Many-Argument Workhorses)** (@ `app/code/Magento/Customer/Model/AccountManagement.php`) -> Impact: **224.8** | LOC: 89
  * *Intent:* * @param SessionCleanerInterface|null $sessionCleaner * @param AuthorizationInterface|null $authorization * @param AuthenticationInterface|null $authe...
- `__construct` **(Many-Argument Workhorses)** (@ `app/code/Magento/CatalogRule/Model/Indexer/IndexBuilder.php`) -> Impact: **207.1** | LOC: 89
  * *Intent:* * @param TableSwapper|null $tableSwapper * @param TimezoneInterface|null $localeDate * @param ProductCollectionFactory|null $productCollectionFactory ...
- `magnifierFullscreen` **(Compute Cores)** (@ `lib/web/magnifier/magnify.js`) -> Impact: **191.9** | LOC: 388
  * *Intent:* /** * Method which makes draggable picture. Also work on touch devices. */
- `loadImg` **(Many-Argument Workhorses)** (@ `lib/web/fotorama/fotorama.js`) -> Impact: **151.8** | LOC: 173
- `init` **(Many-Argument Workhorses)** (@ `lib/web/knockoutjs/knockout-repeat.js`) -> Impact: **147.8** | LOC: 164
- `_generateHTML` **(Compute Cores)** (@ `lib/web/jquery/ui-modules/widgets/datepicker.js`) -> Impact: **145.8** | LOC: 257
  * *Intent:* /* Generate the HTML for the current state of the date picker. */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/web/jquery/ui-modules/widgets` | 20 | 10421.4 | 69.93% | 45.36% |
| `dev/tests/integration/testsuite/Magento/Catalog/_files` | 420 | 9240.32 | 3.79% | 0.0% |
| `lib/web/prototype` | 4 | 8567.32 | 63.18% | 29.05% |
| `app/code/Magento/Catalog/Test/Mftf/ActionGroup` | 578 | 6080.56 | 0.0% | 0.0% |
| `lib/web/knockoutjs` | 4 | 5957.72 | 84.75% | 36.25% |
| `app/code/Magento/Sales/Model/Order` | 46 | 5724.76 | 18.08% | 7.39% |
| `app/code/Magento/Sales/Api/Data` | 51 | 4807.78 | 0.24% | 0.0% |
| `dev/tests/integration/testsuite/Magento/Sales/_files` | 202 | 4746.2 | 6.03% | 0.0% |
| `lib/web/fotorama` | 1 | 4513.64 | 89.97% | 12.45% |
| `app/code/Magento/Customer/Model` | 43 | 4361.9 | 21.31% | 0.21% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `app/code/Magento/AsynchronousOperations/Model/ItemStatus.php` -> **100.0%** Exposure
- `app/code/Magento/Catalog/Model/Product/Price/SpecialPrice.php` -> **100.0%** Exposure
- `app/code/Magento/Catalog/Model/ProductRender/Image.php` -> **100.0%** Exposure
- `app/code/Magento/Catalog/Model/Template/Filter.php` -> **100.0%** Exposure
- `app/code/Magento/CatalogRule/Model/Data/Condition.php` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `app/code/Magento/AdminAnalytics/Controller/Adminhtml/Config/DisableAdminUsage.php` -> **100.0%** Exposure
- `app/code/Magento/AdminAnalytics/Controller/Adminhtml/Config/EnableAdminUsage.php` -> **100.0%** Exposure
- `app/code/Magento/AdminAnalytics/Test/Unit/Controller/Adminhtml/Config/EnableAdminUsageTest.php` -> **100.0%** Exposure
- `app/code/Magento/AdminAnalytics/view/adminhtml/templates/notification.phtml` -> **100.0%** Exposure
- `app/code/Magento/AdminNotification/Block/Grid/Renderer/Severity.php` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `app/code/Magento/Catalog/Test/Unit/Model/ResourceModel/CategoryTest.php` -> **78** Orphaned Functions | **0** Duplicates
- `app/code/Magento/Catalog/Test/Unit/Model/ProductTest.php` -> **73** Orphaned Functions | **0** Duplicates
- `lib/internal/Magento/Framework/View/Layout/Proxy.php` -> **61** Orphaned Functions | **0** Duplicates
- `app/code/Magento/Customer/Test/Unit/Model/AccountManagementTest.php` -> **53** Orphaned Functions | **0** Duplicates
- `lib/internal/Magento/Framework/Test/Unit/EscaperTest.php` -> **39** Orphaned Functions | **12** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `app/code/Magento/Config/Test/Unit/Model/Config/Parser/CommentTest.php` -> **100.0%** Exposure
- `app/code/Magento/Integration/Test/Unit/Oauth/OauthTest.php` -> **100.0%** Exposure
- `dev/tests/api-functional/framework/Magento/TestFramework/TestCase/Webapi/AdapterInterface.php` -> **100.0%** Exposure
- `dev/tests/api-functional/testsuite/Magento/GraphQl/Customer/ChangeCustomerPasswordTest.php` -> **100.0%** Exposure
- `lib/internal/Magento/Framework/Oauth/OauthInterface.php` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `52` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `118305` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/web/prototype/prototype.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.194)
- **Top Global Matches:** file_cluster_4: 10.194, file_cluster_15: 10.272, file_cluster_10: 11.262
- **Magnitude:** 6362.52 | **LOC:** 7670 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (71.7%), Debt Markers (formerly Tech Debt) (19.3%)
- **Documentation Coverage:** 96.5839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setDocument` **(Compute Cores)** (Impact: 135.6)
    * *Intent:* /** * Sets document-related variables once based on the current document */
  * `Sizzle` **(Many-Argument Workhorses)** (Impact: 100.8)
  * `setMatcher` **(Many-Argument Workhorses)** (Impact: 94.0)
  * `superMatcher` **(Many-Argument Workhorses)** (Impact: 82.1)
  * `select` **(Many-Argument Workhorses)** (Impact: 65.6)
    * *Intent:* /** * A low-level selection function that works with Sizzle's compiled * selector functions * select...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 899 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 2908
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1087`, Structural Keywords (return/def/void/export) `structural_boundaries: 1440`, Calls & Signatures With Arguments `args: 731`, Function Declarations `func_start: 514`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 1110`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/web/knockoutjs/knockout.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.97)
- **Top Global Matches:** file_cluster_4: 7.97, file_cluster_15: 8.983, file_cluster_10: 9.659
- **Magnitude:** 5124.16 | **LOC:** 6612 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setDomNodeChildrenFromArrayMapping` **(Many-Argument Workhorses)** (Impact: 126.4)
  * `extenders[                   ]` **(Compute Cores)** (Impact: 71.9)
  * `applyBindingsToNodeInternal` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `dependentObservable` **(Many-Argument Workhorses)** (Impact: 65.8)
  * `parseObjectLiteral` **(Compute Cores)** (Impact: 58.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 555 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 2004
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1038`, Structural Keywords (return/def/void/export) `structural_boundaries: 917`, Calls & Signatures With Arguments `args: 576`, Function Declarations `func_start: 339`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 894`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/web/fotorama/fotorama.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.16)
- **Top Global Matches:** file_cluster_4: 10.16, file_cluster_12: 12.014, file_cluster_15: 14.04
- **Magnitude:** 4513.64 | **LOC:** 4082 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%)
- **Documentation Coverage:** 95.9854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Fotorama` **(Many-Argument Workhorses)** (Impact: 878.8)
  * `loadImg` **(Many-Argument Workhorses)** (Impact: 151.8)
  * `touch` **(Compute Cores)** (Impact: 108.7)
  * `moveOnTouch` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `bindGlobalEvents` **(Compute Cores)** (Impact: 67.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 397 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 1401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 476`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 297`, Function Declarations `func_start: 223`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 607`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Async & Concurrency `concurrency: 16`
* *Defense:* Documentation Blocks `doc: 21`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/internal/Magento/Framework/DB/Adapter/Pdo/Mysql.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.495)
- **Top Global Matches:** file_cluster_4: 6.495, file_cluster_12: 9.279, file_cluster_16: 10.774
- **Magnitude:** 3129.94 | **LOC:** 4388 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **114** in-repo importer(s); it depends on **29**; blast radius 0.139; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (70.1%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getColumnDefinition` **(Many-Argument Workhorses)** (Impact: 117.6)
    * *Intent:* /** * Retrieve column definition fragment * * @param array $options * @param string $ddlType Table D...
  * `prepareColumnValue` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* /** * Prepare value for save in column * * Return converted to column data type value * * @param arr...
  * `addIndex` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* /** * Add new index to table name * * @param string $tableName * @param string $indexName * @param s...
  * `insertOnDuplicate` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* /** * Inserts a table row with specified data. * * @param string $table The table to insert data int...
  * `_splitMultiQuery` **(Compute Cores)** (Impact: 38.1)
    * *Intent:* /** * Split multi statement query * * @param string $sql * @return array * @SuppressWarnings(PHPMD.C...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 501 instances
* *Api Near Db Sink:* 12 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 1648
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 491`, Structural Keywords (return/def/void/export) `structural_boundaries: 478`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 646`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 117`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 179`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.139
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 31):` Magento\Framework\App\ObjectManager, Magento\Framework\Cache\CacheConstants, Magento\Framework\Cache\FrontendInterface, Magento\Framework\DB\Adapter\AdapterInterface, Magento\Framework\DB\Adapter\ConnectionException, Magento\Framework\DB\Adapter\DeadlockException, Magento\Framework\DB\Adapter\DuplicateException, Magento\Framework\DB\Adapter\LockWaitException...
  * `Imported By (In-Degree: 114):` (Excluded from Brief to save tokens)

### `lib/web/jquery/ui-modules/widgets/datepicker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.281)
- **Top Global Matches:** file_cluster_4: 7.281, file_cluster_6: 7.94, file_cluster_15: 14.504
- **Magnitude:** 2510.38 | **LOC:** 2238 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.5%), Complexity Load (formerly Cognitive Load) (78.4%), Debt Markers (formerly Tech Debt) (24.4%)
- **Documentation Coverage:** 73.5294% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generateHTML` **(Compute Cores)** (Impact: 145.8)
    * *Intent:* /* Generate the HTML for the current state of the date picker. */
  * `parseDate` **(Many-Argument Workhorses)** (Impact: 130.3)
    * *Intent:* /* Parse a string value into a date object. * See formatDate below for the possible formats. * * sho...
  * `_generateMonthYearHeader` **(Many-Argument Workhorses)** (Impact: 99.7)
    * *Intent:* /* Generate the month and year header. */
  * `formatDate` **(Many-Argument Workhorses)** (Impact: 78.5)
    * *Intent:* * @ - Unix timestamp (ms since 01/01/1970) * ! - Windows ticks (100ns since 01/01/0001) * "..." - li...
  * `_doKeyDown` **(Compute Cores)** (Impact: 75.7)
    * *Intent:* /* Handle keystrokes. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 354 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 1164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 432`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 89`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 456`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 45`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/web/jquery/timepicker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.143)
- **Top Global Matches:** file_cluster_6: 7.143, file_cluster_4: 8.366, file_cluster_15: 15.772
- **Magnitude:** 2307.94 | **LOC:** 2292 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 83.1683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_limitMinMaxDateTime` **(Many-Argument Workhorses)** (Impact: 130.6)
    * *Intent:* /* * This function tries to limit the ability to go outside the * min/max date range */
  * `parseTime` **(Many-Argument Workhorses)** (Impact: 96.5)
    * *Intent:* /* * Public utility to parse time */
  * `_optionDatepicker` **(Many-Argument Workhorses)** (Impact: 94.6)
  * `_newInst` **(Many-Argument Workhorses)** (Impact: 90.3)
    * *Intent:* /* * Create a new Timepicker instance */
  * `strictParse` **(Many-Argument Workhorses)** (Impact: 82.1)
    * *Intent:* // Strict parse requires the timeString to match the timeFormat exactly
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 313 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 1010
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 431`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 72`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 384`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/code/Magento/Ups/Model/Carrier.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.859)
- **Top Global Matches:** file_cluster_6: 7.859, file_cluster_4: 8.169, file_cluster_12: 14.356
- **Magnitude:** 2195.12 | **LOC:** 3012 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **44**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (40.5%), Connectivity (formerly Api Exposure) (15.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formShipmentRequest` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* /** * Form XML for shipment request * * @param DataObject $request * @return string * @SuppressWarni...
  * `_formShipmentRestRequest` **(Many-Argument Workhorses)** (Impact: 54.4)
    * *Intent:* /** * Form REST for shipment request * * @param DataObject $request * @return string * @SuppressWarn...
  * `processShippingRestRateForItem` **(Many-Argument Workhorses)** (Impact: 48.4)
    * *Intent:* /** * Processing rate for ship element * * @param array $shipElement * @param array $allowedMethods ...
  * `setRequest` **(Compute Cores)** (Impact: 46.0)
    * *Intent:* /** * Prepare and set request to this instance * * @param RateRequest $request * @return $this * @Su...
  * `processShippingXmlRateForItem` **(Many-Argument Workhorses)** (Impact: 43.6)
    * *Intent:* /** * Processing rate for ship element * * @param \Magento\Framework\Simplexml\Element $shipElement ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 396 instances
* *State Mutation (weighted view):* 1396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 604`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 92`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 35):` GuzzleHttp\Exception\GuzzleException, Laminas\Http\Client, Magento\CatalogInventory\Api\StockRegistryInterface, Magento\Directory\Helper\Data, Magento\Directory\Model\CountryFactory, Magento\Directory\Model\CurrencyFactory, Magento\Directory\Model\RegionFactory, Magento\Framework\App\Config\ScopeConfigInterface...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/web/requirejs/require.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.162)
- **Top Global Matches:** file_cluster_6: 8.162, file_cluster_4: 8.51, file_cluster_12: 15.647
- **Magnitude:** 2076.44 | **LOC:** 2180 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (75.0%)
- **Documentation Coverage:** 67.0886% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newContext` **(Compute Cores)** (Impact: 473.1)
  * `normalize` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* /** * Given a relative module name, like ./something, normalize it to * a real name that can be mapp...
  * `makeRequire` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `makeModuleMap` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* * Creates a module mapping that includes plugin prefix, module * name, and path. If parentModuleMap ...
  * `configure` **(Compute Cores)** (Impact: 39.4)
    * *Intent:* /** * Set a configuration for the context. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 232 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 770
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 306`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/code/Magento/CatalogImportExport/Model/Import/Product.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.348)
- **Top Global Matches:** file_cluster_12: 7.348, file_cluster_4: 7.506, file_cluster_16: 8.209
- **Magnitude:** 2020.9 | **LOC:** 3680 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **33**; blast radius 0.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (36.5%), Connectivity (formerly Api Exposure) (23.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `saveProductMediaGalleryPhase` **(Many-Argument Workhorses)** (Impact: 114.1)
    * *Intent:* * @param int $rowNum * @param array $rowData * @param int $storeId * @param array $existingImages * ...
  * `saveProductAttributesPhase` **(Many-Argument Workhorses)** (Impact: 85.7)
    * *Intent:* /** * In _saveProducts loop, save product's attributes * * @param array $rowData * @param int $rowSc...
  * `validateRow` **(Many-Argument Workhorses)** (Impact: 66.3)
    * *Intent:* /** * Validate data row. * * @param array $rowData * @param int $rowNum * @return boolean * @Suppres...
  * `_saveProducts` **(I/O & Config Routines)** (Impact: 21.5)
    * *Intent:* /** * Gather and save information about product entities. * * FIXME: Reduce nesting level * * @retur...
  * `formatStockDataForRow` **(Stateful Encapsulated Methods)** (Impact: 21.1)
    * *Intent:* /** * Format row data to DB compatible values. * * @param array $rowData * @return array */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 328 instances
* *State Mutation (weighted view):* 1098
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 323`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 442`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 208`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.192
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 38):` Magento\AwsS3\Driver\AwsS3, Magento\CatalogImportExport\Model\Import\Product\ImageTypeProcessor, Magento\CatalogImportExport\Model\Import\Product\LinkProcessor, Magento\CatalogImportExport\Model\Import\Product\MediaGalleryProcessor, Magento\CatalogImportExport\Model\Import\Product\RowValidatorInterface, Magento\CatalogImportExport\Model\Import\Product\Skip, Magento\CatalogImportExport\Model\Import\Product\SkuStorage, Magento\CatalogImportExport\Model\Import\Product\StatusProcessor...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `app/code/Magento/Dhl/Model/Carrier.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.882)
- **Top Global Matches:** file_cluster_6: 6.882, file_cluster_4: 8.168, file_cluster_12: 15.151
- **Magnitude:** 1912.1 | **LOC:** 2939 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **55**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (36.5%), Connectivity (formerly Api Exposure) (14.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__construct` **(Many-Argument Workhorses)** (Impact: 58.1)
    * *Intent:* * @param Reader $configReader * @param StoreManagerInterface $storeManager * @param StringUtils $str...
  * `_parseXmlTrackingResponse` **(Defensive Guards)** (Impact: 52.7)
    * *Intent:* /** * Parse xml tracking response * * @param string[] $trackings * @param string $response * @return...
  * `_parseRestTrackingResponse` **(Defensive Guards)** (Impact: 43.7)
    * *Intent:* /** * @param string[] $trackings * @param string $response * @return void * @SuppressWarnings(PHPMD....
  * `_addRestRate` **(Defensive Guards)** (Impact: 43.4)
    * *Intent:* /** * DHL Quote Data calculating rates * * @param array $product * @param array $exchangeRates * @re...
  * `_doShipmentRequestRest` **(I/O & Config Routines)** (Impact: 37.1)
    * *Intent:* /** * DHL Shipment label API * * @return DataObject * @throws LocalizedException * @throws Throwable...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 316 instances
* *State Mutation (weighted view):* 1133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 288`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 501`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 122`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 48):` DATE_RFC3339, Exception, Laminas\Http\Request, Magento\CatalogInventory\Api\StockRegistryInterface, Magento\Catalog\Model\Product\Type, Magento\Dhl\Model\Validator\XmlValidator, Magento\Directory\Helper\Data, Magento\Directory\Model\CountryFactory...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/web/underscore.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.235)
- **Top Global Matches:** file_cluster_12: 8.235, file_cluster_15: 8.49, file_cluster_10: 9.421
- **Magnitude:** 1807.38 | **LOC:** 2085 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deepEq` **(Many-Argument Workhorses)** (Impact: 110.3)
    * *Intent:* // Internal recursive comparison function for `_.isEqual`.
  * `createIndexFinder` **(Compute Cores)** (Impact: 35.2)
    * *Intent:* // Internal function to generate the `_.indexOf` and `_.lastIndexOf` functions.
  * `uniq` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* // Produce a duplicate-free version of the array. If the array has already // been sorted, you have ...
  * `template` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* // JavaScript micro-templating, similar to John Resig's implementation. // Underscore templating han...
  * `throttle` **(Compute Cores)** (Impact: 28.0)
    * *Intent:* // Returns a function, that, when invoked, will only be triggered at most once // during a given win...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 248 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 775
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 510`, Calls & Signatures With Arguments `args: 185`, Function Declarations `func_start: 131`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 279`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/web/prototype/window.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.837)
- **Top Global Matches:** file_cluster_4: 7.837, file_cluster_15: 9.365, file_cluster_10: 9.626
- **Magnitude:** 1738.0 | **LOC:** 1851 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(I/O & Config Routines)** (Impact: 41.0)
    * *Intent:* // Constructor // Available parameters : className, blurClassName, title, minWidth, minHeight, maxWi...
  * `setSize` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* // Sets window size
  * `_openDialog` **(Compute Cores)** (Impact: 35.0)
  * `getPageSize` **(Compute Cores)** (Impact: 29.5)
    * *Intent:* // // getPageSize() // Returns array with page width, height and window width, height // Core code f...
  * `_initDrag` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* // initDrag event
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 262 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 857
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 110`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 333`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/web/jquery/spectrum/spectrum.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.704)
- **Top Global Matches:** file_cluster_4: 7.704, file_cluster_15: 9.649, file_cluster_11: 10.674
- **Magnitude:** 1736.18 | **LOC:** 2338 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.012; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%)
- **Documentation Coverage:** 88.7417% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spectrum` **(Many-Argument Workhorses)** (Impact: 273.9)
  * `draggable` **(Many-Argument Workhorses)** (Impact: 53.5)
    * *Intent:* /** * Lightweight drag helper. Handles containment within the element, so that * when dragging, the ...
  * `initialize` **(I/O & Config Routines)** (Impact: 50.1)
  * `toString` **(Compute Cores)** (Impact: 31.8)
  * `inputToRGB` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* // Possible string inputs: // // "red" // "#f00" or "f00" // "#ff0000" or "ff0000" // "#ff000000" or...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 175 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 132`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 277`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` jquery
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/code/Magento/Sales/Model/Order.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_15: 6.238, file_cluster_11: 6.467, file_cluster_12: 6.514
- **Magnitude:** 1648.06 | **LOC:** 4738 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **416** in-repo importer(s); it depends on **44**; blast radius 0.68; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (98.9%), Guard Balance (formerly Safety Score) (57.2%), Complexity Load (formerly Cognitive Load) (22.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `registerCancellation` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* /** * Prepare order totals to cancellation * * @param string $comment * @param bool $graceful * @ret...
  * `_canReorder` **(Stateful Encapsulated Methods)** (Impact: 15.9)
    * *Intent:* /** * Retrieve order reorder availability * * @param bool $ignoreSalable * @return bool * @SuppressW...
  * `canCancel` **(I/O & Config Routines)** (Impact: 14.8)
    * *Intent:* /** * Retrieve order cancel availability * * @return bool * @SuppressWarnings(PHPMD.CyclomaticComple...
  * `canCreditmemoForZeroTotal` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* /** * Retrieve credit memo for zero total availability. * * @param float $totalRefundable * @return ...
  * `getCustomerName` **(I/O & Config Routines)** (Impact: 12.2)
    * *Intent:* /** * Get customer name * * @return string * @SuppressWarnings(PHPMD.CyclomaticComplexity) */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 887`, Calls & Signatures With Arguments `args: 375`, Function Declarations `func_start: 375`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 177`
* *Architecture:* Public / Exported Surface `api: 384`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 425`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.68
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 48):` Magento\Catalog\Api\ProductRepositoryInterface, Magento\Catalog\Model\Product\Type, Magento\Catalog\Model\Product\Visibility, Magento\Config\Model\Config\Source\Nooptreq, Magento\Directory\Model\Currency, Magento\Directory\Model\CurrencyFactory, Magento\Directory\Model\RegionFactory, Magento\Directory\Model\ResourceModel\Region...
  * `Imported By (In-Degree: 416):` (Excluded from Brief to save tokens)

### `app/code/Magento/CatalogImportExport/Model/Import/Product/Option.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.66)
- **Top Global Matches:** file_cluster_16: 7.66, file_cluster_12: 8.188, file_cluster_9: 8.218
- **Magnitude:** 1481.74 | **LOC:** 2252 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (38.6%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__construct` **(Many-Argument Workhorses)** (Impact: 59.3)
    * *Intent:* * @param ProductFactory $productFactory * @param CollectionFactory $optionColFactory * @param Collec...
  * `_getSpecificTypeData` **(Stateful Encapsulated Methods)** (Impact: 29.4)
    * *Intent:* /** * Retrieve specific type data * * @param array $rowData * @param int $optionTypeId * @param bool...
  * `_importData` **(I/O & Config Routines)** (Impact: 26.6)
    * *Intent:* /** * Import data rows. * * Additional store view data (option titles) will be sought in store view ...
  * `_parseCustomOptions` **(Defensive Guards)** (Impact: 22.6)
    * *Intent:* /** * Parse custom options string to inner format. * * @param array $rowData * @return array * @Supp...
  * `_collectOptionTypeData` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* * Collect custom option type data to import * * @param array $rowData * @param int &$prevOptionId * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 750
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 286`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 110`, Documentation Blocks `doc: 112`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` Magento\CatalogImportExport\Model\Import\Product, Magento\Catalog\Api\Data\ProductInterface, Magento\Catalog\Model\ProductFactory, Magento\Catalog\Model\ResourceModel\Product\Option\CollectionFactory, Magento\Catalog\Model\ResourceModel\Product\Option\Value\Collection, Magento\Catalog\Model\ResourceModel\Product\Option\Value\CollectionFactory, Magento\Framework\App\Config\ScopeConfigInterface, Magento\Framework\App\ObjectManager...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/code/Magento/Catalog/Model/ResourceModel/Product/Collection.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.631)
- **Top Global Matches:** file_cluster_12: 6.631, file_cluster_16: 7.258, file_cluster_15: 7.671
- **Magnitude:** 1462.46 | **LOC:** 2584 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **323** in-repo importer(s); it depends on **19**; blast radius 1.316; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.9%), Connectivity (formerly Api Exposure) (50.1%), Complexity Load (formerly Cognitive Load) (36.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__construct` **(Many-Argument Workhorses)** (Impact: 113.2)
    * *Intent:* * @param ProductLimitationFactory|null $productLimitationFactory * @param MetadataPool|null $metadat...
  * `addAttributeToSort` **(Defensive Guards)** (Impact: 32.2)
    * *Intent:* /** * Add attribute to sort order * * @param string $attribute * @param string $dir * @return $this ...
  * `addAttributeToFilter` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* /** * Add attribute to filter * * @param \Magento\Eav\Model\Entity\Attribute\AbstractAttribute|strin...
  * `_productLimitationPrice` **(Many-Argument Workhorses)** (Impact: 20.9)
    * *Intent:* /** * Join Product Price Table with left-join possibility * * @param bool $joinLeft * @return $this ...
  * `addIdFilter` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* /** * Add collection filters by identifiers * * @param mixed $productId * @param boolean $exclude * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 207 instances
* *State Mutation (weighted view):* 753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 339`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 146`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.316
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 32):` Magento\CatalogUrlRewrite\Model\ProductUrlRewriteGenerator, Magento\CatalogUrlRewrite\Model\Storage\DbStorage, Magento\Catalog\Api\Data\CategoryInterface, Magento\Catalog\Api\Data\ProductInterface, Magento\Catalog\Model\Indexer\Category\Product\TableMaintainer, Magento\Catalog\Model\Indexer\Product\Price\PriceTableResolver, Magento\Catalog\Model\Product\Attribute\Source\Status, Magento\Catalog\Model\Product\Gallery\ReadHandler...
  * `Imported By (In-Degree: 323):` (Excluded from Brief to save tokens)

### `app/code/Magento/CatalogImportExport/Model/Export/Product.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.756)
- **Top Global Matches:** file_cluster_16: 6.756, file_cluster_4: 7.031, file_cluster_12: 7.954
- **Magnitude:** 1408.44 | **LOC:** 2366 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 0.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.7%), Complexity Load (formerly Cognitive Load) (35.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `appendMultirowData` **(Many-Argument Workhorses)** (Impact: 56.8)
    * *Intent:* /** * Append multi row data * * @param array $dataRow * @param array $multiRawData * @return array *...
  * `collectRawData` **(I/O & Config Routines)** (Impact: 30.9)
    * *Intent:* /** * Collect export data for all products * * @return array * @SuppressWarnings(PHPMD.CyclomaticCom...
  * `__construct` **(Many-Argument Workhorses)** (Impact: 25.4)
    * *Intent:* * @param \Magento\Eav\Model\ResourceModel\Entity\Attribute\Set\CollectionFactory $attrSetColFactory ...
  * `getCustomOptionsData` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* /** * Collect custom options data for products that will be exported. * * Option name and type will ...
  * `capItemsPerPageByAttributeCount` **(Stateful Encapsulated Methods)** (Impact: 17.6)
    * *Intent:* /** * Cap page size for large attribute sets to keep EAV load queries controllable * * @param int $i...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 251 instances
* *State Mutation (weighted view):* 882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 380`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 121`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 16):` Magento\CatalogImportExport\Model\Import\Product, Magento\CatalogImportExport\Model\Import\Product\CategoryProcessor, Magento\CatalogInventory\Api\StockConfigurationInterface, Magento\Catalog\Model\Product, Magento\Catalog\Model\ResourceModel\Product\Option\Collection, Magento\Eav\Model\Entity\Attribute\ScopedAttributeInterface, Magento\Eav\Model\Entity\Collection\AbstractCollection, Magento\Framework\App\ObjectManager...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `app/code/Magento/Sales/view/adminhtml/web/order/create/scripts.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.09)
- **Top Global Matches:** file_cluster_4: 7.09, file_cluster_15: 9.83, file_cluster_10: 10.161
- **Magnitude:** 1408.16 | **LOC:** 1670 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Guard Balance (formerly Safety Score) (69.5%), Debt Markers (formerly Tech Debt) (60.4%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `productGridRowClick` **(Compute Cores)** (Impact: 57.3)
  * `fillAddressFields` **(Compute Cores)** (Impact: 40.7)
  * `getPriceFields` **(Compute Cores)** (Impact: 35.9)
  * `changeAddressField` **(Compute Cores)** (Impact: 30.3)
    * *Intent:* /** * Triggers on each form's element changes. * */
  * `productGridCheckboxCheck` **(Compute Cores)** (Impact: 29.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 169 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 569
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 108`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 231`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/code/Magento/Usps/Model/Carrier.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.459)
- **Top Global Matches:** file_cluster_6: 6.459, file_cluster_4: 9.786, file_cluster_8: 16.25
- **Magnitude:** 1342.38 | **LOC:** 2538 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 0.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.1%), Complexity Load (formerly Cognitive Load) (41.4%), Connectivity (formerly Api Exposure) (33.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formIntlShipmentRequest` **(Many-Argument Workhorses)** (Impact: 74.5)
    * *Intent:* /** * Form XML for international shipment request * As integration guide it is important to follow a...
  * `setRequest` **(Compute Cores)** (Impact: 45.8)
    * *Intent:* /** * Prepare and set request to this instance * * @param \Magento\Quote\Model\Quote\Address\RateReq...
  * `_formUsSignatureConfirmationShipmentRequest` **(Many-Argument Workhorses)** (Impact: 42.0)
    * *Intent:* /** * Form XML for US Signature Confirmation request * As integration guide it is important to follo...
  * `_parseXmlResponse` **(Defensive Guards)** (Impact: 39.5)
    * *Intent:* /** * Parse calculated rates * * @param string $response * @return Result * @link http://www.usps.co...
  * `__construct` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* * @param \Magento\Shipping\Helper\Carrier $carrierHelper * @param \Magento\Catalog\Model\ResourceMod...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 292`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 76`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` Magento\Framework\App\ObjectManager, Magento\Framework\Async\CallbackDeferred, Magento\Framework\DataObject, Magento\Framework\Exception\LocalizedException, Magento\Framework\HTTP\AsyncClientInterface, Magento\Framework\HTTP\AsyncClient\HttpException, Magento\Framework\HTTP\AsyncClient\Request, Magento\Framework\HTTP\LaminasClient...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib/web/vimeo/player.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.156)
- **Top Global Matches:** file_cluster_12: 8.156, file_cluster_4: 9.183, file_cluster_15: 9.546
- **Magnitude:** 1325.36 | **LOC:** 2520 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%)
- **Documentation Coverage:** 58.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Player` **(I/O & Config Routines)** (Impact: 138.7)
  * `DEF` **(I/O & Config Routines)** (Impact: 68.0)
  * `Player` **(Compute Cores)** (Impact: 53.2)
    * *Intent:* /** * Create a Player. * * player iframe, and id, or a jQuery object. */
  * `WeakMap` **(I/O & Config Routines)** (Impact: 22.0)
  * `destroy` **(I/O & Config Routines)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 93 instances
* *Async & Concurrency (weighted view):* 108
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 220`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 127`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 130`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/internal/Magento/Framework/App/Utility/Files.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.765)
- **Top Global Matches:** file_cluster_12: 5.765, file_cluster_16: 8.644, file_cluster_7: 9.084
- **Magnitude:** 1325.06 | **LOC:** 1723 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **75** in-repo importer(s); it depends on **9**; blast radius 0.271; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.8%), Connectivity (formerly Api Exposure) (51.5%), Complexity Load (formerly Cognitive Load) (37.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `accumulateThemeStaticFiles` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* /** * Accumulate files from themes * * @param string $area * @param string $locale * @param string $...
  * `classFileExists` **(Compute Cores)** (Impact: 21.9)
    * *Intent:* /** * Check if specified class exists * * @param string $class * @param string &$path * @return bool...
  * `collectModuleLayoutFiles` **(Stateful Encapsulated Methods)** (Impact: 20.8)
    * *Intent:* /** * Collect layout files from modules * * @param array $params * @param string $location * @return...
  * `collectThemeLayoutFiles` **(Stateful Encapsulated Methods)** (Impact: 18.9)
    * *Intent:* /** * Collect layout files from themes * * @param array $params * @param string $location * @return ...
  * `readLists` **(Defensive Guards)** (Impact: 18.0)
    * *Intent:* /** * Read all text files by specified glob pattern and combine them into an array of valid files/di...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 750
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 296`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 43`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 72`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.271
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 9):` Magento\Framework\App\ObjectManager, Magento\Framework\Component\ComponentFile, Magento\Framework\Component\ComponentRegistrar, Magento\Framework\Component\DirSearch, Magento\Framework\Exception\LocalizedException, Magento\Framework\Filesystem\Glob, Magento\Framework\Serialize\Serializer\Json, Magento\Framework\View\Design\Theme\ThemePackage...
  * `Imported By (In-Degree: 75):` (Excluded from Brief to save tokens)

### `app/code/Magento/Sales/Model/AdminOrder/Create.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.247)
- **Top Global Matches:** file_cluster_4: 6.247, file_cluster_16: 8.248, file_cluster_12: 8.508
- **Magnitude:** 1317.7 | **LOC:** 2434 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **18**; blast radius 0.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.3%), Complexity Load (formerly Cognitive Load) (37.0%), Connectivity (formerly Api Exposure) (28.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `moveQuoteItem` **(Many-Argument Workhorses)** (Impact: 71.0)
    * *Intent:* /** * Move quote item to another items list * * @param int|\Magento\Quote\Model\Quote\Item $item * @...
  * `initFromOrder` **(Compute Cores)** (Impact: 28.5)
    * *Intent:* /** * Initialize creation data from existing order * * @param \Magento\Sales\Model\Order $order * @r...
  * `applySidebarData` **(Defensive Guards)** (Impact: 28.4)
    * *Intent:* /** * Handle data sent from sidebar * * @param array $data * @return $this * @throws \Magento\Framew...
  * `_prepareCustomerAddress` **(Stateful Encapsulated Methods)** (Impact: 25.0)
    * *Intent:* /** * Create customer address and save it in the quote so that it can be used to persist later. * * ...
  * `_setQuoteAddress` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* /** * Set and validate Quote address * * All errors added to _errors * * @param \Magento\Quote\Model...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 211 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 701
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 279`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 127`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` Magento\Customer\Api\AddressMetadataInterface, Magento\Customer\Api\Data\AttributeMetadataInterface, Magento\Customer\Model\Metadata\Form, Magento\Framework\Api\ExtensibleDataObjectConverter, Magento\Framework\App\ObjectManager, Magento\Framework\App\Request\Http, Magento\Framework\Exception\LocalizedException, Magento\Payment\Model\Checks\SpecificationFactory...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `app/code/Magento/Quote/Model/Quote.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_12: 6.479, file_cluster_15: 7.476, file_cluster_4: 7.903
- **Magnitude:** 1302.92 | **LOC:** 2736 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **392** in-repo importer(s); it depends on **15**; blast radius 0.759; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (79.3%), Guard Balance (formerly Safety Score) (66.6%), Complexity Load (formerly Cognitive Load) (37.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addProduct` **(Many-Argument Workhorses)** (Impact: 46.6)
    * *Intent:* /** * Add product. Returns error message if product type instance can't prepare product. * * @param ...
  * `updateItem` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* * - 'files_prefix': string[a-z0-9_] - prefix that was added at frontend to names of file options (fi...
  * `validateMinimumAmount` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* /** * Validate minimum amount. * * @param bool $multishipping * @return bool * @SuppressWarnings(PHP...
  * `removeErrorInfosByParams` **(Compute Cores)** (Impact: 22.5)
    * *Intent:* /** * Removes error infos, that have parameters equal to passed in $params. * $params can have follo...
  * `assignCustomerWithAddressChange` **(Defensive Guards)** (Impact: 22.2)
    * *Intent:* /** * Assign customer model to quote with billing and shipping address change * * @param \Magento\Cu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 562
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 224`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 186`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.759
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 20):` Magento\Catalog\Model\Product\Attribute\Source\Status, Magento\Customer\Api\Data\CustomerInterface, Magento\Customer\Api\Data\GroupInterface, Magento\Directory\Model\AllowedCountries, Magento\Framework\Api\AttributeValueFactory, Magento\Framework\Api\ExtensionAttribute\JoinProcessorInterface, Magento\Framework\App\ObjectManager, Magento\Framework\DataObject...
  * `Imported By (In-Degree: 392):` (Excluded from Brief to save tokens)

### `lib/web/jquery/ui-modules/widgets/sortable.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.081)
- **Top Global Matches:** file_cluster_6: 7.081, file_cluster_8: 12.664, file_cluster_4: 13.396
- **Magnitude:** 1233.82 | **LOC:** 1609 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_clear` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `_contactContainers` **(Compute Cores)** (Impact: 48.5)
  * `_mouseStart` **(Many-Argument Workhorses)** (Impact: 48.1)
  * `_generatePosition` **(Compute Cores)** (Impact: 42.1)
  * `_mouseDrag` **(Compute Cores)** (Impact: 37.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 160 instances
* *State Mutation (weighted view):* 531
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 46`
* *Risk/State:* State Mutation `state_mutation: 211`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/code/Magento/Sales/Api/Data/OrderInterface.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_17: 6.238, file_cluster_15: 6.977, file_cluster_2: 6.98
- **Magnitude:** 1162.12 | **LOC:** 2630 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **218** in-repo importer(s); blast radius 0.469; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (3.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 274`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 274`
* *Defense:* Documentation Blocks `doc: 277`, Immutability (const/readonly/final) `immutability_locks: 136`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.469
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 218):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `app/code/Magento/Payment/Test/Unit/Model/PaymentMethodListTest.php` (PHP) | Magnitude: 65.74 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 18), Test Assertions (test: 16)
- `app/code/Magento/Vault/view/frontend/web/js/view/payment/method-renderer/vault.js` (JAVASCRIPT) | Magnitude: 21.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 14), Documentation Blocks (doc: 14)
- `app/code/Magento/Checkout/view/frontend/web/js/view/billing-address/list.js` (JAVASCRIPT) | Magnitude: 12.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8), Closures & Lambdas (closures: 8)
- `app/code/Magento/Authorization/Test/Unit/Model/Acl/Loader/MissingDeclineRuleTest.php` (PHP) | Magnitude: 17.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 12), State Mutation (state_mutation: 10)
- `dev/tests/integration/testsuite/Magento/Swatches/_files/swatch_attribute.php` (PHP) | Magnitude: 34.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `app/code/Magento/ConfigurableProduct/Test/Unit/Model/Plugin/PriceBackendTest.php` (PHP) | Magnitude: 14.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 9), Documentation Blocks (doc: 7)
- `dev/tests/static/framework/tests/unit/testsuite/Magento/TestFramework/Dependency/VirtualType/VirtualTypeMapperTest.php` (PHP) | Magnitude: 44.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Documentation Blocks (doc: 10), Calls & Signatures With Arguments (args: 9)
- `app/code/Magento/Catalog/Helper/Product/Flat/Indexer.php` (PHP) | Magnitude: 204.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 298), State Mutation (state_mutation: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Documentation Blocks (doc: 40)
- `app/code/Magento/Config/Test/Unit/Model/Config/Structure/ConcealInProductionConfigListTest.php` (PHP) | Magnitude: 18.38 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 9), Documentation Blocks (doc: 8)
- `app/code/Magento/Search/Test/Unit/Model/Search/PageSizeProviderTest.php` (PHP) | Magnitude: 10.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 7), Documentation Blocks (doc: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/web/mage/validation.js` (JAVASCRIPT) | Magnitude: 945.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1637), State Mutation (state_mutation: 268), Variable Declarations (core_var_decl: 248), Structural Keywords (return/def/void/export) (structural_boundaries: 246)
- `app/code/Magento/Store/Test/Unit/Model/Config/Processor/PlaceholderTest.php` (PHP) | Magnitude: 13.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 6), State Mutation (state_mutation: 4)
- `app/code/Magento/Variable/Ui/Component/VariablesDataProvider.php` (PHP) | Magnitude: 46.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 8)
- `app/code/Magento/Developer/Model/XmlCatalog/Format/VsCode.php` (PHP) | Magnitude: 61.68 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), State Mutation (state_mutation: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Documentation Blocks (doc: 10)
- `app/code/Magento/Eav/Model/AttributeSetRepository.php` (PHP) | Magnitude: 64.78 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Documentation Blocks (doc: 20), State Mutation (state_mutation: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `app/code/Magento/Payment/Test/Unit/Model/Checks/CanUseForCurrencyTest.php` (PHP) | Magnitude: 11.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Test Assertions (test: 8), Imports & Includes (import: 6)
- `dev/tests/integration/testsuite/Magento/CatalogSearch/Controller/Result/IndexTest.php` (PHP) | Magnitude: 6.82 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 4), Calls & Signatures With Arguments (args: 2)
- `lib/internal/Magento/Framework/Data/Test/Unit/Form/FormKey/ValidatorTest.php` (PHP) | Magnitude: 11.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Test Assertions (test: 8), Documentation Blocks (doc: 6)
- `app/code/Magento/Directory/Test/Unit/Block/CurrencyTest.php` (PHP) | Magnitude: 16.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 10), Test Assertions (test: 9)
- `app/code/Magento/Catalog/Test/Unit/Controller/Adminhtml/Category/Image/UploadTest.php` (PHP) | Magnitude: 13.68 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 9), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `app/code/Magento/Reports/view/adminhtml/templates/store/switcher.phtml` (PHP) | Magnitude: 27.52 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), UI Components (ui_framework: 10), Branches & Conditionals (branch: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5)
- `setup/src/Magento/Setup/Test/Unit/Module/Di/Code/Scanner/XmlScannerTest.php` (PHP) | Magnitude: 27.48 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 11), State Mutation (state_mutation: 10)
- `app/code/Magento/Sales/view/adminhtml/templates/order/create/totals/default.phtml` (PHP) | Magnitude: 15.4 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), UI Components (ui_framework: 6), Branches & Conditionals (branch: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `app/code/Magento/SendFriend/Model/SendFriend.php` (PHP) | Magnitude: 295.84 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), State Mutation (state_mutation: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 40)
- `app/code/Magento/Catalog/Model/Category/Attribute/Backend/LayoutUpdate.php` (PHP) | Magnitude: 6.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 9), Documentation Blocks (doc: 5), Imports & Includes (import: 4)
- `app/code/Magento/Catalog/Model/Product/Attribute/Backend/LayoutUpdate.php` (PHP) | Magnitude: 6.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 9), Documentation Blocks (doc: 5), Imports & Includes (import: 4)
- `app/code/Magento/Tax/Controller/Adminhtml/Rule.php` (PHP) | Magnitude: 29.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Documentation Blocks (doc: 9), Branches & Conditionals (branch: 8)
- `app/code/Magento/Quote/Model/ResourceModel/Quote/Payment/Collection.php` (PHP) | Magnitude: 23.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `app/code/Magento/Sales/Test/Unit/Controller/Adminhtml/Order/Create/LoadBlockTest.php` (PHP) | Magnitude: 111.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Test Assertions (test: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 65), State Mutation (state_mutation: 53)
- `app/code/Magento/GiftMessage/Test/Unit/Model/GuestCartRepositoryTest.php` (PHP) | Magnitude: 22.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 14), State Mutation (state_mutation: 13)
- `app/code/Magento/ConfigurableProduct/Test/Unit/Ui/DataProvider/AttributesTest.php` (PHP) | Magnitude: 11.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 9), Imports & Includes (import: 8)
- `app/code/Magento/Shipping/Model/Shipping/LabelGenerator.php` (PHP) | Magnitude: 104.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 14)
- `app/code/Magento/NewRelicReporting/Test/Unit/Model/Observer/ReportProductDeletedToNewRelicTest.php` (PHP) | Magnitude: 13.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Documentation Blocks (doc: 9), Test Assertions (test: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `app/code/Magento/Customer/Model/AuthenticationInterface.php` (PHP) | Magnitude: 32.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `dev/tests/integration/testsuite/Magento/GraphQl/Tax/_files/tax_rule_for_region_1_rollback.php` (PHP) | Magnitude: 24.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 11), State Mutation (state_mutation: 9), Documentation Blocks (doc: 7)
- `dev/tests/integration/testsuite/Magento/GraphQl/Tax/_files/tax_rule_for_region_al_rollback.php` (PHP) | Magnitude: 24.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 11), State Mutation (state_mutation: 9), Documentation Blocks (doc: 7)
- `dev/tests/integration/testsuite/Magento/GraphQl/Tax/_files/tax_rule_for_region_with_translated_titles_rollback.php` (PHP) | Magnitude: 24.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 11), State Mutation (state_mutation: 9), Documentation Blocks (doc: 7)
- `lib/internal/Magento/Framework/App/Test/Unit/Action/ActionTest.php` (PHP) | Magnitude: 23.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 14), Imports & Includes (import: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `app/code/Magento/Bundle/Plugin/Framework/Data/Form/Element/FieldsetPlugin.php` (PHP) | Magnitude: 17.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 4), Documentation Blocks (doc: 4)
- `dev/tests/api-functional/testsuite/Magento/GraphQl/Customer/ConfirmEmailTest.php` (PHP) | Magnitude: 14.78 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Documentation Blocks (doc: 7), Imports & Includes (import: 6)
- `app/code/Magento/Ui/view/base/web/templates/grid/cells/multiselect.html` (HTML) | Magnitude: 15.22 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Calls & Signatures With Arguments (args: 4), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `app/code/Magento/AdvancedSearch/Test/Unit/Controller/Adminhtml/Search/System/Config/TestConnectionTest.php` (PHP) | Magnitude: 27.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Test Assertions (test: 20), State Mutation (state_mutation: 13)
- `app/code/Magento/Customer/Test/Unit/Model/FileProcessorTest.php` (PHP) | Magnitude: 153.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 382), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Test Assertions (test: 46)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `app/code/Magento/Paypal/Test/Unit/Model/Payflow/TransparentTest.php` (PHP) | Magnitude: 128.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 77), State Mutation (state_mutation: 31), Imports & Includes (import: 28)
- `app/code/Magento/Catalog/Model/Product/Gallery/CreateHandler.php` (PHP) | Magnitude: 576.02 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 477), State Mutation (state_mutation: 105), Branches & Conditionals (branch: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 85)
- `app/code/Magento/Email/Block/Adminhtml/Template/Edit.php` (PHP) | Magnitude: 195.12 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Structural Keywords (return/def/void/export) (structural_boundaries: 56), State Mutation (state_mutation: 50), Documentation Blocks (doc: 35)
- `lib/web/mage/tabs.js` (JAVASCRIPT) | Magnitude: 158.3 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Variable Declarations (core_var_decl: 30), Calls & Signatures With Arguments (args: 28), Closures & Lambdas (closures: 28)
- `app/code/Magento/Rule/view/adminhtml/web/rules.js` (JAVASCRIPT) | Magnitude: 318.86 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 332), Branches & Conditionals (branch: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 62)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `app/code/Magento/Webapi/Model/ServiceMetadata.php` (PHP) | Magnitude: 245.6 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), State Mutation (state_mutation: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Branches & Conditionals (branch: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `app/code/Magento/Theme/Test/Unit/Model/Data/Design/ConfigFactoryTest.php` (PHP) | Magnitude: 61.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 271), Test Assertions (test: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 35), State Mutation (state_mutation: 24)
- `app/code/Magento/Bundle/Model/Product/Attribute/Source/Shipment/Type.php` (PHP) | Magnitude: 12.68 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 4), Branches & Conditionals (branch: 3)
- `app/code/Magento/Backend/view/adminhtml/templates/widget/form/renderer/fieldset.phtml` (PHP) | Magnitude: 41.56 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), UI Components (ui_framework: 30), Branches & Conditionals (branch: 26), Short-Circuit Boolean Operators (short_circuit: 13)
- `app/code/Magento/Paypal/Helper/Backend.php` (PHP) | Magnitude: 24.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 7), Documentation Blocks (doc: 7)
- `app/code/Magento/ProductVideo/view/adminhtml/templates/product/edit/slideout/form/renderer/fieldset/switcher.phtml` (PHP) | Magnitude: 37.8 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), UI Components (ui_framework: 14), Branches & Conditionals (branch: 12), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/internal/Magento/Framework/Filesystem/Directory/PathValidator.php` (PHP) | Magnitude: 37.82 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6), Documentation Blocks (doc: 5)
- `app/code/Magento/GiftMessageGraphQl/Model/Resolver/Cart/Item/GiftMessage.php` (PHP) | Magnitude: 43.28 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 10), Branches & Conditionals (branch: 9)
- `app/code/Magento/Ui/Component/Filters/Type/Input.php` (PHP) | Magnitude: 48.46 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), State Mutation (state_mutation: 12), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `lib/internal/Magento/Framework/View/Element/Text/TextList/Link.php` (PHP) | Magnitude: 22.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 6), Documentation Blocks (doc: 4)
- `lib/internal/Magento/Framework/GraphQl/Config/Element/ArgumentFactory.php` (PHP) | Magnitude: 19.04 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Defensive Checks (assert/try/guards) (safety: 9), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `app/code/Magento/Ups/Model/Carrier.php` -> **Rajesh Kumar** (100.0% isolated ownership) | Magnitude: 2195.12
- `app/code/Magento/CatalogImportExport/Model/Import/Product.php` -> **Rajesh Kumar** (100.0% isolated ownership) | Magnitude: 2020.9
- `app/code/Magento/Sales/Model/Order.php` -> **Rajesh Kumar** (100.0% isolated ownership) | Magnitude: 1648.06
- `app/code/Magento/CatalogImportExport/Model/Import/Product/Option.php` -> **Rajesh Kumar** (100.0% isolated ownership) | Magnitude: 1481.74
- `app/code/Magento/Catalog/Model/ResourceModel/Product/Collection.php` -> **Rajesh Kumar** (100.0% isolated ownership) | Magnitude: 1462.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `dev/tests/integration/testsuite/Magento/Framework/Session/SessionManagerTest.php` -> **Severity: 740.205** (Blast Radius: 10.31 * Doc Risk: 71.7949%)
- `lib/internal/Magento/Framework/Code/Test/Unit/Generator/DefinedClassesTest.php` -> **Severity: 9.133** (Blast Radius: 0.137 * Doc Risk: 66.6667%)
- `app/code/Magento/Captcha/Test/Unit/Cron/DeleteExpiredImagesTest.php` -> **Severity: 4.886** (Blast Radius: 0.114 * Doc Risk: 42.8571%)
- `dev/tests/integration/testsuite/Magento/GraphQlCache/Controller/AbstractGraphqlCacheTest.php` -> **Severity: 3.866** (Blast Radius: 0.059 * Doc Risk: 65.5172%)
- `app/code/Magento/Integration/Api/Data/UserToken.php` -> **Severity: 3.733** (Blast Radius: 0.056 * Doc Risk: 66.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 242 literal sites + 2 sites through wrappers = 244
- **`panics_and_aborts`:** 5145 literal sites + 1 sites through wrappers = 5146

- `limit` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `app/code/Magento/Checkout/Model/CaptchaPaymentProcessingRateLimiter.php`
- `setLocalStorageItem` (function, debug_prints, primitive): 1 call sites in 1 files -- `app/code/Magento/Catalog/view/frontend/web/js/product/storage/data-storage.js`
- `setLocalStorageItem` (function, debug_prints, primitive): 1 call sites in 1 files -- `app/code/Magento/Catalog/view/frontend/web/js/product/storage/ids-storage.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 455264 call pairs -- scoped 28.8%, unique 0.4%, ambiguous 29.0%, external 41.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| php | 417862 | 30.9% | 0.4% | 31.1% | 37.7% |
| javascript | 37396 | 5.6% | 0.0% | 5.8% | 88.6% |
| html | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 21137 source files by call graph, 0 headers by include count, 19153 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `setup/src/Magento/Setup/Test/Unit/Module/Di/_files/app/code/Magento/SomeModule/Model/DoubleColon.php` | 4907 | 15492 | 1608 |
| `lib/internal/Magento/Framework/TestFramework/Unit/Helper/MockCreationTrait.php` | 1273 | 1981 | 322 |
| `lib/internal/Magento/Framework/Exception/LocalizedException.php` | 909 (+24 possible) | 1214 | 925 |
| `lib/internal/Magento/Framework/DB/Select.php` | 591 (+34 possible) | 1053 | 821 |
| `lib/internal/Magento/Framework/Registry.php` | 491 (+69 possible) | 638 | 102 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| moment | 2 | 2 | 0 |
| chart.js | 1 | 1 | 0 |
| imagemin-svgo | 1 | 1 | 0 |
| node-minify | 1 | 1 | 0 |
| serve-static | 1 | 1 | 0 |
| strip-comments | 1 | 1 | 0 |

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
