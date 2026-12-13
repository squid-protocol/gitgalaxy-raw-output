# ARCHITECTURAL_BRIEF: selenium
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/SeleniumHQ/selenium.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4016 analyzed artifact(s), 327758 LOC.
- **Load-bearing artifact:** `java/src/org/openqa/selenium/internal/Require.java` -- 376 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `java/src/org/openqa/selenium/grid/node/local/LocalNode.java` -- pulls in 114 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 5042 |
| Analyzed Artifacts (Scanned) | 4016 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1026 |
| Total LOC | 327758 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 79.7% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6925 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0825 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9732 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 268 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 1450 | 133570 | 36.1% |
| CSHARP | 673 | 45260 | 16.8% |
| PYTHON | 352 | 28489 | 8.8% |
| HTML | 336 | 24159 | 8.4% |
| RUBY | 319 | 21158 | 7.9% |
| JAVASCRIPT | 256 | 32714 | 6.4% |
| CPP | 249 | 25780 | 6.2% |
| PLAINTEXT | 133 | 3 | 3.3% |
| TYPESCRIPT | 63 | 4697 | 1.6% |
| YAML | 37 | 2943 | 0.9% |
| RUST | 36 | 6791 | 0.9% |
| MARKDOWN | 32 | 0 | 0.8% |
| XML | 30 | 10 | 0.7% |
| SHELL | 20 | 398 | 0.5% |
| JSON | 17 | 721 | 0.4% |
| CSS | 3 | 35 | 0.1% |
| POWERSHELL | 3 | 251 | 0.1% |
| DOCKERFILE | 3 | 128 | 0.1% |
| BATCH | 2 | 56 | 0.0% |
| MAKEFILE | 1 | 9 | 0.0% |
| C | 1 | 586 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4004 |
| utf-8 | bom | 6 |
| unknown | unknown | 3 |
| cp1252 | cp1252-fallback | 1 |
| latin-1 | latin-1-fallback | 1 |
| utf-16-le | bom | 1 |

> 1 guessed file(s) read as double-byte text that decodes strictly as gbk: if that is the estate's code page, rescan with `--source-encoding gbk` (or the right one of those). E.g. `common/src/web/cn-test.html`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Declarative / Non-Code 19%, State Mutators Files 10%, Large Core Modules (3) 9%, Large Core Modules (2) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3841 | 95.6% |
| Unknown | 3 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 162 | 4.0% |
| Static: Minified & Vendor Opaque Mass | 10 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1026*

