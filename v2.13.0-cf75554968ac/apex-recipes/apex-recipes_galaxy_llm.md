# ARCHITECTURAL_BRIEF: apex-recipes
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/trailheadapps/apex-recipes` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 535 analyzed artifact(s), 17964 LOC.
- **Load-bearing artifact:** `force-app/tests/Shared Code/TestFactory.cls` -- 24 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/workflows/ci-pr.yml` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `force-app/main/default/staticresources/highlight/prism.js` at magnitude 816.82 (structural weight, not risk).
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
| Total Artifacts | 568 |
| Analyzed Artifacts (Scanned) | 535 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 33 |
| Total LOC | 17964 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 94.2% |
| Dominant Lang | APEX |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.2396 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3035 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 51 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| XML | 255 | 0 | 47.7% |
| APEX | 141 | 11878 | 26.4% |
| MARKDOWN | 80 | 0 | 15.0% |
| JAVASCRIPT | 19 | 1960 | 3.6% |
| JSON | 12 | 2144 | 2.2% |
| YAML | 9 | 580 | 1.7% |
| HTML | 7 | 851 | 1.3% |
| CSV | 4 | 269 | 0.7% |
| CSS | 3 | 191 | 0.6% |
| PLAINTEXT | 2 | 0 | 0.4% |
| SHELL | 2 | 48 | 0.4% |
| BATCH | 1 | 43 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 535 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 72%, Declarative / Non-Code 7%, Large Core Modules 6%, Generic / Templated Code Files 4%, State Mutators Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 453 | 84.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 82 | 15.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 33*