**Composition by Extension & Reason:**
- `.js`: 232x Excluded (ignored directory: third_party), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 58 LOC)
- `.bazel`: 151x Excluded (Unsupported Extension: '.bazel'), 61x Excluded (ignored directory: third_party), 1x Excluded (ignored directory: build)
- `.rbs`: 200x Excluded (Unsupported Extension: '.rbs')
- `.css`: 48x Excluded (ignored directory: third_party), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Excluded (ignored directory: third_party), 3x Unsupported Format (.undeterminable)
- `.png`: 31x Excluded (Explicitly Denied Extension: '.png')
- `.cs`: 29x Excluded (ignored directory: third_party), 1x Packed Payload Guard (Impossible Density: 3.78 hits/line)
- `.xml`: 20x Excluded (ignored directory: .idea)
- `.jpg`: 11x Excluded (Explicitly Denied Extension: '.jpg')
- `.java`: 6x Excluded (ignored directory: target), 4x Excluded (ignored directory: build)
- `.inl`: 9x Excluded (ignored directory: third_party)
- `.json`: 3x Excluded (ignored directory: third_party), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 17193 LOC)
- `.h`: 6x Excluded (ignored directory: third_party), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.hbs`: 8x Excluded (ignored directory: third_party)
- `.iml`: 5x Excluded (Unsupported Extension: '.iml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: third_party)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.3 | 35.8 | 48.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 13.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.7 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.8 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 26.2 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3832 | 816 | 2 | `java/test/org/openqa/selenium/grid/distributor/local/LocalDistributorTest.java` |
| cleanup | 1859 | 500 | 1 | `py/test/selenium/webdriver/common/bidi_browsing_context_tests.py` |
| guards | 21006 | 2185 | 14 | `java/src/org/openqa/selenium/support/ui/ExpectedConditions.java` |
| danger | 8676 | 1530 | 6 | `java/test/org/openqa/selenium/grid/node/kubernetes/InheritedPodSpecTest.java` |
| concurrency | 8065 | 651 | 2 | `javascript/selenium-webdriver/test/bidi/script_test.js` |
| connectivity | 20983 | 2892 | 13 | `java/src/org/openqa/selenium/support/ui/ExpectedConditions.java` |
| io | 5316 | 523 | 1 | `common/src/web/macbeth.html` |
| crypto | 6 | 6 | 0 | `py/selenium/webdriver/remote/shadowroot.py` |
| ipc | 89 | 41 | 0 | `py/selenium/webdriver/common/service.py` |
| time | 2293 | 377 | 0 | `java/test/org/openqa/selenium/support/ui/ExpectedConditionsTest.java` |
| serialization | 368 | 195 | 0 | `dotnet/src/webdriver/BiDi/Json/Converters/Polymorphic/RemoteValueConverter.cs` |
| regex | 1521 | 305 | 0 | `javascript/atoms/test/shown_test.html` |
| events | 1439 | 338 | 0 | `dotnet/test/webdriver/DevTools/DevToolsNetworkTests.cs` |
| tests | 25364 | 931 | 19 | `java/test/org/openqa/selenium/support/ui/ExpectedConditionsTest.java` |
| docs | 18471 | 1400 | 10 | `dotnet/src/support/Events/EventFiringWebDriver.cs` |
| debt | 1052 | 351 | 0 | `cpp/linux-specific/print_events.h` |
| mutation | 77618 | 2940 | 52 | `common/src/web/macbeth.html` |
| dead_code | 9877 | 1418 | 7 | `dotnet/test/webdriver/ElementFindingTests.cs` |
| credential | 85 | 18 | 0 | `rb/spec/integration/selenium/webdriver/virtual_authenticator_spec.rb` |
| threat | 21 | 9 | 0 | `common/src/web/simpleTest.html` |
| ml_ai | 143 | 62 | 0 | `java/src/org/openqa/selenium/grid/node/config/NodeOptions.java` |
| ui | 2052 | 152 | 0 | `common/src/web/macbeth.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `common/src/web/macbeth.html` (Hits: 3036)
- `javascript/selenium-webdriver/test/io/io_test.js` (Hits: 54)
- `common/src/web/nestedElements.html` (Hits: 40)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Require.java** (`java/src/org/openqa/selenium/internal/Require.java`) — 376 inbound connections
2. **Capabilities.java** (`java/src/org/openqa/selenium/Capabilities.java`) — 194 inbound connections
3. **HttpResponse.java** (`java/src/org/openqa/selenium/remote/http/HttpResponse.java`) — 183 inbound connections
4. **HttpRequest.java** (`java/src/org/openqa/selenium/remote/http/HttpRequest.java`) — 166 inbound connections
5. **By.java** (`java/src/org/openqa/selenium/By.java`) — 146 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **LocalNode.java** (`java/src/org/openqa/selenium/grid/node/local/LocalNode.java`) — 114 outbound dependencies
2. **KubernetesSessionFactory.java** (`java/src/org/openqa/selenium/grid/node/kubernetes/KubernetesSessionFactory.java`) — 95 outbound dependencies
3. **lib.rs** (`rust/src/lib.rs`) — 89 outbound dependencies
4. **RemoteWebDriver.java** (`java/src/org/openqa/selenium/remote/RemoteWebDriver.java`) — 87 outbound dependencies
5. **AbstractHttpCommandCodec.java** (`java/src/org/openqa/selenium/remote/codec/AbstractHttpCommandCodec.java`) — 86 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `sendKeys` **(Many-Argument Workhorses)** (@ `cpp/webdriver-interactions/interactions.cpp`) -> Impact: **256.9** | LOC: 258
- `InputManager::GetKeyInfo` **(Many-Argument Workhorses)** (@ `cpp/iedriver/InputManager.cpp`) -> Impact: **231.7** | LOC: 304
- `NewSessionCommandHandler::ValidateCapabilities` **(Many-Argument Workhorses)** (@ `cpp/iedriver/CommandHandlers/NewSessionCommandHandler.cpp`) -> Impact: **189.4** | LOC: 348
- `print_event` **(Many-Argument Workhorses)** (@ `cpp/linux-specific/print_events.h`) -> Impact: **147.1** | LOC: 141
- `InputManager::AddKeyboardInput` **(Many-Argument Workhorses)** (@ `cpp/iedriver/InputManager.cpp`) -> Impact: **138.3** | LOC: 261
- `uncompress` **(Many-Argument Workhorses)** (@ `rust/src/files.rs`) -> Impact: **117.7** | LOC: 78
- `CookieWndProc` **(Many-Argument Workhorses)** (@ `cpp/iedriver/CookieManager.cpp`) -> Impact: **100.8** | LOC: 256
- `getOverflowState` **(Compute Cores)** (@ `javascript/atoms/dom.js`) -> Impact: **99.2** | LOC: 149
  * *Intent:* /** * Returns the overflow state of the given element. * * If an optional coordinate or rectangle region is provided, returns the * overflow state of ...
- `Element::IsObscured` **(Many-Argument Workhorses)** (@ `cpp/iedriver/Element.cpp`) -> Impact: **97.3** | LOC: 187
- `InputManager::PointerMoveTo` **(Many-Argument Workhorses)** (@ `cpp/iedriver/InputManager.cpp`) -> Impact: **95.2** | LOC: 184

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cpp/iedriver` | 72 | 9249.98 | 18.5% | 33.97% |
| `py/test/selenium/webdriver/common` | 71 | 6639.0 | 16.59% | 0.0% |
| `javascript/atoms/test` | 53 | 6534.0 | 10.67% | 0.0% |
| `__monolith__` | 19 | 5298.06 | 5.28% | 0.0% |
| `javascript/grid-ui` | 9 | 5109.36 | 0.57% | 0.0% |
| `common/extensions/webextensions-selenium-example-signed/META-INF` | 1 | 5000.0 | 0.0% | 0.0% |
| `dotnet/test/webdriver` | 64 | 4873.02 | 5.38% | 0.0% |
| `dotnet/src/webdriver` | 128 | 4823.28 | 5.79% | 19.06% |
| `cpp/iedriver/CommandHandlers` | 117 | 4194.58 | 9.97% | 45.51% |
| `javascript/selenium-webdriver/test/bidi` | 17 | 4069.26 | 14.08% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `javascript/selenium-webdriver/lib/error.js` -> **100.0%** Exposure
- `cpp/iedriver/HtmlDialog.cpp` -> **100.0%** Exposure
- `dotnet/src/webdriver/DevTools/JavaScript.cs` -> **100.0%** Exposure
- `dotnet/src/webdriver/DevTools/Network.cs` -> **100.0%** Exposure
- `java/src/org/openqa/selenium/bidi/storage/CookieFilter.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `rake_tasks/bazel.rake` -> **100.0%** Exposure
- `rake_tasks/bazel.rb` -> **100.0%** Exposure
- `rake_tasks/common.rb` -> **100.0%** Exposure
- `rake_tasks/node.rake` -> **100.0%** Exposure
- `rake_tasks/ruby.rake` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `dotnet/test/webdriver/ElementFindingTests.cs` -> **111** Orphaned Functions | **0** Duplicates
- `py/test/selenium/webdriver/common/driver_element_finding_tests.py` -> **92** Orphaned Functions | **0** Duplicates
- `java/test/org/openqa/selenium/ElementFindingTest.java` -> **92** Orphaned Functions | **0** Duplicates
- `py/test/selenium/webdriver/common/bidi_script_tests.py` -> **74** Orphaned Functions | **6** Duplicates
- `java/test/org/openqa/selenium/support/ui/ExpectedConditionsTest.java` -> **76** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `py/test/unit/selenium/webdriver/remote/remote_connection_tests.py` -> **26.2046%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `28` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `20012` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `common/extensions/webextensions-selenium-example-signed/META-INF/cose.sig` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `javascript/grid-ui/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cpp/iedriver/InputManager.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.629)
- **Top Global Matches:** file_cluster_6: 5.629, file_cluster_4: 12.238, file_cluster_8: 12.498
- **Magnitude:** 1680.12 | **LOC:** 1399 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 0.163; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InputManager::GetKeyInfo` **(Many-Argument Workhorses)** (Impact: 231.7)
  * `InputManager::AddKeyboardInput` **(Many-Argument Workhorses)** (Impact: 138.3)
  * `InputManager::PointerMoveTo` **(Many-Argument Workhorses)** (Impact: 95.2)
  * `InputManager::PerformInputSequence` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `InputManager::GetTicks` **(Compute Cores)** (Impact: 37.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 271 instances
* *State Mutation (weighted view):* 957
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 283`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 415`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Imports & Includes `import: 19`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.163
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.007962
  * `Imports (Out-Degree: 18):` JavaScriptActionSimulator.h, SendInputActionSimulator.h, SendMessageActionSimulator.h, DocumentHost.h, Element.h, atoms.h, HookProcessor.h, IElementManager.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `javascript/selenium-webdriver/test/bidi/script_test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.969)
- **Top Global Matches:** file_cluster_10: 4.969, file_cluster_2: 6.986, file_cluster_13: 7.472
- **Magnitude:** 1535.88 | **LOC:** 830 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (37.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 170 instances
* *Async & Concurrency (weighted view):* 1075
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 52`
* *Architecture:* Async & Concurrency `concurrency: 225`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 197`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` test, node:assert, selenium-webdriver, argumentValue, browsingContext, evaluateResult, protocolValue, realmInfo...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `javascript/atoms/test/inject_test.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.821)
- **Top Global Matches:** file_cluster_10: 4.821, file_cluster_2: 7.352, file_cluster_13: 7.765
- **Magnitude:** 1358.72 | **LOC:** 568 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (35.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.0%), Complexity Load (formerly Cognitive Load) (5.4%), Connectivity (formerly Api Exposure) (4.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 150`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` qunit.css, qunit.js, qunit_test_runner.js, test_bootstrap.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `javascript/selenium-webdriver/lib/webdriver.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.018)
- **Top Global Matches:** file_cluster_12: 7.018, file_cluster_15: 8.414, file_cluster_10: 8.74
- **Magnitude:** 1341.52 | **LOC:** 3402 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **22**; blast radius 1.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.1%)
- **Documentation Coverage:** 16.5468% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `getWsUrl` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* /** * Retrieves 'webSocketDebuggerUrl' by sending a http request using debugger address */
  * `createCDPConnection` **(Callbacks & Closures)** (Impact: 21.3)
    * *Intent:* /** * Creates a new WebSocket connection. */
  * `fromWireValue` **(Defensive Guards)** (Impact: 18.3)
    * *Intent:* /** * Converts a value from its JSON representation according to the WebDriver wire * protocol. Any ...
  * `toWireValue` **(Defensive Guards)** (Impact: 16.8)
    * *Intent:* * <li>if the object is a WebElement, the return value will be the element's * server ID * will be re...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 367
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 241`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 127`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 71`, Async & Concurrency `concurrency: 142`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 216`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.527
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.013938
  * `Imports (Out-Degree: 19):` bidi, CDPConnection, index, by, capabilities, command, error, dialog...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `dotnet/src/webdriver/BiDi/Network/INetworkModule.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.528)
- **Top Global Matches:** file_cluster_0: 9.528, file_cluster_13: 13.95, file_cluster_2: 14.029
- **Magnitude:** 1294.56 | **LOC:** 49 | **CtrlFlow:** 85.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 29`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `javascript/atoms/test/overflow_test.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.693)
- **Top Global Matches:** file_cluster_10: 5.693, file_cluster_13: 6.255, file_cluster_2: 6.999
- **Magnitude:** 1206.72 | **LOC:** 563 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.6%), Complexity Load (formerly Cognitive Load) (12.9%), Connectivity (formerly Api Exposure) (11.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 44`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 32`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` qunit.css, qunit.js, qunit_test_runner.js, test_bootstrap.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cpp/iedriver/Element.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.783)
- **Top Global Matches:** file_cluster_4: 6.783, file_cluster_6: 7.001, file_cluster_15: 14.386
- **Magnitude:** 1157.24 | **LOC:** 1880 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **11**; blast radius 0.337; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Element::IsObscured` **(Many-Argument Workhorses)** (Impact: 97.3)
  * `Element::GetLocation` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `Element::AppendFrameDetails` **(Compute Cores)** (Impact: 43.0)
  * `Element::IsImageMap` **(Compute Cores)** (Impact: 36.7)
  * `Element::GetClickableViewPortLocation` **(Many-Argument Workhorses)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 158 instances
* *State Mutation (weighted view):* 550
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 234`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.337
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.00715
  * `Imports (Out-Degree: 10):` Browser.h, Element.h, atoms.h, Script.h, StringUtilities.h, VariantUtilities.h, WebDriverConstants.h, algorithm...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `cpp/webdriver-interactions/interactions.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.586)
- **Top Global Matches:** file_cluster_15: 6.586, file_cluster_4: 7.365, file_cluster_16: 8.276
- **Magnitude:** 1084.02 | **LOC:** 887 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendKeys` **(Many-Argument Workhorses)** (Impact: 256.9)
  * `backgroundKeyDown` **(Many-Argument Workhorses)** (Impact: 30.7)
  * `backgroundKeyUp` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `fillEventData` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `mouseUpAt` **(Many-Argument Workhorses)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ctime, event_firing_thread.h, interactions.h, interactions_common.h, iostream, logging.h, stdafx.h, string
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rust/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.315)
- **Top Global Matches:** file_cluster_15: 8.315, file_cluster_0: 8.527, file_cluster_4: 8.567
- **Magnitude:** 991.26 | **LOC:** 1758 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **89**; blast radius 4.281; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (57.3%), Guard Balance (formerly Safety Score) (51.6%), Mutation Surface (formerly State Flux) (37.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `download_browser` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `setup` **(Compute Cores)** (Impact: 53.6)
  * `discover_local_browser` **(Compute Cores)** (Impact: 41.5)
  * `get_manager_by_browser` **(Compute Cores)** (Impact: 32.1)
    * *Intent:* // ---------------------------------------------------------- // Public functions // ---------------...
  * `general_discover_browser_version` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 68`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.281
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.004108
  * `Imports (Out-Degree: 17):` chrome, config, downloads, edge, electron, files, firefox, grid...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `javascript/atoms/dom.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.996)
- **Top Global Matches:** file_cluster_6: 6.996, file_cluster_4: 8.659, file_cluster_9: 15.763
- **Magnitude:** 944.44 | **LOC:** 1448 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (35.5%)
- **Documentation Coverage:** 11.5721% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getOverflowState` **(Compute Cores)** (Impact: 99.2)
    * *Intent:* /** * Returns the overflow state of the given element. * * If an optional coordinate or rectangle re...
  * `isShown_` **(Many-Argument Workhorses)** (Impact: 77.7)
    * *Intent:* /** * Extracted code from bot.dom.isShown. * * when determining whether it is shown. * to tell if th...
  * `appendVisibleTextLinesFromNodeInComposedDom_` **(Many-Argument Workhorses)** (Impact: 52.3)
    * *Intent:* /** */
  * `appendVisibleTextLinesFromElementCommon_` **(Many-Argument Workhorses)** (Impact: 48.3)
    * *Intent:* /** * Helper function used by bot.dom.appendVisibleTextLinesFromElement_ and * bot.dom.appendVisible...
  * `appendVisibleTextLinesFromTextNode_` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 43`
* *Risk/State:* State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 63`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/selenium/webdriver/remote/webdriver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.856)
- **Top Global Matches:** file_cluster_12: 6.856, file_cluster_5: 7.0, file_cluster_7: 9.728
- **Magnitude:** 918.52 | **LOC:** 1571 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **53**; blast radius 1.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (67.0%)
- **Documentation Coverage:** 16.1458% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_remote_connection` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `start_devtools` **(Stateful Encapsulated Methods)** (Impact: 17.5)
  * `create_matches` **(Compute Cores)** (Impact: 15.7)
  * `set_window_rect` **(Many-Argument Workhorses)** (Impact: 13.0)
    * *Intent:* """Set the window's position and size. Sets the x, y coordinates and height and width of the current...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 96 instances
* *Api Near Db Sink:* 17 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 141`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 94`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 86`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.022
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.007028
  * `Imports (Out-Degree: 37):` abc, base64, contextlib, copy, importlib, json, os, pkgutil...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `cpp/iedriver/IECommandExecutor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.273)
- **Top Global Matches:** file_cluster_4: 5.273, file_cluster_15: 9.369, file_cluster_16: 10.642
- **Magnitude:** 845.92 | **LOC:** 1720 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **28**; blast radius 0.843; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Debt Markers (formerly Tech Debt) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IECommandExecutor::OnAfterNewWindow` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `IECommandExecutor::HandleUnexpectedAlert` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `IECommandExecutor::OpenNewBrowserTab` **(Compute Cores)** (Impact: 38.6)
  * `IECommandExecutor::OnScriptWait` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `IECommandExecutor::DispatchCommand` **(I/O & Config Routines)** (Impact: 35.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 135`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.843
  * `Betweenness (structural):` 0.000401 | `Closeness (structural):` 0.014397
  * `Imports (Out-Degree: 38):` Alert.h, Browser.h, BrowserFactory.h, CommandExecutor.h, CommandHandlerRepository.h, CookieManager.h, Element.h, ElementFinder.h...
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `java/src/org/openqa/selenium/support/ui/ExpectedConditions.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_5: 6.907, file_cluster_7: 9.794, file_cluster_12: 10.176
- **Magnitude:** 822.82 | **LOC:** 1855 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **21**; blast radius 0.869; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.5%), Connectivity (formerly Api Exposure) (74.0%), Guard Balance (formerly Safety Score) (72.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.3%)
- **Documentation Coverage:** 58.9226% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `or` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* /** * An expectation with the logical or condition of the given list of conditions. * * <p>Each cond...
  * `getAttributeOrCssValue` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `apply` **(Defensive Guards)** (Impact: 8.4)
  * `apply` **(Defensive Guards)** (Impact: 7.9)
  * `elementToBeClickable` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* /** * An expectation for checking an element is visible and enabled such that you can click it. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *Api Near Db Sink:* 2 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 106`, State Mutation `state_mutation: 112`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 165`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 91`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.869
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.010176
  * `Imports (Out-Degree: 13):` java.lang.System.lineSeparator, java.util.Collection, java.util.List, java.util.Objects.requireNonNullElse, java.util.Optional, java.util.logging.Level, java.util.logging.Logger, java.util.regex.Pattern...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `javascript/selenium-webdriver/test/select_test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.782)
- **Top Global Matches:** file_cluster_10: 4.782, file_cluster_2: 7.635, file_cluster_13: 7.906
- **Magnitude:** 809.76 | **LOC:** 283 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (46.9%), Guard Balance (formerly Safety Score) (39.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 78`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` test, node:assert, selenium-webdriver, select
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cpp/iedriver/BrowserFactory.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.539)
- **Top Global Matches:** file_cluster_4: 5.539, file_cluster_15: 10.162, file_cluster_9: 10.768
- **Magnitude:** 794.38 | **LOC:** 1594 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.159; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (92.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BrowserFactory::AttachToBrowserUsingActiveAccessibility` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `BrowserFactory::AttachToBrowserUsingShellWindows` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `BrowserFactory::LaunchBrowserProcess` **(Compute Cores)** (Impact: 34.0)
  * `BrowserFactory::GetZoomLevel` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `BrowserFactory::InvokeClearCacheUtility` **(Compute Cores)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 185`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 117`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.159
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.008034
  * `Imports (Out-Degree: 8):` BrowserFactory.h, FileUtilities.h, RegistryUtilities.h, StringUtilities.h, WebDriverConstants.h, ctime, exdispid.h, iepmapi.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `py/selenium/webdriver/common/bidi/browsing_context.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.998)
- **Top Global Matches:** file_cluster_12: 6.998, file_cluster_5: 8.089, file_cluster_15: 9.426
- **Magnitude:** 767.9 | **LOC:** 1061 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 0.205; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (76.7%), Debt Markers (formerly Tech Debt) (75.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_json` **(Defensive Guards)** (Impact: 32.1)
    * *Intent:* """Creates a BrowsingContextInfo instance from a dictionary. Args: json: A dictionary containing the...
  * `set_viewport` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `from_json` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* """Creates a UserPromptOpenedParams instance from a dictionary. Args: json: A dictionary containing ...
  * `from_json` **(Defensive Guards)** (Impact: 18.6)
    * *Intent:* """Creates a NavigationInfo instance from a dictionary. Args: json: A dictionary containing the navi...
  * `from_json` **(Defensive Guards)** (Impact: 17.1)
    * *Intent:* """Creates a UserPromptClosedParams instance from a dictionary. Args: json: A dictionary containing ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 86 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 141`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 49`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.205
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.005103
  * `Imports (Out-Degree: 2):` collections.abc, dataclasses, selenium.webdriver.common.bidi.common, selenium.webdriver.common.bidi.session, threading, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `java/src/org/openqa/selenium/grid/node/local/LocalNode.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.013)
- **Top Global Matches:** file_cluster_5: 7.013, file_cluster_12: 7.238, file_cluster_7: 9.907
- **Magnitude:** 741.66 | **LOC:** 1555 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **114**; blast radius 0.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (68.8%), Guard Balance (formerly Safety Score) (63.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.4%)
- **Documentation Coverage:** 94.3548% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newSession` **(Compute Cores)** (Impact: 38.4)
  * `createExternalSession` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `LocalNode` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `stopTimedOutSession` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `downloadFile` **(Defensive Guards)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 64 instances
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 149`
* *Architecture:* Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 114`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 36`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.215
  * `Betweenness (structural):` 0.000132 | `Closeness (structural):` 0.005721
  * `Imports (Out-Degree: 63):` com.github.benmanes.caffeine.cache.Cache, com.github.benmanes.caffeine.cache.Caffeine, com.github.benmanes.caffeine.cache.RemovalCause, com.github.benmanes.caffeine.cache.Ticker, com.google.common.annotations.VisibleForTesting, com.google.common.net.MediaType, java.io.Closeable, java.io.File...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `java/src/org/openqa/selenium/grid/node/kubernetes/KubernetesSessionFactory.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.256)
- **Top Global Matches:** file_cluster_5: 8.256, file_cluster_12: 10.179, file_cluster_7: 10.592
- **Magnitude:** 701.52 | **LOC:** 1438 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **95**; blast radius 0.155; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (67.7%), Complexity Load (formerly Cognitive Load) (34.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.2%)
- **Documentation Coverage:** 98.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluatePodStatus` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `buildJobSpec` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `buildJobSpecFromTemplate` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `apply` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `doWaitForPodRunning` **(Defensive Guards)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 274`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 90`, State Mutation `state_mutation: 141`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 95`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.155
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.000663
  * `Imports (Out-Degree: 36):` io.fabric8.kubernetes.api.model.Container, io.fabric8.kubernetes.api.model.ContainerBuilder, io.fabric8.kubernetes.api.model.ContainerPortBuilder, io.fabric8.kubernetes.api.model.DeletionPropagation, io.fabric8.kubernetes.api.model.EmptyDirVolumeSourceBuilder, io.fabric8.kubernetes.api.model.EnvVar, io.fabric8.kubernetes.api.model.EnvVarBuilder, io.fabric8.kubernetes.api.model.ObjectMetaBuilder...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cpp/iedriver/CommandHandlers/SendKeysCommandHandler.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.526)
- **Top Global Matches:** file_cluster_6: 5.526, file_cluster_4: 9.162, file_cluster_8: 15.914
- **Magnitude:** 691.76 | **LOC:** 1145 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SendKeysCommandHandler::ExecuteInternal` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `SendKeysCommandHandler::UploadFile` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `SendKeysCommandHandler::CreateActionSequencePayload` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `SendKeysCommandHandler::GetFileSelectionDialogCandidates` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `SendKeysCommandHandler::LegacySendKeysToFileUploadAlert` **(Many-Argument Workhorses)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` Browser.h, BrowserFactory.h, Element.h, IECommandExecutor.h, InputManager.h, StringUtilities.h, VariantUtilities.h, WindowUtilities.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `javascript/atoms/test/html5/storage_test.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.534)
- **Top Global Matches:** file_cluster_10: 4.534, file_cluster_2: 5.919, file_cluster_13: 6.821
- **Magnitude:** 690.09 | **LOC:** 233 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (42.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.0%), Complexity Load (formerly Cognitive Load) (5.5%), Connectivity (formerly Api Exposure) (4.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test_bootstrap.js, qunit.css, qunit.js, qunit_test_runner.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cpp/iedriver/CommandHandlers/NewSessionCommandHandler.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.631)
- **Top Global Matches:** file_cluster_4: 6.631, file_cluster_6: 8.712, file_cluster_9: 12.383
- **Magnitude:** 666.1 | **LOC:** 1046 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (69.3%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewSessionCommandHandler::ValidateCapabilities` **(Many-Argument Workhorses)** (Impact: 189.4)
  * `NewSessionCommandHandler::ValidateArguments` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `NewSessionCommandHandler::MatchCapabilities` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `NewSessionCommandHandler::ProcessCapabilities` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `NewSessionCommandHandler::SetProxySettings` **(Many-Argument Workhorses)** (Impact: 16.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 121`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` Alert.h, Browser.h, BrowserFactory.h, IECommandExecutor.h, InputManager.h, ProxyManager.h, WebDriverConstants.h, NewSessionCommandHandler.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `java/src/org/openqa/selenium/devtools/CdpClientGenerator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.303)
- **Top Global Matches:** file_cluster_5: 6.303, file_cluster_12: 7.887, file_cluster_7: 9.581
- **Magnitude:** 633.82 | **LOC:** 1438 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **38**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Debt Markers (formerly Tech Debt) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.8%)
- **Documentation Coverage:** 81.0995% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toMethodDeclaration` **(I/O & Config Routines)** (Impact: 17.7)
  * `toTypeDeclaration` **(I/O & Config Routines)** (Impact: 16.6)
  * `dumpMainClass` **(Defensive Guards)** (Impact: 14.1)
  * `toTypeDeclaration` **(I/O & Config Routines)** (Impact: 12.1)
  * `toMethodDeclaration` **(I/O & Config Routines)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 131`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 95`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` com.github.javaparser.ast.CompilationUnit, com.github.javaparser.ast.body.BodyDeclaration, com.github.javaparser.ast.body.ClassOrInterfaceDeclaration, com.github.javaparser.ast.body.ConstructorDeclaration, com.github.javaparser.ast.body.EnumDeclaration, com.github.javaparser.ast.body.MethodDeclaration, com.github.javaparser.ast.body.TypeDeclaration, com.github.javaparser.ast.stmt.BlockStmt...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `java/src/org/openqa/selenium/grid/node/kubernetes/KubernetesSessionFactoryProvider.java` (JAVA) | Magnitude: 7.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 11), Imports & Includes (import: 10), Public / Exported Surface (api: 3)
- `java/test/org/openqa/selenium/grid/node/NodeTest.java` (JAVA) | Magnitude: 276.32 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 831), Structural Keywords (return/def/void/export) (structural_boundaries: 289), Variable Declarations (core_var_decl: 213), snake_case Names (design_snake_case: 160)
- `java/src/org/openqa/selenium/WebDriver.java` (JAVA) | Magnitude: 106.08 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Documentation Blocks (doc: 53), Calls & Signatures With Arguments (args: 49), Function Declarations (func_start: 49)
- `dotnet/src/support/Events/EventFiringWebDriver.cs` (CSHARP) | Magnitude: 433.16 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1061), Documentation Blocks (doc: 605), Defensive Checks (assert/try/guards) (safety: 143), Public / Exported Surface (api: 102)
- `dotnet/test/webdriver/AlertsTests.cs` (CSHARP) | Magnitude: 115.24 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 426), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 54), Test Assertions (test: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `rb/lib/selenium/webdriver/support/escaper.rb` (RUBY) | Magnitude: 15.3 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Class / Struct Declarations (class_start: 4), Branches & Conditionals (branch: 3)
- `javascript/atoms/html5/storage.js` (JAVASCRIPT) | Magnitude: 52.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 15), Documentation Blocks (doc: 14)
- `javascript/atoms/test/keyboard_test.html` (HTML) | Magnitude: 84.28 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Variable Declarations (core_var_decl: 43), Test Assertions (test: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 35)
- `javascript/selenium-webdriver/remote/index.js` (JAVASCRIPT) | Magnitude: 202.02 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Documentation Blocks (doc: 54), Calls & Signatures With Arguments (args: 40)
- `javascript/webdriver/test/http/http_test.js` (JAVASCRIPT) | Magnitude: 83.3 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Calls & Signatures With Arguments (args: 45), Variable Declarations (core_var_decl: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `rb/lib/selenium/webdriver.rb` (RUBY) | Magnitude: 27.42 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Imports & Includes (import: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Documentation Blocks (doc: 14)
- `py/test/selenium/webdriver/common/proxy_tests.py` (PYTHON) | Magnitude: 61.0 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 39), Defensive Checks (assert/try/guards) (safety: 26)
- `javascript/webdriver/capabilities.js` (JAVASCRIPT) | Magnitude: 115.82 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Documentation Blocks (doc: 45), State Mutation (state_mutation: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 26)
- `javascript/selenium-webdriver/lib/script.js` (JAVASCRIPT) | Magnitude: 84.42 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Async & Concurrency (concurrency: 34), Variable Declarations (core_var_decl: 16)
- `rb/spec/unit/selenium/webdriver/common/interactions/interaction_spec.rb` (RUBY) | Magnitude: 22.28 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Function Declarations (func_start: 7), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `java/test/org/openqa/selenium/net/UrlCheckerTest.java` (JAVA) | Magnitude: 32.38 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 14), Calls & Signatures With Arguments (args: 10)
- `javascript/grid-ui/src/components/LiveView/LiveView.tsx` (TYPESCRIPT) | Magnitude: 54.2 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34), UI Components (ui_framework: 24)
- `java/src/org/openqa/selenium/manager/SeleniumManagerOutput.java` (JAVA) | Magnitude: 122.3 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Public / Exported Surface (api: 20), Variable Declarations (core_var_decl: 20)
- `java/src/org/openqa/selenium/grid/node/config/NodeOptions.java` (JAVA) | Magnitude: 306.84 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 610), Structural Keywords (return/def/void/export) (structural_boundaries: 165), Variable Declarations (core_var_decl: 101), Calls & Signatures With Arguments (args: 71)
- `java/test/org/openqa/selenium/remote/service/DriverCommandExecutorTest.java` (JAVA) | Magnitude: 23.94 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 82), Space Indentation (indent_spaces: 82), Test Assertions (test: 42), Imports & Includes (import: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `java/test/org/openqa/selenium/grid/config/MapConfigTest.java` (JAVA) | Magnitude: 18.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21)
- `java/src/org/openqa/selenium/OutputType.java` (JAVA) | Magnitude: 31.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)
- `common/src/web/click_jacker.html` (HTML) | Magnitude: 18.42 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 6)
- `java/test/org/openqa/selenium/interactions/ActionDurationTest.java` (JAVA) | Magnitude: 6.86 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 10), Time & Date Logic (time_date_logic: 10)
- `java/src/org/openqa/selenium/bidi/browsingcontext/ClipRectangle.java` (JAVA) | Magnitude: 14.36 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `java/src/org/openqa/selenium/bidi/browsingcontext/DownloadCanceled.java` (JAVA) | Magnitude: 7.7 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Explicit Casts & Conversions (explicit_casts: 4)
- `java/test/org/openqa/selenium/docker/internal/ReferenceTest.java` (JAVA) | Magnitude: 10.02 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 14), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `rb/lib/selenium/webdriver/remote/http/common.rb` (RUBY) | Magnitude: 105.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 20), State Mutation (state_mutation: 19)
- `py/test/unit/selenium/webdriver/remote/remote_connection_tests.py` (PYTHON) | Magnitude: 292.18 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 383), Structural Keywords (return/def/void/export) (structural_boundaries: 189), Variable Declarations (core_var_decl: 164), snake_case Names (design_snake_case: 164)
- `dotnet/src/webdriver/Remote/ReadOnlyDesiredCapabilities.cs` (CSHARP) | Magnitude: 65.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Documentation Blocks (doc: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 21)
- `dotnet/src/webdriver/CapabilityType.cs` (CSHARP) | Magnitude: 37.58 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 95), Space Indentation (indent_spaces: 54), Public / Exported Surface (api: 30), Global State (globals: 29)
- `py/test/selenium/webdriver/remote/remote_session_event_tests.py` (PYTHON) | Magnitude: 26.2 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Defensive Checks (assert/try/guards) (safety: 16), State Mutation (state_mutation: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `javascript/private/fragment.bzl` (PYTHON) | Magnitude: 52.56 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 15)
- `py/test/selenium/webdriver/common/w3c_interaction_tests.py` (PYTHON) | Magnitude: 184.7 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Variable Declarations (core_var_decl: 73), State Mutation (state_mutation: 70)
- `dotnet/paket.nuget_extension.bzl` (PYTHON) | Magnitude: 2.76 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `common/private/drivers.bzl` (PYTHON) | Magnitude: 13.56 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `rust/private/rustfmt_config.bzl` (PYTHON) | Magnitude: 3.76 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `dotnet/src/webdriver/Edge/EdgeOptions.cs` (CSHARP) | Magnitude: 9.58 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 48), Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `dotnet/src/webdriver/Internal/Logging/TextWriterHandler.cs` (CSHARP) | Magnitude: 3.78 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 7), Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `cpp/iedriver/cominterfaces.cpp` (CPP) | Magnitude: 12.08 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 3), Variable Declarations (core_var_decl: 3), Imports & Includes (import: 1)
- `rb/lib/selenium/webdriver/remote.rb` (RUBY) | Magnitude: 2.46 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Imports & Includes (import: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 4)
- `rb/lib/selenium/webdriver/common.rb` (RUBY) | Magnitude: 7.88 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 84), Imports & Includes (import: 84)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `py/test/selenium/webdriver/remote/remote_hub_connection_tests.py` (PYTHON) | Magnitude: 4.64 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 4), Imports & Includes (import: 4)
- `java/src/org/openqa/selenium/grid/web/HandlerNotFoundException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `dotnet/src/webdriver/PrintDocument.cs` (CSHARP) | Magnitude: 8.62 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 26), Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 3)
- `py/selenium/webdriver/safari/remote_connection.py` (PYTHON) | Magnitude: 13.24 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)
- `py/test/selenium/webdriver/firefox/ff_takes_full_page_screenshots_tests.py` (PYTHON) | Magnitude: 11.36 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `java/src/org/openqa/selenium/grid/sessionqueue/httpd/NewSessionQueueServer.java` (JAVA) | Magnitude: 34.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Imports & Includes (import: 26), Calls & Signatures With Arguments (args: 15)
- `java/src/org/openqa/selenium/grid/node/remote/RemoteNode.java` (JAVA) | Magnitude: 130.62 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Structural Keywords (return/def/void/export) (structural_boundaries: 124), Imports & Includes (import: 52), Variable Declarations (core_var_decl: 33)
- `java/src/org/openqa/selenium/grid/router/httpd/RouterServer.java` (JAVA) | Magnitude: 57.58 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Imports & Includes (import: 63), Variable Declarations (core_var_decl: 35)
- `java/src/org/openqa/selenium/grid/sessionmap/httpd/SessionMapServer.java` (JAVA) | Magnitude: 34.36 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Imports & Includes (import: 27), Calls & Signatures With Arguments (args: 15)
- `java/test/org/openqa/selenium/grid/router/SessionCleanUpTest.java` (JAVA) | Magnitude: 62.82 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 256), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Imports & Includes (import: 72), Variable Declarations (core_var_decl: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `java/src/org/openqa/selenium/manager/SeleniumManager.java` (JAVA) | Magnitude: 147.64 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 200), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 51), Branches & Conditionals (branch: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `py/selenium/webdriver/firefox/remote_connection.py` (PYTHON) | Magnitude: 15.38 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 7)
- `java/test/org/openqa/selenium/grid/sessionmap/jdbc/JdbcBackedSessionMapTest.java` (JAVA) | Magnitude: 29.58 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Imports & Includes (import: 23), Variable Declarations (core_var_decl: 19)
- `java/src/org/openqa/selenium/bidi/browsingcontext/UserPromptOpened.java` (JAVA) | Magnitude: 43.84 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 8)
- `java/test/org/openqa/selenium/support/pagefactory/internal/LocatingElementHandlerTest.java` (JAVA) | Magnitude: 19.02 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Test Assertions (test: 16), Imports & Includes (import: 15)
- `java/test/org/openqa/selenium/environment/GlobalTestEnvironment.java` (JAVA) | Magnitude: 26.82 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `dotnet/src/webdriver/BiDi/Json/Converters/InputOriginConverter.cs` (CSHARP) | Magnitude: 18.9 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `dotnet/src/webdriver/BiDi/BrowsingContext/BrowsingContextNetworkModule.cs` -> Churn: **65.67%** | Cog Load: 68.7081% | Debt: 21.8743%
- `dotnet/src/webdriver/BiDi/Input/InputModule.cs` -> Churn: **65.67%** | Cog Load: 95.4372% | Debt: 99.593%
- `dotnet/src/webdriver/BiDi/Broker.cs` -> Churn: **61.75%** | Cog Load: 89.6279% | Debt: 35.6825%
- `dotnet/src/webdriver/BiDi/Module.cs` -> Churn: **54.11%** | Cog Load: 0.0% | Debt: 81.7574%
- `dotnet/src/webdriver/BiDi/Script/ScriptModule.cs` -> Churn: **52.4%** | Cog Load: 94.6137% | Debt: 71.1229%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `javascript/atoms/test/inject_test.html` -> **Simon Mavi Stewart** (100.0% isolated ownership) | Magnitude: 1358.72
- `dotnet/src/webdriver/BiDi/Network/INetworkModule.cs` -> **Nikolay Borisenko** (100.0% isolated ownership) | Magnitude: 1294.56
- `javascript/atoms/test/overflow_test.html` -> **Simon Mavi Stewart** (100.0% isolated ownership) | Magnitude: 1206.72
- `javascript/atoms/dom.js` -> **Simon Mavi Stewart** (100.0% isolated ownership) | Magnitude: 944.44
- `java/src/org/openqa/selenium/support/ui/ExpectedConditions.java` -> **Andrei Solntsev** (100.0% isolated ownership) | Magnitude: 822.82

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `java/src/org/openqa/selenium/remote/RemoteWebDriver.java` -> **Severity: 0.28** (Bridge: 0.0036 * Flux: 78.3733%)
- `rb/lib/selenium/webdriver.rb` -> **Severity: 0.153** (Bridge: 0.0016 * Flux: 96.0834%)
- `java/src/org/openqa/selenium/json/JsonTypeCoercer.java` -> **Severity: 0.078** (Bridge: 0.0008 * Flux: 99.9451%)
- `java/src/org/openqa/selenium/remote/codec/w3c/W3CHttpResponseCodec.java` -> **Severity: 0.067** (Bridge: 0.0007 * Flux: 100.0%)
- `java/src/org/openqa/selenium/grid/node/CustomLocatorHandler.java` -> **Severity: 0.058** (Bridge: 0.0006 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `java/src/org/openqa/selenium/internal/Require.java` -> **Severity: 8.154** (Embedded: 0.1426 * Error Risk: 57.1662%)
- `java/src/org/openqa/selenium/Capabilities.java` -> **Severity: 6.017** (Embedded: 0.0752 * Error Risk: 80.0%)
- `java/src/org/openqa/selenium/net/HostIdentifier.java` -> **Severity: 5.076** (Embedded: 0.0635 * Error Risk: 80.0%)
- `java/src/org/openqa/selenium/MutableCapabilities.java` -> **Severity: 4.824** (Embedded: 0.0657 * Error Risk: 73.4783%)
- `java/src/org/openqa/selenium/WebDriverException.java` -> **Severity: 4.596** (Embedded: 0.0862 * Error Risk: 53.3284%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `java/src/org/openqa/selenium/internal/Require.java` -> **Severity: 4260.7** (Blast Radius: 42.607 * Doc Risk: 100.0%)
- `java/src/org/openqa/selenium/WebDriverException.java` -> **Severity: 1725.371** (Blast Radius: 21.175 * Doc Risk: 81.4815%)
- `rb/lib/selenium/webdriver.rb` -> **Severity: 949.1** (Blast Radius: 9.491 * Doc Risk: 100.0%)
- `java/src/org/openqa/selenium/UsernameAndPassword.java` -> **Severity: 798.4** (Blast Radius: 7.984 * Doc Risk: 100.0%)
- `rb/spec/unit/selenium/webdriver/spec_helper.rb` -> **Severity: 703.2** (Blast Radius: 7.032 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 476 literal sites + 31 sites through wrappers = 507
- **`panics_and_aborts`:** 2748 literal sites + 47 sites through wrappers = 2795

- `get_stdout` (function, debug_prints, primitive): 10 call sites in 6 files -- `rust/tests/common.rs`
- `info` (function, debug_prints, primitive): 7 call sites in 1 files -- `javascript/selenium-webdriver/testing/index.js`
- `JsonConfig` (function, panics_and_aborts, primitive): 6 call sites in 2 files -- `java/src/org/openqa/selenium/grid/config/JsonConfig.java`
- `files` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `java/test/org/openqa/selenium/bidi/browser/BrowserCommandsTest.java`
- `fromUri` (function, panics_and_aborts, primitive): 4 call sites in 3 files -- `java/src/org/openqa/selenium/net/Urls.java`
- `verifyNoCommands` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `java/test/org/openqa/selenium/remote/RemoteWebDriverInitializationTest.java`
- `createUri` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `java/test/org/openqa/selenium/grid/distributor/selector/DefaultSlotSelectorTest.java`
- `ResetGlobalLog` (function, debug_prints, primitive): 2 call sites in 1 files -- `dotnet/test/webdriver/Firefox/FirefoxDriverServiceTests.cs`
- `ResetGlobalLog` (function, debug_prints, primitive): 2 call sites in 1 files -- `dotnet/test/webdriver/Internal/Logging/LogTests.cs`
- `createUri` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `java/test/org/openqa/selenium/grid/distributor/DistributorTestBase.java`
- `createUri` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `java/test/org/openqa/selenium/grid/distributor/selector/GreedySlotSelectorTest.java`
- `fail` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `javascript/selenium-webdriver/test/lib/until_test.js`
*(+24 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 103683 call pairs -- scoped 32.6%, unique 0.9%, ambiguous 22.0%, external 44.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 58411 | 35.0% | 0.9% | 23.3% | 40.8% |
| csharp | 13847 | 32.3% | 2.3% | 22.4% | 43.0% |
| python | 9606 | 29.7% | 0.0% | 35.6% | 34.7% |
| javascript | 7073 | 30.9% | 0.0% | 19.4% | 49.6% |
| cpp | 5216 | 30.5% | 0.3% | 11.3% | 57.9% |
| ruby | 3863 | 18.5% | 2.4% | 16.4% | 62.7% |
| rust | 2426 | 41.6% | 0.0% | 3.2% | 55.2% |
| html | 2262 | 15.3% | 0.0% | 0.0% | 84.6% |
| typescript | 748 | 13.0% | 0.0% | 2.8% | 84.2% |
| c | 99 | 49.5% | 2.0% | 17.2% | 31.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2767 source files by call graph, 136 headers by include count, 1113 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `java/src/org/openqa/selenium/internal/Require.java` | 404 (+2 possible) | 947 | 1653 |
| `java/src/org/openqa/selenium/remote/http/HttpMessage.java` | 145 (+14 possible) | 252 | 249 |
| `java/src/org/openqa/selenium/remote/http/ClientConfig.java` | 133 (+1 possible) | 248 | 364 |
| `java/src/org/openqa/selenium/By.java` | 128 (+13 possible) | 915 | 1044 |
| `java/src/org/openqa/selenium/ImmutableCapabilities.java` | 114 (+5 possible) | 392 | 221 |

| Header | Files that include it |
|---|---|
| `cpp/webdriver-server/errorcodes.h` | 75 |
| `cpp/iedriver/IECommandExecutor.h` | 64 |
| `cpp/iedriver/Browser.h` | 61 |
| `cpp/iedriver/IECommandHandler.h` | 58 |
| `cpp/webdriver-interactions/logging.h` | 41 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 365 | 706 | 0 |
| org.jspecify | 361 | 395 | 0 |
| org.assertj | 354 | 563 | 0 |
| com.google.auto | 57 | 57 | 0 |
| org.mockito | 55 | 246 | 0 |
| react | 39 | 39 | 0 |
| com.google.common | 33 | 50 | 0 |
| @mui/material | 28 | 87 | 0 |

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