**Composition by Extension & Reason:**
- `.dwl`: 14x Excluded (Unsupported Extension: '.dwl')
- `.json`: 1x Excluded (ignored directory: .vscode), 1x Excluded (Static Asset Blob without Intent: 1055 LOC), 1x Excluded (Static Asset Blob without Intent: 1355 LOC)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.soql`: 1x Excluded (Unsupported Extension: '.soql')
- `.apex`: 1x Excluded (Unsupported Extension: '.apex')
- `.cls`: 1x Excluded (Machine-Generated Source Code Signature: 32 LOC)
- `.md`: 1x Excluded (Machine-Generated Source Code Signature: 46 LOC)
- `.resource`: 1x Excluded (Unsupported Extension: '.resource')
- `.docx`: 1x Excluded (Explicitly Denied Extension: '.docx')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 1x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 4.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 46.6 | 0.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.4 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 19.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 801 | 112 | 4 | `force-app/tests/Integration Recipes/CustomRestEndpointRecipes_Tests.cls` |
| cleanup | 5 | 4 | 0 | `bin/generate-apex-docs.sh` |
| guards | 687 | 139 | 3 | `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` |
| danger | 206 | 64 | 1 | `force-app/tests/Security Recipes/Safely_Tests.cls` |
| concurrency | 108 | 24 | 0 | `force-app/main/default/lwc/recipeTreeView/__tests__/recipeTreeView.test.js` |
| connectivity | 222 | 27 | 0 | `force-app/tests/Integration Recipes/CustomRestEndpointRecipes_Tests.cls` |
| io | 224 | 70 | 1 | `force-app/main/default/classes/Shared Code/RestClient.cls` |
| crypto | 0 | 0 | 0 | - |
| ipc | 6 | 2 | 0 | `force-app/main/default/staticresources/highlight/prism.js` |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 2 | 0 | `force-app/main/default/lwc/recipeTreeView/recipeTreeView.js` |
| regex | 123 | 3 | 0 | `force-app/main/default/staticresources/highlight/prism.js` |
| events | 26 | 19 | 0 | `force-app/main/default/staticresources/highlight/prism.js` |
| tests | 1773 | 105 | 9 | `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` |
| docs | 590 | 101 | 3 | `force-app/main/default/staticresources/highlight/prism.js` |
| debt | 165 | 34 | 0 | `force-app/tests/Integration Recipes/CustomRestEndpointRecipes_Tests.cls` |
| mutation | 3121 | 164 | 16 | `force-app/main/default/staticresources/highlight/prism.js` |
| dead_code | 548 | 140 | 3 | `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` |
| credential | 30 | 2 | 0 | `force-app/main/default/classes/Encryption Recipes/EncryptionRecipes.cls` |
| threat | 11 | 3 | 0 | `data/Opportunities.json` |
| ml_ai | 154 | 4 | 0 | `force-app/main/default/lwc/errorPanel/templates/noDataIllustration.html` |
| ui | 6 | 3 | 0 | `force-app/main/default/staticresources/highlight/prism.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `force-app/main/default/classes/Shared Code/RestClient.cls` (Hits: 24)
- `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` (Hits: 22)
- `force-app/main/default/classes/Data Recipes/SOQLRecipes.cls` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TestFactory.cls** (`force-app/tests/Shared Code/TestFactory.cls`) — 24 inbound connections
2. **CanTheUser.cls** (`force-app/main/default/classes/Security Recipes/CanTheUser.cls`) — 6 inbound connections
3. **TriggerHandler.cls** (`force-app/main/default/classes/Shared Code/TriggerHandler.cls`) — 6 inbound connections
4. **HttpCalloutMockFactory.cls** (`force-app/tests/Shared Code/HttpCalloutMockFactory.cls`) — 6 inbound connections
5. **ApexClassUtilities.cls** (`force-app/main/default/classes/Shared Code/ApexClassUtilities.cls`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ci-pr.yml** (`.github/workflows/ci-pr.yml`) — 7 outbound dependencies
2. **ci.yml** (`.github/workflows/ci.yml`) — 7 outbound dependencies
3. **formattedRecipeDisplay.test.js** (`force-app/main/default/lwc/formattedRecipeDisplay/__tests__/formattedRecipeDisplay.test.js`) — 6 outbound dependencies
4. **formattedDocsViewer.js** (`force-app/main/default/lwc/formattedDocsViewer/formattedDocsViewer.js`) — 5 outbound dependencies
5. **README.md** (`README.md`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `matchGrammar` **(Many-Argument Workhorses)** (@ `force-app/main/default/staticresources/highlight/prism.js`) -> Impact: **103.9** | LOC: 174
  * *Intent:* /** * */
- `setTriggerContext` **(Many-Argument Workhorses)** (@ `force-app/main/default/classes/Shared Code/TriggerHandler.cls`) -> Impact: **50.0** | LOC: 64
  * *Intent:* /** */
- `compare` **(Defensive Guards)** (@ `force-app/main/default/classes/Collection Recipes/AccountNumberOfEmployeesComparator.cls`) -> Impact: **37.8** | LOC: 29
- `compare` **(Defensive Guards)** (@ `force-app/main/default/classes/Collection Recipes/AccountShippingCountryComparator.cls`) -> Impact: **32.7** | LOC: 30
- `makeApiCall` **(Many-Argument Workhorses)** (@ `force-app/main/default/classes/Shared Code/RestClient.cls`) -> Impact: **28.6** | LOC: 42
  * *Intent:* /** * making a REST callout. Most of the other methods in this class serve * as convient, syntactic sugar on this method. */
- `handleMethodCall` **(Many-Argument Workhorses)** (@ `force-app/main/default/classes/Testing Recipes/TestDouble.cls`) -> Impact: **25.7** | LOC: 37
  * *Intent:* /** * This extensive parameter list is used to help disambiguate overloaded * method names where needed. This method is used to delegate response to *...
- `insertBefore` **(Many-Argument Workhorses)** (@ `force-app/main/default/staticresources/highlight/prism.js`) -> Impact: **24.1** | LOC: 35
  * *Intent:* * assert(newMarkup === Prism.languages.markup); * ``` * * object to be modified. * object to be modified. * * Defaults to `Prism.languages`. */
- `DFS` **(Many-Argument Workhorses)** (@ `force-app/main/default/staticresources/highlight/prism.js`) -> Impact: **23.8** | LOC: 28
  * *Intent:* // Traverse a language definition with Depth First Search
- `highlightElement` **(Many-Argument Workhorses)** (@ `force-app/main/default/staticresources/highlight/prism.js`) -> Impact: **23.8** | LOC: 76
  * *Intent:* * It must have a class of `language-xxxx` to be processed, where `xxxx` is a valid language identifier. * to improve performance and avoid blocking th...
- `resizeElements` **(Compute Cores)** (@ `force-app/main/default/staticresources/highlight/prism.js`) -> Impact: **20.4** | LOC: 97
  * *Intent:* /** * Resizes the given elements. * */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `force-app/main/default/staticresources/highlight` | 2 | 817.08 | 21.03% | 8.12% |
| `force-app/main/default/classes/Shared Code` | 28 | 755.58 | 8.53% | 24.58% |
| `force-app/tests/Shared Code` | 34 | 588.38 | 2.01% | 0.0% |
| `force-app/tests/Integration Recipes` | 12 | 349.84 | 2.4% | 0.0% |
| `force-app/tests/Data Recipes` | 10 | 303.92 | 0.74% | 0.0% |
| `force-app/main/default/classes/Integration Recipes` | 12 | 289.78 | 6.07% | 26.12% |
| `force-app/main/default/staticresources/documentation` | 73 | 287.04 | 0.0% | 0.0% |
| `force-app/main/default/classes/Collection Recipes` | 12 | 279.08 | 14.33% | 37.89% |
| `force-app/tests/Security Recipes` | 6 | 258.02 | 3.69% | 0.0% |
| `force-app/main/default/classes/Security Recipes` | 6 | 228.5 | 7.39% | 26.14% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `force-app/main/default/classes/Testing Recipes/StubExampleConsumer.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Testing Recipes/TestDouble.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Trigger Recipes/SampleHandler.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Data Recipes/SOQLRecipes.cls` -> **99.98%** Exposure
- `force-app/main/default/classes/Data Recipes/DMLRecipes.cls` -> **99.7213%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `force-app/main/default/classes/Collection Recipes/AccountNumberOfEmployeesComparator.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Collection Recipes/AccountShippingCountryComparator.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/LDV Recipes/LDVRecipes.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Platform Event Recipes/PlatformEventPublishCallback.cls` -> **100.0%** Exposure
- `force-app/main/default/classes/Shared Code/DataFactoryForPackageInstalls.cls` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` -> **40** Orphaned Functions | **0** Duplicates
- `force-app/tests/Integration Recipes/CustomRestEndpointRecipes_Tests.cls` -> **22** Orphaned Functions | **0** Duplicates
- `force-app/tests/Data Recipes/SOQLRecipes_Tests.cls` -> **20** Orphaned Functions | **0** Duplicates
- `force-app/tests/Security Recipes/Safely_Tests.cls` -> **16** Orphaned Functions | **0** Duplicates
- `force-app/main/default/classes/Data Recipes/DMLRecipes.cls` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `81` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `force-app/main/default/staticresources/highlight/prism.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.479)
- **Top Global Matches:** file_cluster_15: 7.479, file_cluster_4: 8.007, file_cluster_10: 9.115
- **Magnitude:** 816.82 | **LOC:** 2050 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%)
- **Documentation Coverage:** 13.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matchGrammar` **(Many-Argument Workhorses)** (Impact: 103.9)
    * *Intent:* /** * */
  * `insertBefore` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* * assert(newMarkup === Prism.languages.markup); * ``` * * object to be modified. * object to be modi...
  * `DFS` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* // Traverse a language definition with Depth First Search
  * `highlightElement` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* * It must have a class of `language-xxxx` to be processed, where `xxxx` is a valid language identifi...
  * `resizeElements` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* /** * Resizes the given elements. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 104 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 39`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 156`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 62`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/tests/Integration Recipes/CustomRestEndpointRecipes_Tests.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.325)
- **Top Global Matches:** file_cluster_13: 8.325, file_cluster_2: 8.708, file_cluster_0: 9.404
- **Magnitude:** 205.2 | **LOC:** 691 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `httpPatchUpdateAccountRecordsPositive` **(I/O & Config Routines)** (Impact: 4.5)
  * `httpPutUpsertContactRecordsPositive` **(I/O & Config Routines)** (Impact: 3.0)
  * `httpPatchUpdateAccountRecordsNegative` **(I/O & Config Routines)** (Impact: 3.0)
  * `httpPatchUpdateAccountRecordsNegativeCatchException` **(I/O & Config Routines)** (Impact: 3.0)
  * `httpPatchUpdateAccountRecordsNegativeNoAccess` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 135`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/classes/Shared Code/TriggerHandler.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_12: 7.945, file_cluster_5: 9.137, file_cluster_7: 10.08
- **Magnitude:** 170.76 | **LOC:** 451 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 4.525; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setTriggerContext` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* /** */
  * `run` **(I/O & Config Routines)** (Impact: 11.6)
    * *Intent:* /** * It's responsible for determining the proper context, and calling the * correct method * ``` * ...
  * `setMaxLoopCount` **(State Mutators)** (Impact: 4.6)
    * *Intent:* /** * a limited number of them by setting the maximum number of times * this trigger is called. * to...
  * `validateRun` **(Stateful Encapsulated Methods)** (Impact: 4.6)
    * *Intent:* /** * trigger */
  * `addToLoopCount` **(Stateful Encapsulated Methods)** (Impact: 3.9)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 32`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.525
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011236
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Security Recipes/CanTheUser.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.505)
- **Top Global Matches:** file_cluster_0: 7.505, file_cluster_5: 8.432, file_cluster_12: 8.993
- **Magnitude:** 122.5 | **LOC:** 441 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 8.592; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.7%), Debt Markers (formerly Tech Debt) (41.6%)
- **Documentation Coverage:** 10.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memoizeFLSMDC` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* /** * * Note: this method contains a false-positive PMD violation. * Normally, we'd want to check fo...
  * `getFLSForFieldOnObject` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* /** * (memoization) of the FLS for a given field on a given object. */
  * `crud` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* /** * ``` * System.debug(CanTheUser.crud(new Account(), CanTheUser.CrudType.READ)); * ``` */
  * `bulkFLSAccessible` **(Generic / Templated Code)** (Impact: 4.0)
    * *Intent:* /** * ``` * String[] fields = new String[]{'Name', 'ShippingStreet'}; * System.debug(CanTheUser.bulk...
  * `bulkFLSUpdatable` **(Generic / Templated Code)** (Impact: 4.0)
    * *Intent:* /** * ``` * String[] fields = new String[]{'Name', 'ShippingStreet'}; * System.debug(CanTheUser.bulk...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 27`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.592
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.012484
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `force-app/tests/Data Recipes/DMLRecipes_Tests.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.3)
- **Top Global Matches:** file_cluster_13: 7.3, file_cluster_0: 8.137, file_cluster_2: 8.464
- **Magnitude:** 115.04 | **LOC:** 825 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (34.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testInsertInSystemModePositive` **(Annotated & Test Methods)** (Impact: 1.5)
  * `testInsertInUserModePositive` **(Annotated & Test Methods)** (Impact: 1.5)
  * `testInsertInSystemModeNegative` **(Annotated & Test Methods)** (Impact: 1.5)
  * `testInsertInUserModeNegative` **(Annotated & Test Methods)** (Impact: 1.5)
  * `testDatabaseMethodInsertInSystemModePositive` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Test Assertions `test: 187`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/tests/Shared Code/TestFactory.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.66)
- **Top Global Matches:** file_cluster_12: 6.66, file_cluster_5: 7.548, file_cluster_15: 9.267
- **Magnitude:** 114.54 | **LOC:** 319 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); blast radius 17.508; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.6%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 5.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createSObjectList` **(Many-Argument Workhorses)** (Impact: 14.1)
    * *Intent:* /** */
  * `addFieldDefaults` **(Stateful Encapsulated Methods)** (Impact: 6.6)
    * *Intent:* /** */
  * `createSObjectList` **(Many-Argument Workhorses)** (Impact: 5.3)
    * *Intent:* /** */
  * `createSObjectList` **(Type Conversions)** (Impact: 4.8)
    * *Intent:* /** */
  * `createSObject` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.044944
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Integration Recipes/CustomRestEndpointRecipes.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.672)
- **Top Global Matches:** file_cluster_12: 7.672, file_cluster_5: 8.216, file_cluster_7: 9.089
- **Magnitude:** 106.02 | **LOC:** 442 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (55.6%), Debt Markers (formerly Tech Debt) (42.9%), Complexity Load (formerly Cognitive Load) (23.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upsertContactRecords` **(I/O & Config Routines)** (Impact: 8.8)
    * *Intent:* * "firstName" : "Apex", * "lastName": "Recipes", * "phone" : "919-867-5309", * "ExternalSalesforceId...
  * `deleteSingleContact` **(I/O & Config Routines)** (Impact: 8.2)
    * *Intent:* * in Salesforce. In this Example, we're going to take a record Id that was * sent in the RestRequest...
  * `updateAccountRecords` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* * "firstName" : "Apex", * "lastName": "Recipes", * "phone" : "919-867-5309", * "ExternalSalesforceId...
  * `parseAndCreateNewContacts` **(I/O & Config Routines)** (Impact: 7.7)
    * *Intent:* * Create file with the following JSON, named `newContact.json` * ```json * { * "firstName" : "Apex",...
  * `getRecordsToReturn` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* * * Note: This method has a false-positive PMD warning. Our Query * includes the keyword `WITH USER_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 7`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/tests/Security Recipes/Safely_Tests.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.486)
- **Top Global Matches:** file_cluster_5: 8.486, file_cluster_12: 9.291, file_cluster_7: 9.738
- **Magnitude:** 104.04 | **LOC:** 419 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Complexity Load (formerly Cognitive Load) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDoUpsertMethodsNoThrowPositive` **(I/O & Config Routines)** (Impact: 5.8)
  * `testMarketingProfileGeneratesInsertExceptionPositive` **(I/O & Config Routines)** (Impact: 3.0)
  * `testMarketingProfileGeneratesUpdateExceptionPositive` **(I/O & Config Routines)** (Impact: 3.0)
  * `testMarketingProfileGeneratesUpsertExceptionPositive` **(I/O & Config Routines)** (Impact: 3.0)
  * `testDoQueryThrowsRemovedFieldsException` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/tests/Data Recipes/SOQLRecipes_Tests.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.239)
- **Top Global Matches:** file_cluster_13: 8.239, file_cluster_0: 8.265, file_cluster_2: 9.223
- **Magnitude:** 101.32 | **LOC:** 526 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.5%), Complexity Load (formerly Cognitive Load) (7.4%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testGetAccountsAndContactsPositive` **(I/O & Config Routines)** (Impact: 7.1)
  * `testProfileDeniesAccountAccessNegative` **(I/O & Config Routines)** (Impact: 3.0)
  * `testQueryWithFilterNegativeNoPermsToAccountNegative` **(I/O & Config Routines)** (Impact: 3.0)
  * `testGetAccountFilterByStatePositive` **(Annotated & Test Methods)** (Impact: 3.0)
  * `testgetSumOfOpportunityRecordsPositive` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`, Test Assertions `test: 97`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/tests/Security Recipes/StripInaccessibleRecipes_Tests.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.782)
- **Top Global Matches:** file_cluster_0: 7.782, file_cluster_13: 8.122, file_cluster_2: 8.582
- **Magnitude:** 95.64 | **LOC:** 373 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.0%), Complexity Load (formerly Cognitive Load) (7.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testStripInaccessibleFromSubQueryMinAccessWithPermsetNegative` **(I/O & Config Routines)** (Impact: 7.5)
  * `testStripInaccessibleFromQueryMinAccessWithPermsetNegative` **(I/O & Config Routines)** (Impact: 6.0)
  * `testStripInaccessibleFromSubQueryMinAccessWithpermsetPositive` **(I/O & Config Routines)** (Impact: 5.8)
  * `testStripInaccessibleFromUntrustedDataMinAccessWithPermSetPositive` **(I/O & Config Routines)** (Impact: 4.5)
  * `createCampaigns` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/classes/Shared Code/RecipeTreeViewController.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.672)
- **Top Global Matches:** file_cluster_5: 9.672, file_cluster_12: 10.21, file_cluster_9: 11.029
- **Magnitude:** 84.6 | **LOC:** 135 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.741; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (73.7%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ApexClass` **(Compute Cores)** (Impact: 11.1)
  * `compareTo` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* /** * once implemented allows us to sort of this object type. */
  * `generateMapOfGroupToListOfNames` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* /** * a List of class names. * * Note: this method contains a false-positive PMD violation. * Normal...
  * `generateTreeData` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* /** * to feed to a Lightning-tree-view component. Importantly, the returning * array has two RecipeT...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.741
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Shared Code/RestClient.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.958)
- **Top Global Matches:** file_cluster_12: 7.958, file_cluster_5: 8.076, file_cluster_7: 9.965
- **Magnitude:** 83.84 | **LOC:** 406 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 4.536; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Mutation Surface (formerly State Flux) (45.0%), Debt Markers (formerly Tech Debt) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeApiCall` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* /** * making a REST callout. Most of the other methods in this class serve * as convient, syntactic ...
  * `makeApiCall` **(Generic / Templated Code)** (Impact: 3.4)
    * *Intent:* * headers * ``` * System.Debug(RestClient.makeApiCall('GoogleBooksAPI', * RestClient.HttpVerb.GET, *...
  * `ensureStringEndsInSlash` **(Encapsulated Accessors)** (Impact: 3.2)
    * *Intent:* // Private Helper Methods /** * makes callouts more robust. */
  * `makeApiCall` **(Stateful Encapsulated Methods)** (Impact: 3.0)
    * *Intent:* /** * Convienence method that assumes the Default Headers. */
  * `makeApiCall` **(Stateful Encapsulated Methods)** (Impact: 2.7)
    * *Intent:* /** * Invokes omnibus version above, with blank body param and default headers. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 24`
* *Defense:* Documentation Blocks `doc: 25`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.536
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006688
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `force-app/main/default/lwc/recipeTreeView/recipeTreeView.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.16)
- **Top Global Matches:** file_cluster_9: 7.16, file_cluster_15: 8.43, file_cluster_10: 8.704
- **Magnitude:** 83.42 | **LOC:** 66 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.481; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toggleExpandNode` **(Compute Cores)** (Impact: 11.1)
  * `isTreeNode` **(Compute Cores)** (Impact: 11.0)
  * `handleTreeItemSelect` **(Callbacks & Closures)** (Impact: 3.8)
  * `connectedCallback` **(Defensive Guards)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` RecipeTreeViewController.generateTreeData, lwc
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/lwc/formattedRecipeDisplay/formattedRecipeDisplay.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.08)
- **Top Global Matches:** file_cluster_12: 7.08, file_cluster_10: 7.559, file_cluster_11: 7.91
- **Magnitude:** 80.88 | **LOC:** 93 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.481; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recipeFunc` **(State Mutators)** (Impact: 6.2)
  * `extractDescription` **(I/O & Config Routines)** (Impact: 5.0)
  * `highlightCodeSegment` **(I/O & Config Routines)** (Impact: 4.5)
  * `loadPrism` **(Callbacks & Closures)** (Impact: 4.0)
  * `githubUrl` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` FormattedRecipeDisplayController.getRecipeCode, highlight, platformResourceLoader, lwc
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/lwc/recipeTreeView/__tests__/recipeTreeView.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.952)
- **Top Global Matches:** file_cluster_10: 6.952, file_cluster_11: 7.502, file_cluster_2: 8.68
- **Magnitude:** 79.74 | **LOC:** 134 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.481; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (81.8%), Guard Balance (formerly Safety Score) (46.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flushPromises` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* // Helper function to wait until the microtask queue is empty. This is needed for promise // timing ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 19`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` generateTreeData.json, RecipeTreeViewController.generateTreeData, recipeTreeView, lwc
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/lwc/formattedRecipeDisplay/__tests__/formattedRecipeDisplay.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.103)
- **Top Global Matches:** file_cluster_10: 7.103, file_cluster_11: 7.953, file_cluster_2: 9.068
- **Magnitude:** 78.28 | **LOC:** 164 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.481; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.5%), Guard Balance (formerly Safety Score) (46.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flushPromises` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* // Helper function to wait until the microtask queue is empty. This is needed for promise // timing ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` getRecipeCode.json, FormattedRecipeDisplayController.getRecipeCode, sfdx-lwc-jest, formattedRecipeDisplay, platformResourceLoader, lwc
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/classes/Data Recipes/DMLRecipes.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.685)
- **Top Global Matches:** file_cluster_0: 6.685, file_cluster_15: 9.473, file_cluster_2: 9.512
- **Magnitude:** 74.28 | **LOC:** 374 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.111; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (41.7%), Complexity Load (formerly Cognitive Load) (15.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insertAccountsViaDatabaseMethod` **(Generic / Templated Code)** (Impact: 4.8)
    * *Intent:* /** * persist a net-new record to the database. * to be inserted must insert successfully * ``` * DM...
  * `updateAccountViaDatabaseMethod` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* /** * `Database.update()` method * ``` * List<Account> accounts = new List<Account>{new Account(name...
  * `updateAcccountViaKeywordInSystemMode` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* /** * DML keyword in System Mode * ``` * Account acct = new Account(name='Hello World'); * insert ac...
  * `updateAcccountViaKeywordInUserMode` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* /** * DML keyword * ``` * Account acct = new Account(name='Hello World'); * insert acct; * DMLRecipe...
  * `upsertAccountViaDatabaseMethod` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* /** * the `Database.upsert` method * ``` * DMLRecipes.upsertAccountViaDatabaseMethod( * new Account(...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Files Recipes/FilesRecipes.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.779)
- **Top Global Matches:** file_cluster_0: 6.779, file_cluster_12: 8.831, file_cluster_15: 8.918
- **Magnitude:** 73.12 | **LOC:** 242 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 3.234; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.9%), Debt Markers (formerly Tech Debt) (58.3%), Complexity Load (formerly Cognitive Load) (35.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFilteredAttachmentsForRecord` **(Generic / Templated Code)** (Impact: 14.5)
    * *Intent:* * Note: This method has a false-positive PMD warning. Our Query * includes the keyword 'WITH USER_MO...
  * `createFilesAttachedToRecords` **(Generic / Templated Code)** (Impact: 4.1)
    * *Intent:* /** */
  * `createFileAttachedToRecord` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* * the filetype from the file extension here * ``` * Blob fileContents = Blob.valueOf('Hello World 2'...
  * `createFileFromStringAttachedToRecord` **(State Mutators)** (Impact: 2.3)
    * *Intent:* /** * links it to the object specified in firstLocation * ``` * Account acct = [SELECT Id FROM Accou...
  * `publishContent` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* /** * ``` * Account acct = [SELECT Id FROM Account LIMIT 1]; * FilesRecipes.createFileFromStringAtta...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.234
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005993
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Encryption Recipes/EncryptionRecipes.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.443)
- **Top Global Matches:** file_cluster_13: 6.443, file_cluster_15: 6.466, file_cluster_11: 6.969
- **Magnitude:** 72.86 | **LOC:** 450 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.741; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (94.5%), Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (28.5%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `areEqualConstantTime` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* /** * Comparisons which involve cryptography need to be performed in constant time * using specializ...
  * `decryptAES256AndCheckRSASHA512DigitalSignRecipe` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* * ``` * try { * EncryptionRecipes.decryptAES256AndCheckRSASHA512DigitalSignRecipe(signature, corrupt...
  * `checkSHA512HashRecipe` **(State Mutators)** (Impact: 4.3)
    * *Intent:* /** * ``` * try { * EncryptionRecipes.checkSHA512HashRecipe(hash, corruptedData); * } catch(Exceptio...
  * `checkRSASHA512DigitalSignatureRecipe` **(State Mutators)** (Impact: 4.3)
    * *Intent:* /** * ``` * try { * EncryptionRecipes.checkRSASHA512DigitalSignatureRecipe(signature, corruptedData)...
  * `checkHMACSHA512Recipe` **(State Mutators)** (Impact: 4.1)
    * *Intent:* /** * ``` * try { * EncryptionRecipes.checkHMACSHA512Recipe(hmac, corruptedData); * } catch(Exceptio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.741
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/main/default/lwc/errorPanel/__tests__/errorPanel.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.741)
- **Top Global Matches:** file_cluster_10: 4.741, file_cluster_2: 7.061, file_cluster_13: 7.744
- **Magnitude:** 68.7 | **LOC:** 119 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.481; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (51.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` errorPanel, lwc
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `force-app/main/default/classes/Collection Recipes/AccountNumberOfEmployeesComparator.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_1: 6.831, file_cluster_3: 48.399, file_cluster_8: 70.181
- **Magnitude:** 65.38 | **LOC:** 37 | **CtrlFlow:** 69.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.379; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (73.2%), Guard Balance (formerly Safety Score) (64.4%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare` **(Defensive Guards)** (Impact: 37.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.379
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002497
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Security Recipes/Safely.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_0: 6.28, file_cluster_5: 8.704, file_cluster_12: 10.068
- **Magnitude:** 64.96 | **LOC:** 160 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.9%), Guard Balance (formerly Safety Score) (52.0%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doDML` **(Stateful Encapsulated Methods)** (Impact: 11.8)
    * *Intent:* /// Private Methods
  * `doUpsert` **(Generic / Templated Code)** (Impact: 6.5)
    * *Intent:* /// Upsert
  * `guardAgainstRemovedFields` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `doInsert` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* /// Insert
  * `doUpdate` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* /// Update
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.604
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.004213
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Collection Recipes/AccountShippingCountryComparator.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.097)
- **Top Global Matches:** file_cluster_8: 8.097, file_cluster_6: 17.763, file_cluster_3: 20.586
- **Magnitude:** 64.06 | **LOC:** 78 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 3.009; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (43.8%), Debt Markers (formerly Tech Debt) (35.1%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare` **(Defensive Guards)** (Impact: 32.7)
  * `AccountShippingCountryComparator` **(State Mutators)** (Impact: 3.2)
    * *Intent:* /** * this constructor to *control* the sort order. */
  * `AccountShippingCountryComparator` **(State Mutators)** (Impact: 1.1)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.009
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003745
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Integration Recipes/CalloutRecipes.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.794)
- **Top Global Matches:** file_cluster_0: 6.794, file_cluster_15: 9.943, file_cluster_2: 10.048
- **Magnitude:** 61.64 | **LOC:** 376 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.901; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Debt Markers (formerly Tech Debt) (90.8%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (19.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insertAccountAndContactsFromUntypedResponse` **(Generic / Templated Code)** (Impact: 10.0)
    * *Intent:* /** * don't always get a perfect datastructure back from our callout. In this * case, we have receiv...
  * `rawCallout` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* /** * demonstrates how to use the Http, HttpRequest and HttpResponse objects to * construct a single...
  * `httpPutCalloutToSecondOrg` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* /** * request is used to send data to a target endpoint and upsert it. In this * example, we will be...
  * `httpPatchCalloutToSecondOrg` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* /** * PATCH request is used to send data to a target endpoint and update * already existing data. In...
  * `httpPostCalloutToSecondOrg` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* /** * POST request is used to send data to a target endpoint and insert it. * In this example, we wi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.901
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `force-app/main/default/classes/Testing Recipes/TestDouble.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.831)
- **Top Global Matches:** file_cluster_0: 7.831, file_cluster_5: 9.048, file_cluster_12: 9.615
- **Magnitude:** 56.26 | **LOC:** 207 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.531; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (96.7%), Guard Balance (formerly Safety Score) (55.6%), Complexity Load (formerly Cognitive Load) (18.2%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleMethodCall` **(Many-Argument Workhorses)** (Impact: 25.7)
    * *Intent:* /** * This extensive parameter list is used to help disambiguate overloaded * method names where nee...
  * `handleCall` **(Interface Declarations)** (Impact: 2.4)
  * `track` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* /** * that are actively overridden and stubbed by this `TestDouble` instance. */
  * `withParamTypes` **(Generic / Templated Code)** (Impact: 1.7)
    * *Intent:* /** * definition. If added, */
  * `withParamNames` **(Generic / Templated Code)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 12`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.531
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003745
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `force-app/main/default/classes/Data Recipes/SOQLRecipes.cls` (APEX) | Magnitude: 33.96 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Function Declarations (func_start: 16), Documentation Blocks (doc: 15), Generics & Type Parameters (generics: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `.github/workflows/packaging.yml` (YAML) | Magnitude: 21.38 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Function Declarations (func_start: 11), Print / Console Output (debug_prints: 8), Variable Declarations (core_var_decl: 8)
- `force-app/main/default/classes/Shared Code/RestClient.cls` (APEX) | Magnitude: 83.84 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Documentation Blocks (doc: 25), File & Network I/O (io: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `force-app/main/default/classes/Encryption Recipes/EncryptionRecipes.cls` (APEX) | Magnitude: 72.86 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Security: High-Entropy Strings (sec_entropy: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 23)
- `force-app/tests/Data Recipes/SOQLRecipes_Tests.cls` (APEX) | Magnitude: 101.32 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 433), Test Assertions (test: 97), Variable Declarations (core_var_decl: 70), Generics & Type Parameters (generics: 34)
- `force-app/tests/Files Recipes/FilesRecipes_Tests.cls` (APEX) | Magnitude: 23.14 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Variable Declarations (core_var_decl: 21), Test Assertions (test: 17), snake_case Names (design_snake_case: 10)
- `force-app/tests/Shared Code/AccountServiceLayer_Tests.cls` (APEX) | Magnitude: 18.26 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Test Assertions (test: 32), Generics & Type Parameters (generics: 12), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `force-app/tests/Async Apex Recipes/ScheduledApexRecipes_Tests.cls` (APEX) | Magnitude: 3.18 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Test Assertions (test: 7), Variable Declarations (core_var_decl: 3), Defensive Checks (assert/try/guards) (safety: 2)
- `force-app/tests/Shared Code/FormattedRecipeDisplayController_Tests.cls` (APEX) | Magnitude: 6.9 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Test Assertions (test: 10), Branches & Conditionals (branch: 3), Decorators, Annotations & Attributes (decorators: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `force-app/tests/Async Apex Recipes/AtFutureRecipes_Tests.cls` (APEX) | Magnitude: 6.46 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Test Assertions (test: 14), Documentation Blocks (doc: 6), Decorators, Annotations & Attributes (decorators: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `force-app/main/default/classes/Security Recipes/CanTheUser.cls` -> **Severity: 0.007** (Bridge: 0.0001 * Flux: 96.8866%)
- `force-app/main/default/classes/Email Recipes/InboundEmailHandlerRecipes.cls` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.7314%)
- `force-app/main/default/classes/Integration Recipes/CustomRestEndpointRecipes.cls` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 99.8891%)
- `force-app/main/default/classes/Security Recipes/Safely.cls` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 62.8743%)
- `force-app/main/default/classes/Trigger Recipes/MetadataTriggerHandler.cls` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 96.8268%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `force-app/tests/Shared Code/TestFactory.cls` -> **Severity: 2.768** (Embedded: 0.0449 * Error Risk: 61.5874%)
- `force-app/main/default/classes/Shared Code/TriggerHandler.cls` -> **Severity: 0.687** (Embedded: 0.0112 * Error Risk: 61.1407%)
- `force-app/tests/Shared Code/HttpCalloutMockFactory.cls` -> **Severity: 0.635** (Embedded: 0.0112 * Error Risk: 56.5339%)
- `force-app/main/default/classes/Security Recipes/CanTheUser.cls` -> **Severity: 0.608** (Embedded: 0.0125 * Error Risk: 48.6832%)
- `force-app/main/default/classes/Platform Cache Recipes/PlatformCacheRecipes.cls` -> **Severity: 0.548** (Embedded: 0.01 * Error Risk: 54.8237%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `force-app/main/default/classes/Testing Recipes/StubExample.cls` -> **Severity: 274.1** (Blast Radius: 2.741 * Doc Risk: 100.0%)
- `force-app/main/default/classes/Security Recipes/Safely.cls` -> **Severity: 260.4** (Blast Radius: 2.604 * Doc Risk: 100.0%)
- `force-app/main/default/classes/Quiddity Recipes/QuiddityGuard.cls` -> **Severity: 226.8** (Blast Radius: 4.536 * Doc Risk: 50.0%)
- `force-app/main/default/classes/Testing Recipes/StubExampleConsumer.cls` -> **Severity: 211.1** (Blast Radius: 2.111 * Doc Risk: 100.0%)
- `force-app/tests/Shared Code/ConnectApiWrapperMock.cls` -> **Severity: 211.1** (Blast Radius: 2.111 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3634 call pairs -- scoped 18.1%, unique 3.5%, ambiguous 8.7%, external 69.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| apex | 3328 | 18.6% | 3.8% | 9.4% | 68.1% |
| javascript | 297 | 12.8% | 0.0% | 1.0% | 86.2% |
| shell | 9 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 158 source files by call graph, 0 headers by include count, 377 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `force-app/main/default/classes/Shared Code/Log.cls` | 31 | 45 | 120 |
| `force-app/main/default/classes/Shared Code/RestClient.cls` | 15 | 34 | 122 |
| `force-app/main/default/classes/Trigger Recipes/MetadataTriggerService.cls` | 9 | 14 | 75 |
| `force-app/main/default/classes/Shared Code/TriggerHandler.cls` | 7 | 23 | 21 |
| `force-app/main/default/classes/Security Recipes/CanTheUser.cls` | 6 | 28 | 66 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| c | 7 | 7 | 0 |
| @salesforce/apex | 5 | 5 | 0 |
| lightning | 4 | 4 | 0 |
| @salesforce/resourceUrl | 2 | 4 | 0 |
| @salesforce/sfdx-lwc-jest | 2 | 2 | 0 |
| @sa11y/jest | 1 | 1 | 0 |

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
