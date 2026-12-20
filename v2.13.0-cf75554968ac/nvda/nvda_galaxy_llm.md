# ARCHITECTURAL_BRIEF: nvda
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nvaccess/nvda.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 914 analyzed artifact(s), 160224 LOC.
- **Load-bearing artifact:** `source/controlTypes/__init__.py` -- 116 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `source/core.py` -- pulls in 74 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `source/speech/speech.py` at magnitude 4630.2 (structural weight, not risk).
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
| Total Artifacts | 1364 |
| Analyzed Artifacts (Scanned) | 914 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 450 |
| Total LOC | 160224 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 67.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5428 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0207 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 32.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.3731 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 91 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 691 | 141456 | 75.6% |
| CPP | 107 | 16209 | 11.7% |
| MARKDOWN | 66 | 0 | 7.2% |
| YAML | 15 | 1703 | 1.6% |
| POWERSHELL | 14 | 381 | 1.5% |
| BATCH | 7 | 61 | 0.8% |
| PLAINTEXT | 5 | 0 | 0.5% |
| MAKEFILE | 4 | 117 | 0.4% |
| XML | 2 | 0 | 0.2% |
| CSS | 2 | 208 | 0.2% |
| HTML | 1 | 89 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 913 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 21%, Data / Markup / Trivial 20%, Encapsulated Accessors Files 13%, Declarative / Non-Code 13%, Parameter Forwarders Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 843 | 92.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 71 | 7.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 450*

**Composition by Extension & Reason:**
- `.dic`: 129x Excluded (Unsupported Extension: '.dic')
- `.po`: 64x Excluded (Unsupported Extension: '.po')
- `.xliff`: 59x Excluded (Unsupported Extension: '.xliff')
- `no_extension`: 28x Unsupported Format (.undeterminable), 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 38x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Lexical Monotony: High structural repetition detected in 5023 LOC), 2x Excluded (Lexical Monotony: High structural repetition detected in 5111 LOC)
- `.ini`: 24x Excluded (Unsupported Extension: '.ini')
- `.wav`: 16x Excluded (Explicitly Denied Extension: '.wav')
- `.ttf`: 13x Excluded (Explicitly Denied Extension: '.ttf')
- `.robot`: 8x Excluded (Unsupported Extension: '.robot')
- `.pot`: 7x Excluded (Unsupported Extension: '.pot')
- `.acf`: 5x Excluded (Unsupported Extension: '.acf')
- `.idl`: 5x Excluded (Unsupported Extension: '.idl')
- `.cs`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rs`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.subst`: 3x Excluded (Unsupported Extension: '.subst')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.8 | 26.9 | 18.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.2 | 53.4 | 58.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.6 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.0 | 11.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 63.4 | 99.4 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.1 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.1 | 72.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1470 | 340 | 5 | `source/gui/settingsDialogs.py` |
| cleanup | 1098 | 255 | 3 | `tests/unit/test_speechManager/__init__.py` |
| guards | 10788 | 542 | 33 | `source/NVDAObjects/IAccessible/__init__.py` |
| danger | 4566 | 453 | 12 | `source/oleTypes.py` |
| concurrency | 743 | 164 | 3 | `source/speech/speech.py` |
| connectivity | 9406 | 664 | 27 | `source/globalCommands.py` |
| io | 486 | 97 | 1 | `source/markdownTranslate.py` |
| crypto | 12 | 6 | 0 | `source/_remoteClient/server.py` |
| ipc | 101 | 43 | 0 | `source/COMRegistrationFixes/__init__.py` |
| time | 163 | 55 | 0 | `source/gui/settingsDialogs.py` |
| serialization | 35 | 17 | 0 | `source/addonStore/dataManager.py` |
| regex | 167 | 55 | 0 | `source/markdownTranslate.py` |
| events | 1959 | 244 | 6 | `source/core.py` |
| tests | 3229 | 87 | 0 | `tests/unit/test_config.py` |
| docs | 5088 | 599 | 15 | `source/winBindings/kernel32.py` |
| debt | 522 | 138 | 1 | `tests/unit/test_extensionPoints.py` |
| mutation | 67194 | 739 | 196 | `source/gui/settingsDialogs.py` |
| dead_code | 1944 | 244 | 6 | `tests/unit/test_config.py` |
| credential | 13 | 3 | 0 | `.github/workflows/testAndPublish.yml` |
| threat | 10 | 5 | 0 | `source/brailleDisplayDrivers/ecoBraille.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 4 | 2 | 0 | `tests/system/robot/chromeTests.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `source/markdownTranslate.py` (Hits: 42)
- `source/installer.py` (Hits: 28)
- `source/l10nUtil.py` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`source/controlTypes/__init__.py`) — 116 inbound connections
2. **api.py** (`source/api.py`) — 94 inbound connections
3. **winUser.py** (`source/winUser.py`) — 92 inbound connections
4. **appModuleHandler.py** (`source/appModuleHandler.py`) — 88 inbound connections
5. **braille.py** (`source/braille.py`) — 84 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **core.py** (`source/core.py`) — 74 outbound dependencies
2. **settingsDialogs.py** (`source/gui/settingsDialogs.py`) — 71 outbound dependencies
3. **braille.py** (`source/braille.py`) — 58 outbound dependencies
4. **globalCommands.py** (`source/globalCommands.py`) — 57 outbound dependencies
5. **__init__.py** (`source/NVDAObjects/IAccessible/__init__.py`) — 54 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `MshtmlVBufBackend_t::fillVBuf` **(Many-Argument Workhorses)** (@ `nvdaHelper/vbufBackends/mshtml/mshtml.cpp`) -> Impact: **946.1** | LOC: 588
- `GeckoVBufBackend_t::fillVBuf` **(Many-Argument Workhorses)** (@ `nvdaHelper/vbufBackends/gecko_ia2/gecko_ia2.cpp`) -> Impact: **915.6** | LOC: 853
- `getFormatFieldSpeech` **(Many-Argument Workhorses)** (@ `source/speech/speech.py`) -> Impact: **689.6** | LOC: 499
  * *Intent:* # C901 'getFormatFieldSpeech' is too complex # Note: when working on getFormatFieldSpeech, look for opportunities to simplify # and move logic out int...
- `AdobeAcrobatVBufBackend_t::fillVBuf` **(Many-Argument Workhorses)** (@ `nvdaHelper/vbufBackends/adobeAcrobat/adobeAcrobat.cpp`) -> Impact: **419.9** | LOC: 418
- `getTextInfoSpeech` **(Many-Argument Workhorses)** (@ `source/speech/speech.py`) -> Impact: **388.3** | LOC: 386
  * *Intent:* # C901 'getTextInfoSpeech' is too complex # Note: when working on getTextInfoSpeech, look for opportunities to simplify # and move logic out into smal...
- `getControlFieldSpeech` **(Many-Argument Workhorses)** (@ `source/speech/speech.py`) -> Impact: **257.1** | LOC: 327
  * *Intent:* # C901 'getControlFieldSpeech' is too complex # Note: when working on getControlFieldSpeech, look for opportunities to simplify # and move logic out i...
- `_getTextWithFieldsForUIARange` **(Many-Argument Workhorses)** (@ `source/NVDAObjects/UIA/__init__.py`) -> Impact: **249.5** | LOC: 310
  * *Intent:* # C901 '_getTextWithFieldsForUIARange' is too complex # Note: when working on getPropertiesBraille, look for opportunities to simplify # and move logi...
- `generateXMLAttribsForFormatting` **(Many-Argument Workhorses)** (@ `nvdaHelper/remote/winword.cpp`) -> Impact: **244.0** | LOC: 176
- `winEventProcHook` **(Many-Argument Workhorses)** (@ `nvdaHelper/remote/ia2LiveRegions.cpp`) -> Impact: **185.8** | LOC: 152
- `getPresentationCategory` **(Many-Argument Workhorses)** (@ `source/textInfos/__init__.py`) -> Impact: **182.5** | LOC: 172

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `source` | 101 | 33901.94 | 40.09% | 5.66% |
| `source/gui` | 19 | 8619.74 | 42.42% | 5.92% |
| `source/NVDAObjects/IAccessible` | 21 | 8440.06 | 43.25% | 26.56% |
| `source/appModules` | 79 | 8142.9 | 32.03% | 57.86% |
| `source/NVDAObjects/window` | 10 | 7270.74 | 60.22% | 3.61% |
| `source/speech` | 11 | 6253.9 | 30.87% | 1.22% |
| `nvdaHelper/remote` | 37 | 6220.92 | 30.7% | 26.43% |
| `source/brailleDisplayDrivers` | 22 | 5986.78 | 49.82% | 32.76% |
| `source/NVDAObjects/UIA` | 10 | 5714.74 | 54.34% | 7.06% |
| `tests/unit` | 41 | 5154.54 | 8.7% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `nvdaHelper/local/nvdaControllerInternal.cpp` -> **100.0%** Exposure
- `source/brailleDisplayDrivers/brltty.py` -> **99.9994%** Exposure
- `source/_bridge/components/services/nvwave.py` -> **99.9991%** Exposure
- `source/appModules/mmc.py` -> **99.999%** Exposure
- `source/appModules/shellexperiencehost.py` -> **99.9925%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ci/scripts/setBuildVersionVars.ps1` -> **100.0%** Exposure
- `ci/scripts/setSconsArgs.ps1` -> **100.0%** Exposure
- `ci/scripts/mozillaSyms.py` -> **100.0%** Exposure
- `site_scons/site_tools/doxygen.py` -> **100.0%** Exposure
- `site_scons/site_tools/msrpc.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/unit/test_extensionPoints.py` -> **40** Orphaned Functions | **58** Duplicates
- `tests/unit/test_config.py` -> **77** Orphaned Functions | **0** Duplicates
- `source/appModules/powerpnt.py` -> **57** Orphaned Functions | **2** Duplicates
- `nvdaHelper/vbufBase/storage.cpp` -> **54** Orphaned Functions | **0** Duplicates
- `tests/unit/test_messageDialog.py` -> **53** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5930` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `source/speech/speech.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.362)
- **Top Global Matches:** file_cluster_6: 6.362, file_cluster_4: 10.384, file_cluster_8: 15.682
- **Magnitude:** 4630.2 | **LOC:** 3171 | **CtrlFlow:** 35.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **43**; blast radius 1.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Complexity Load (formerly Cognitive Load) (83.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 83.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFormatFieldSpeech` **(Many-Argument Workhorses)** (Impact: 689.6)
    * *Intent:* # C901 'getFormatFieldSpeech' is too complex # Note: when working on getFormatFieldSpeech, look for ...
  * `getTextInfoSpeech` **(Many-Argument Workhorses)** (Impact: 388.3)
    * *Intent:* # C901 'getTextInfoSpeech' is too complex # Note: when working on getTextInfoSpeech, look for opport...
  * `getControlFieldSpeech` **(Many-Argument Workhorses)** (Impact: 257.1)
    * *Intent:* # C901 'getControlFieldSpeech' is too complex # Note: when working on getControlFieldSpeech, look fo...
  * `_getSpellingSpeechWithoutCharMode` **(Many-Argument Workhorses)** (Impact: 138.2)
  * `getPropertiesSpeech` **(Many-Argument Workhorses)** (Impact: 138.2)
    * *Intent:* # C901 'getPropertiesSpeech' is too complex # Note: when working on getPropertiesSpeech, look for op...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 687 instances
* *State Mutation (weighted view):* 2140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 584`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 766`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.884
  * `Betweenness (structural):` 0.008158 | `Closeness (structural):` 0.158197
  * `Imports (Out-Degree: 35):` .commands, .extensions, .languageHandling, .manager, .priorities, .sayAll, .shortcutKeys, .types...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `source/gui/settingsDialogs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.473)
- **Top Global Matches:** file_cluster_12: 7.473, file_cluster_16: 8.445, file_cluster_15: 8.699
- **Magnitude:** 3943.16 | **LOC:** 6712 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 18.8%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **71**; blast radius 1.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.5%)
- **Documentation Coverage:** 83.908% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeSettings` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `makeSettings` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `haveConfigDefaultsBeenRestored` **(Compute Cores)** (Impact: 37.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `makeSettings` **(Many-Argument Workhorses)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 441 instances
* *State Mutation (weighted view):* 2193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 411`, Structural Keywords (return/def/void/export) `structural_boundaries: 529`, Calls & Signatures With Arguments `args: 257`, Function Declarations `func_start: 246`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, State Mutation `state_mutation: 1311`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 206`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 68`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.803
  * `Betweenness (structural):` 0.018074 | `Closeness (structural):` 0.149384
  * `Imports (Out-Degree: 50):` .addonStoreGui.controls.messageDialogs, .dpiScalingHelper, .guiHelper, .nvdaControls, _magnifier.config, _magnifier.utils.types, _remoteClient, abc...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `source/globalCommands.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.438)
- **Top Global Matches:** file_cluster_12: 7.438, file_cluster_15: 7.838, file_cluster_13: 8.492
- **Magnitude:** 3689.28 | **LOC:** 5468 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **57**; blast radius 2.502; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%)
- **Documentation Coverage:** 96.1183% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `script_navigatorObject_current` **(Defensive Guards)** (Impact: 42.3)
  * `script_toggleScreenCurtain` **(Stateful Encapsulated Methods)** (Impact: 35.5)
  * `_reportFormattingHelper` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* # Report all formatting-related changes regardless of user settings # when explicitly requested. if ...
  * `script_reportLinkDestination` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `script_reportDetailsSummary` **(Compute Cores)** (Impact: 25.2)
    * *Intent:* """Report the annotation details summary for the single character under the caret or the object with...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 537 instances
* *State Mutation (weighted view):* 1734
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 508`, Structural Keywords (return/def/void/export) `structural_boundaries: 501`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 272`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 660`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 263`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.502
  * `Betweenness (structural):` 0.024728 | `Closeness (structural):` 0.15765
  * `Imports (Out-Degree: 55):` NVDAObjects, NVDAObjects.UIA, _magnifier, _magnifier.commands, _remoteClient, annotation, api, appModuleHandler...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `source/braille.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.795)
- **Top Global Matches:** file_cluster_4: 7.795, file_cluster_12: 8.808, file_cluster_5: 10.016
- **Magnitude:** 3652.74 | **LOC:** 4054 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **58**; blast radius 8.109; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (48.9%)
- **Documentation Coverage:** 62.8472% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_addTextWithFields` **(Stateful Encapsulated Methods)** (Impact: 88.5)
  * `getPropertiesBraille` **(Compute Cores)** (Impact: 85.0)
    * *Intent:* # C901 'getPropertiesBraille' is too complex # Note: when working on getPropertiesBraille, look for ...
  * `getFormatFieldBraille` **(Many-Argument Workhorses)** (Impact: 72.9)
    * *Intent:* """Generates the braille text for the given format field. @param field: The format field to examine....
  * `getControlFieldBraille` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `_getControlFieldForReportStart` **(Many-Argument Workhorses)** (Impact: 59.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 563 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 1836
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 536`, Structural Keywords (return/def/void/export) `structural_boundaries: 491`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 710`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 124`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 76`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 98`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.109
  * `Betweenness (structural):` 0.039393 | `Closeness (structural):` 0.187473
  * `Imports (Out-Degree: 48):` NVDAObjects, annotation, api, autoSettingsUtils.driverSetting, baseObject, bdDetect, brailleDisplayDrivers, brailleInput...
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/UIA/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.638)
- **Top Global Matches:** file_cluster_4: 7.638, file_cluster_12: 8.558, file_cluster_16: 9.471
- **Magnitude:** 2861.62 | **LOC:** 2794 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **39**; blast radius 2.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 90.8% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getTextWithFieldsForUIARange` **(Many-Argument Workhorses)** (Impact: 249.5)
    * *Intent:* # C901 '_getTextWithFieldsForUIARange' is too complex # Note: when working on getPropertiesBraille, ...
  * `findOverlayClasses` **(Many-Argument Workhorses)** (Impact: 166.1)
    * *Intent:* # C901 'findOverlayClasses' is too complex # Note: when working on findOverlayClasses, look for oppo...
  * `_getFormatFieldAtRange` **(Many-Argument Workhorses)** (Impact: 71.8)
  * `_get_states` **(Defensive Guards)** (Impact: 46.0)
  * `_getTextWithFields_text` **(Many-Argument Workhorses)** (Impact: 43.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 412 instances
* *State Mutation (weighted view):* 1328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 426`, Structural Keywords (return/def/void/export) `structural_boundaries: 472`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 504`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 169`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.86
  * `Betweenness (structural):` 0.013285 | `Closeness (structural):` 0.155323
  * `Imports (Out-Degree: 34):` .VisualStudio, .chromium, .excel, .spartanEdge, .sysListView32, .web, .winConsoleUIA, .wordDocument...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/IAccessible/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.498)
- **Top Global Matches:** file_cluster_12: 8.498, file_cluster_4: 8.925, file_cluster_16: 10.071
- **Magnitude:** 2698.58 | **LOC:** 2697 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **54**; blast radius 4.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.3%), Complexity Load (formerly Cognitive Load) (65.9%), Connectivity (formerly Api Exposure) (56.3%)
- **Documentation Coverage:** 94.9807% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findOverlayClasses` **(Many-Argument Workhorses)** (Impact: 139.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 74.8)
    * *Intent:* # C901: 'IAccessible.__init__' is too complex
  * `normalizeIA2TextFormatField` **(Defensive Guards)** (Impact: 44.2)
  * `_isEqual` **(Compute Cores)** (Impact: 42.5)
  * `kwargsFromSuper` **(Many-Argument Workhorses)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 424 instances
* *State Mutation (weighted view):* 1324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 391`, Structural Keywords (return/def/void/export) `structural_boundaries: 615`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 476`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 128`, Imports & Includes `import: 67`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 268`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.882
  * `Betweenness (structural):` 0.01845 | `Closeness (structural):` 0.157017
  * `Imports (Out-Degree: 40):` .MSHTML, .adobeAcrobat, .chromium, .mozilla, .msOffice, .mscandui, .webKit, .winConsole...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/window/excel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_12: 6.649, file_cluster_16: 8.956, file_cluster_15: 9.446
- **Magnitude:** 2280.56 | **LOC:** 2645 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **50**; blast radius 0.846; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 94.1896% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getFormatFieldAndOffsets` **(Many-Argument Workhorses)** (Impact: 62.8)
  * `populateHeaderCellTrackerFromNames` **(Defensive Guards)** (Impact: 34.3)
  * `iterate` **(Compute Cores)** (Impact: 34.2)
    * *Intent:* """ returns a generator that emits L{QuickNavItem} objects for this collection. @param position: an ...
  * `setAsHeaderCell` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `forgetHeaderCell` **(Compute Cores)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 294 instances
* *State Mutation (weighted view):* 1107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 540`, Calls & Signatures With Arguments `args: 206`, Function Declarations `func_start: 200`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 519`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 165`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.846
  * `Betweenness (structural):` 0.002755 | `Closeness (structural):` 0.130001
  * `Imports (Out-Degree: 38):` ..NVDAObjectTextInfo, .Window, ._msOffice, ._msOfficeChart, .excelCellBorder, NVDAHelper, NVDAHelper.localLib, NVDAState...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `nvdaHelper/vbufBackends/mshtml/mshtml.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_8: 7.656, file_cluster_6: 10.734, file_cluster_4: 19.084
- **Magnitude:** 2155.14 | **LOC:** 1425 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MshtmlVBufBackend_t::fillVBuf` **(Many-Argument Workhorses)** (Impact: 946.1)
  * `fillVBuf_helper_collectAndUpdateTableInfo` **(Many-Argument Workhorses)** (Impact: 108.9)
  * `getIAccessibleInfo` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `LocateHTMLElementInDocument` **(Compute Cores)** (Impact: 55.1)
  * `getAttributesFromHTMLDOMNode` **(Many-Argument Workhorses)** (Impact: 38.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 721
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 290`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 245`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001094
  * `Imports (Out-Degree: 11):` algorithm, atlcomcli.h, log.h, map, mshtml.h, node.h, oleacc.h, oleidl.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/window/winword.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.97)
- **Top Global Matches:** file_cluster_4: 6.97, file_cluster_16: 7.793, file_cluster_12: 7.81
- **Magnitude:** 2084.18 | **LOC:** 2230 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **39**; blast radius 0.653; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%)
- **Documentation Coverage:** 94.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_normalizeControlField` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `_normalizeFormatField` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `move` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `getTextWithFields` **(Defensive Guards)** (Impact: 41.1)
    * *Intent:* # C901 'getTextWithFields' is too complex # Note: when working on getTextWithFields, look for opport...
  * `_iterHeadings` **(Stateful Encapsulated Methods)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 290 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 1135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 337`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 555`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 120`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.653
  * `Betweenness (structural):` 0.001751 | `Closeness (structural):` 0.129509
  * `Imports (Out-Degree: 34):` ..behaviors, .Window, ._msOffice, ._msOfficeChart, NVDAHelper, XMLFormatting, braille, browseMode...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `source/browseMode.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.547)
- **Top Global Matches:** file_cluster_4: 6.547, file_cluster_12: 8.153, file_cluster_16: 9.647
- **Magnitude:** 1958.42 | **LOC:** 2729 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **45**; blast radius 1.334; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%), Guard Balance (formerly Safety Score) (71.3%)
- **Documentation Coverage:** 76.5957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `event_gainFocus` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `_iterTextStyle` **(Many-Argument Workhorses)** (Impact: 60.7)
  * `shouldPassThrough` **(Many-Argument Workhorses)** (Impact: 55.5)
    * *Intent:* """Determine whether pass through mode should be enabled (focus mode) or disabled (browse mode) for ...
  * `_expandStyle` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `_set_selection` **(Stateful Encapsulated Methods)** (Impact: 34.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 274 instances
* *State Mutation (weighted view):* 892
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 344`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 38`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.334
  * `Betweenness (structural):` 0.007474 | `Closeness (structural):` 0.149712
  * `Imports (Out-Degree: 33):` NVDAObjects, NVDAObjects.UIA.wordDocument, NVDAObjects.window.winword, abc, api, appModules.kindle, aria, braille...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `nvdaHelper/vbufBackends/gecko_ia2/gecko_ia2.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.193)
- **Top Global Matches:** file_cluster_4: 5.193, file_cluster_15: 10.168, file_cluster_12: 10.462
- **Magnitude:** 1630.34 | **LOC:** 1550 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.376; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GeckoVBufBackend_t::fillVBuf` **(Many-Argument Workhorses)** (Impact: 915.6)
  * `GeckoVBufBackend_t::renderThread_winEventProcHook` **(Many-Argument Workhorses)** (Impact: 123.1)
  * `fillTableHeaders` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `GeckoVBufBackend_t::fillVBufAriaDetails` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `GeckoVBufBackend_t::getSelectedItem` **(Type Conversions)** (Impact: 15.9)
    * *Intent:* /** * Get the selected item or the first item if no item is selected. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 115`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.376
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` atlcomcli.h, ia2utils.h, log.h, functional, gecko_ia2.h, ia2.h, map, memory...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `source/appModules/powerpnt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_12: 7.475, file_cluster_4: 7.738, file_cluster_16: 9.199
- **Magnitude:** 1627.52 | **LOC:** 1744 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **36**; blast radius 0.376; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getShapeText` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `_getFormatFieldAndOffsets` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_get_selection` **(Defensive Guards)** (Impact: 40.1)
    * *Intent:* """Fetches an NVDAObject representing the current presentation's selected slide, shape or text frame...
  * `_getShapeLocationText` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `_getOverlapText` **(Compute Cores)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 262 instances
* *State Mutation (weighted view):* 938
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 414`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.376
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 30):` NVDAObjects, NVDAObjects.IAccessible, NVDAObjects.behaviors, NVDAObjects.window, NVDAObjects.window._msOfficeChart, api, appModuleHandler, braille...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nvdaHelper/vbufBase/storage.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.252)
- **Top Global Matches:** file_cluster_4: 5.252, file_cluster_6: 9.501, file_cluster_15: 11.266
- **Magnitude:** 1439.3 | **LOC:** 1247 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 4.449; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (91.2%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VBufStorage_buffer_t::getLineOffsets` **(Many-Argument Workhorses)** (Impact: 129.6)
  * `VBufStorage_buffer_t::findNodeByAttributes` **(Many-Argument Workhorses)** (Impact: 102.5)
  * `VBufStorage_fieldNode_t::nextNodeInTree` **(Many-Argument Workhorses)** (Impact: 59.4)
    * *Intent:* //field node implementation
  * `VBufStorage_buffer_t::insertNode` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `VBufStorage_buffer_t::unlinkFieldNode` **(Compute Cores)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 625
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 231`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.449
  * `Betweenness (structural):` 5.3e-05 | `Closeness (structural):` 0.011816
  * `Imports (Out-Degree: 4):` algorithm, log.h, xml.h, fstream, iostream, iterator, list, map...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/IAccessible/MSHTML.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.285)
- **Top Global Matches:** file_cluster_12: 7.285, file_cluster_7: 9.092, file_cluster_5: 9.34
- **Magnitude:** 1316.98 | **LOC:** 1273 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **27**; blast radius 0.553; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (68.8%)
- **Documentation Coverage:** 97.2414% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 40.2)
  * `_get_states` **(Compute Cores)** (Impact: 32.4)
  * `findOverlayClasses` **(Defensive Guards)** (Impact: 27.6)
  * `kwargsFromSuper` **(Defensive Guards)** (Impact: 24.4)
  * `locateHTMLElementByID` **(Defensive Guards)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 623
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 237`
* *Architecture:* Public / Exported Surface `api: 78`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.553
  * `Betweenness (structural):` 0.000949 | `Closeness (structural):` 0.122272
  * `Imports (Out-Degree: 24):` ..InvalidNVDAObject, ..behaviors, ..window, .IAccessible, IAccessibleHandler, NVDAObjects.UIA, UIAHandler, api...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `nvdaHelper/remote/winword.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.26)
- **Top Global Matches:** file_cluster_8: 10.26, file_cluster_3: 14.003, file_cluster_6: 22.718
- **Magnitude:** 1304.86 | **LOC:** 1463 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.427; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateXMLAttribsForFormatting` **(Many-Argument Workhorses)** (Impact: 244.0)
  * `winword_getTextInRange_helper` **(Many-Argument Workhorses)** (Impact: 166.6)
  * `generateTableXML` **(Many-Argument Workhorses)** (Impact: 95.2)
  * `generateFormFieldXML` **(Many-Argument Workhorses)** (Impact: 79.0)
  * `generateInlineShapeXML` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* /** * Generates an opening tag for the first inline shape in this range if one exists. * If the func...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 98`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.427
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.009633
  * `Imports (Out-Degree: 8):` comdef.h, log.h, xml.h, nvdaHelperRemote.h, oleacc.h, optional, Constants.h, Fields.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/window/edit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_4: 6.259, file_cluster_16: 7.977, file_cluster_12: 8.01
- **Magnitude:** 1191.04 | **LOC:** 1118 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **24**; blast radius 1.091; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getFormatFieldAtRange` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* # C901 '_getFormatFieldAtRange' is too complex # Note: when working on _getFormatFieldAtRange look f...
  * `_getFormatFieldAndOffsets` **(Many-Argument Workhorses)** (Impact: 47.4)
    * *Intent:* # C901 '_getFormatFieldAndOffsets' is too complex # Note: when working on _getFormatFieldAndOffsets ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 23.9)
  * `_getEmbeddedObjectLabel` **(Defensive Guards)** (Impact: 20.0)
  * `_getTextRange` **(Many-Argument Workhorses)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 685
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 277`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.091
  * `Betweenness (structural):` 0.00058 | `Closeness (structural):` 0.135609
  * `Imports (Out-Degree: 20):` ..behaviors, .Window, NVDAHelper.localLib, api, colors, comInterfaces.tom, comtypes, config...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `source/_synthDrivers32/sapi4.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.569)
- **Top Global Matches:** file_cluster_12: 7.569, file_cluster_16: 7.808, file_cluster_4: 8.939
- **Magnitude:** 1169.38 | **LOC:** 1268 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.486; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (79.8%), Debt Markers (formerly Tech Debt) (76.4%)
- **Documentation Coverage:** 68.3453% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set_voice` **(Stateful Encapsulated Methods)** (Impact: 54.5)
  * `speak` **(Defensive Guards)** (Impact: 38.1)
  * `IAudio_UnClaim` **(Stateful Encapsulated Methods)** (Impact: 15.4)
    * *Intent:* """Releases the multimedia device asynchronously. Called after the engine completes writing all audi...
  * `_logTrace` **(Stateful Encapsulated Methods)** (Impact: 14.3)
    * *Intent:* """ Decorator that wraps the COM methods, logs the calls, and converts COMError exceptions to silent...
  * `_wrapper` **(Stateful Encapsulated Methods)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 154 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 562
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 254`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 56`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 31`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.486
  * `Betweenness (structural):` 0.000235 | `Closeness (structural):` 0.005238
  * `Imports (Out-Degree: 10):` ._sapi4, collections, comtypes, config, ctypes, ctypes.wintypes, datetime, enum...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/IAccessible/ia2TextMozilla.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_6: 7.436, file_cluster_8: 10.71, file_cluster_4: 14.992
- **Magnitude:** 1124.62 | **LOC:** 852 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 96.9697% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_findUnitEndpoints` **(Many-Argument Workhorses)** (Impact: 118.5)
  * `move` **(Stateful Encapsulated Methods)** (Impact: 65.4)
  * `_getText` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `_iterRecursiveText` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 44.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 195 instances
* *State Mutation (weighted view):* 600
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 210`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.098319
  * `Imports (Out-Degree: 10):` .IA2TextTextInfo, .IAccessible, NVDAHelper, NVDAObjects, NVDAObjects.IAccessible, api, comInterfaces, compoundDocuments...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `source/NVDAObjects/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.583)
- **Top Global Matches:** file_cluster_5: 7.583, file_cluster_12: 7.621, file_cluster_16: 10.02
- **Magnitude:** 1107.64 | **LOC:** 1658 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **33**; blast radius 6.083; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Connectivity (formerly Api Exposure) (65.4%)
- **Documentation Coverage:** 29.588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `_findSimpleNext` **(Stateful Encapsulated Methods)** (Impact: 41.8)
  * `_get_presentationType` **(Compute Cores)** (Impact: 34.7)
  * `event_mouseMove` **(Stateful Encapsulated Methods)** (Impact: 34.2)
  * `findBestAPIClass` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* """ Finds out the highest-level APIClass this object can get to given these kwargs, and updates the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 174`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 107`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.083
  * `Betweenness (structural):` 0.012352 | `Closeness (structural):` 0.176126
  * `Imports (Out-Degree: 29):` .lockscreen, NVDAObjects.window, annotation, api, appModuleHandler, aria, baseObject, braille...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `source/displayModel.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.9)
- **Top Global Matches:** file_cluster_12: 7.9, file_cluster_4: 8.543, file_cluster_5: 9.37
- **Magnitude:** 1099.62 | **LOC:** 791 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **20**; blast radius 1.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.8%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processFieldsAndRectsRangeReadingdirection` **(Many-Argument Workhorses)** (Impact: 103.2)
  * `_findCaretOffsetFromLocation` **(Stateful Encapsulated Methods)** (Impact: 32.9)
  * `_getFieldsInRange` **(Stateful Encapsulated Methods)** (Impact: 29.6)
  * `_get__storyFieldsAndRects` **(Defensive Guards)** (Impact: 28.3)
  * `processWindowChunksInLine` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 601
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 221`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.611
  * `Betweenness (structural):` 0.002678 | `Closeness (structural):` 0.158197
  * `Imports (Out-Degree: 16):` NVDAHelper, NVDAObjects.window, XMLFormatting, api, colors, ctypes, locationHelper, logHandler...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `source/UIAHandler/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.821)
- **Top Global Matches:** file_cluster_6: 8.821, file_cluster_4: 11.319, file_cluster_12: 16.813
- **Magnitude:** 1065.54 | **LOC:** 1536 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **33**; blast radius 7.278; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Connectivity (formerly Api Exposure) (60.5%)
- **Documentation Coverage:** 70.9677% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_isUIAWindowHelper` **(Many-Argument Workhorses)** (Impact: 103.5)
    * *Intent:* # C901: '_isUIAWindowHelper' is too complex # Note: when working on _isUIAWindowHelper, look for opp...
  * `IUIAutomationEventHandler_HandleAutomationEvent` **(Many-Argument Workhorses)** (Impact: 81.2)
  * `IUIAutomationPropertyChangedEventHandler_HandlePropertyChangedEvent` **(Many-Argument Workhorses)** (Impact: 60.7)
  * `IUIAutomationFocusChangedEventHandler_HandleFocusChangedEvent` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `IUIAutomationNotificationEventHandler_HandleNotificationEvent` **(Many-Argument Workhorses)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 114 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 392
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 164`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.278
  * `Betweenness (structural):` 0.035444 | `Closeness (structural):` 0.152806
  * `Imports (Out-Degree: 20):` .remote, .utils, IAccessibleHandler.internalWinEventHandler, NVDAHelper, NVDAObjects.UIA, NVDAObjects.window, api, appModuleHandler...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `source/IAccessibleHandler/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.925)
- **Top Global Matches:** file_cluster_6: 8.925, file_cluster_4: 12.236, file_cluster_8: 16.974
- **Magnitude:** 1047.06 | **LOC:** 1306 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **34**; blast radius 1.241; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Connectivity (formerly Api Exposure) (70.8%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `winEventToNVDAEvent` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* # C901 'winEventToNVDAEvent' is too complex # Note: when working on winEventToNVDAEvent, look for op...
  * `processFocusWinEvent` **(Many-Argument Workhorses)** (Impact: 48.1)
    * *Intent:* """checks to see if the focus win event is not the same as the existing focus, then converts the win...
  * `processGenericWinEvent` **(Many-Argument Workhorses)** (Impact: 43.8)
    * *Intent:* """Converts the win event to an NVDA event, Checks to see if this NVDAObject equals the current focu...
  * `processForegroundWinEvent` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* """checks to see if the foreground win event is not the same as the existing focus or any of its par...
  * `pumpAll` **(I/O & Config Routines)** (Impact: 30.2)
    * *Intent:* # C901 'pumpAll' is too complex
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 148 instances
* *State Mutation (weighted view):* 469
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 173`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.241
  * `Betweenness (structural):` 0.003816 | `Closeness (structural):` 0.148735
  * `Imports (Out-Degree: 24):` .internalWinEventHandler, .orderedWinEventLimiter, .types, .utils, JABHandler, NVDAObjects.IAccessible, NVDAObjects.IAccessible.mscandui, NVDAObjects.UIA.wordDocument...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `source/config/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.556)
- **Top Global Matches:** file_cluster_12: 6.556, file_cluster_5: 7.709, file_cluster_7: 8.986
- **Magnitude:** 1046.04 | **LOC:** 1434 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **35**; blast radius 0.892; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 41.0256% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__setitem__` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `__getitem__` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `deleteProfile` **(Defensive Guards)** (Impact: 25.2)
    * *Intent:* """Delete a profile. @param name: The name of the profile to delete. @type name: str @raise LookupEr...
  * `_setSystemConfig` **(Stateful Encapsulated Methods)** (Impact: 23.9)
  * `renameProfile` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* """Rename a profile. @param oldName: The current name of the profile. @type oldName: str @param newN...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 151 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 213`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 48`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.892
  * `Betweenness (structural):` 0.006958 | `Closeness (structural):` 0.122
  * `Imports (Out-Degree: 19):` .aggregatedSection, .configSpec, .featureFlag, .profileUpgrader, .registry, NVDAState, addonHandler, addonHandler.packaging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `nvdaHelper/remote/gdiHooks.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.555)
- **Top Global Matches:** file_cluster_4: 5.555, file_cluster_15: 8.886, file_cluster_16: 10.066
- **Magnitude:** 1045.96 | **LOC:** 1275 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.427; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%), Complexity Load (formerly Cognitive Load) (54.3%)
- **Documentation Coverage:** 92.1569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ExtTextOutHelper` **(Many-Argument Workhorses)** (Impact: 174.3)
    * *Intent:* */
  * `StretchBlt_helper` **(Many-Argument Workhorses)** (Impact: 95.9)
  * `fake_ScriptStringOut` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `charSetToCodePage` **(Compute Cores)** (Impact: 27.4)
    * *Intent:* //Converts a GDI font charset identifier to a Windows codePage identifier
  * `fake_ScriptStringAnalyse` **(Many-Argument Workhorses)** (Impact: 27.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 82`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.427
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.010178
  * `Imports (Out-Degree: 9):` algorithm, apiHook.h, lock.h, log.h, displayModel.h, dllmain.h, gdiHooks.h, list...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `source/textInfos/offsets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.342)
- **Top Global Matches:** file_cluster_4: 7.342, file_cluster_12: 8.063, file_cluster_16: 8.214
- **Magnitude:** 1030.88 | **LOC:** 796 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **15**; blast radius 1.488; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 77.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `move` **(Stateful Encapsulated Methods)** (Impact: 99.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 29.9)
    * *Intent:* """Constructor. Subclasses may extend this to perform implementation specific initialisation, callin...
  * `_get_boundingRects` **(Defensive Guards)** (Impact: 26.0)
    * *Intent:* # C901 '_get_boundingRects' is too complex # Note: when working on _get_boundingRects, look for oppo...
  * `_getUnitOffsets` **(Stateful Encapsulated Methods)** (Impact: 23.5)
    * *Intent:* """Gets the start and end offsets of the unit containing the given offset. :param unit: Any of UNIT_...
  * `findStartOfLine` **(Many-Argument Workhorses)** (Impact: 19.2)
    * *Intent:* """Searches backwards through the given text from the given offset, until it finds the offset that i...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 158 instances
* *State Mutation (weighted view):* 497
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.488
  * `Betweenness (structural):` 0.000734 | `Closeness (structural):` 0.141064
  * `Imports (Out-Degree: 8):` NVDAHelper, NVDAObjects, NVDAState, abc, config, ctypes, dataclasses, locationHelper...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `source/controlTypes/formatFields.py` (PYTHON) | Magnitude: 48.98 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 80), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/unit/test_bdDetect.py` (PYTHON) | Magnitude: 36.8 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 17), Test Assertions (test: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `nvdaHelper/remote/typedCharacter.cpp` (CPP) | Magnitude: 26.16 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Pointers & Addressing (pointers: 7), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 5)
- `source/gui/configManagement.py` (PYTHON) | Magnitude: 21.68 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 9), Documentation Blocks (doc: 6)
- `tests/unit/test_util/test_schedule.py` (PYTHON) | Magnitude: 86.16 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 99), State Mutation (state_mutation: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Test Assertions (test: 25)
- `source/speech/languageHandling.py` (PYTHON) | Magnitude: 73.64 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `source/addonStore/network.py` (PYTHON) | Magnitude: 177.14 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 200), Structural Keywords (return/def/void/export) (structural_boundaries: 82), State Mutation (state_mutation: 35), Variable Declarations (core_var_decl: 27)
- `source/systemUtils.py` (PYTHON) | Magnitude: 147.82 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 60), State Mutation (state_mutation: 33), Variable Declarations (core_var_decl: 30)
- `source/appModules/javaw.py` (PYTHON) | Magnitude: 34.04 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 5)
- `source/IAccessibleHandler/utils.py` (PYTHON) | Magnitude: 100.78 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), State Mutation (state_mutation: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 16)
- `source/appModules/lync.py` (PYTHON) | Magnitude: 101.22 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `source/synthDrivers/silence.py` (PYTHON) | Magnitude: 28.3 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 7), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `source/winBindings/advapi32.py` (PYTHON) | Magnitude: 44.54 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 94), State Mutation (state_mutation: 32), Documentation Blocks (doc: 19), Variable Declarations (core_var_decl: 18)
- `source/message.html` (HTML) | Magnitude: 98.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 16)
- `tests/unit/test_magnifier/test_focusManager.py` (PYTHON) | Magnitude: 74.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 155), Variable Declarations (core_var_decl: 78), camelCase Names (design_camel_case: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 37)
- `source/treeInterceptorHandler.py` (PYTHON) | Magnitude: 218.42 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Public / Exported Surface (api: 42), Calls & Signatures With Arguments (args: 41)
- `source/NVDAObjects/IAccessible/SysMonthCal32.py` (PYTHON) | Magnitude: 13.94 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `source/textInfos/__init__.py` (PYTHON) | Magnitude: 694.92 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 519), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Variable Declarations (core_var_decl: 116), State Mutation (state_mutation: 98)
- `source/synthDrivers/oneCore.py` (PYTHON) | Magnitude: 538.7 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 410), Structural Keywords (return/def/void/export) (structural_boundaries: 125), State Mutation (state_mutation: 119), Variable Declarations (core_var_decl: 80)
- `source/appModules/notepadPlusPlus.py` (PYTHON) | Magnitude: 29.92 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 6), Class / Struct Declarations (class_start: 5)
- `source/utils/tempFile.py` (PYTHON) | Magnitude: 5.1 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), PascalCase Names (design_pascal_case: 3)
- `source/gui/nvdaControls.py` (PYTHON) | Magnitude: 336.52 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 356), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 97), snake_case Names (design_snake_case: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `nvdaHelper/remote/gdiHooks.h` (CPP) | Magnitude: 3.36 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Preprocessor Directives & Macros (macros: 6), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `source/COMRegistrationFixes/__init__.py` (PYTHON) | Magnitude: 55.0 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 53), State Mutation (state_mutation: 25), Processes, IPC & RPC (ipc_rpc_bridges: 21), Variable Declarations (core_var_decl: 21)
- `source/winBindings/hid.py` (PYTHON) | Magnitude: 64.16 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), State Mutation (state_mutation: 57), Variable Declarations (core_var_decl: 23), Documentation Blocks (doc: 19)
- `source/UIAHandler/_remoteOps/instructions/__init__.py` (PYTHON) | Magnitude: 16.88 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 15), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `source/diffHandler.py` (PYTHON) | Magnitude: 141.44 | Delta: **0.202** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 22), Branches & Conditionals (branch: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `source/gui/blockAction.py` (PYTHON) | Magnitude: 36.96 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Imports & Includes (import: 13), Calls & Signatures With Arguments (args: 11)
- `nvdaHelper/common/COMUtils.h` (CPP) | Magnitude: 21.32 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 6)
- `source/NVDAObjects/__init__.py` (PYTHON) | Magnitude: 1107.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 864), Structural Keywords (return/def/void/export) (structural_boundaries: 329), Variable Declarations (core_var_decl: 175), State Mutation (state_mutation: 174)
- `source/brailleDisplayDrivers/lilli.py` (PYTHON) | Magnitude: 95.68 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 146), Bitwise Operations (bitwise_ops: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 18)
- `source/appModules/lockapp.py` (PYTHON) | Magnitude: 63.24 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Imports & Includes (import: 14), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `source/appModules/windowsinternal_composableshell_experiences_textinput_inputapp.py` (PYTHON) | Magnitude: 327.9 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 268), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Branches & Conditionals (branch: 48), State Mutation (state_mutation: 46)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/system/libraries/SystemTestSpy/getLib.py` (PYTHON) | Magnitude: 18.46 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 4), Branches & Conditionals (branch: 3)
- `source/NVDAObjects/IAccessible/sysListView32.py` (PYTHON) | Magnitude: 518.68 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 564), Variable Declarations (core_var_decl: 151), State Mutation (state_mutation: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 143)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `source/_remoteClient/secureDesktop.py` (PYTHON) | Magnitude: 188.82 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 245), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Branches & Conditionals (branch: 43), Variable Declarations (core_var_decl: 35)
- `source/appModules/loudtalks.py` (PYTHON) | Magnitude: 32.26 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 6), Imports & Includes (import: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `source/gui/settingsDialogs.py` -> Churn: **100.0%** | Cog Load: 73.5372% | Debt: 11.0368%
- `source/mathPres/MathCAT/preferences.py` -> Churn: **68.68%** | Cog Load: 54.3412% | Debt: 0.0%
- `source/globalCommands.py` -> Churn: **68.68%** | Cog Load: 61.535% | Debt: 7.67%
- `source/gui/installerGui.py` -> Churn: **63.24%** | Cog Load: 58.6083% | Debt: 17.3372%
- `source/_bridge/components/proxies/synthDriver.py` -> Churn: **56.81%** | Cog Load: 84.0899% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `nvdaHelper/vbufBackends/gecko_ia2/gecko_ia2.cpp` -> **Bram Duvigneau** (100.0% isolated ownership) | Magnitude: 1630.34
- `source/NVDAObjects/window/edit.py` -> **Sean Budd** (100.0% isolated ownership) | Magnitude: 1191.04
- `source/_synthDrivers32/sapi4.py` -> **Michael Curran** (100.0% isolated ownership) | Magnitude: 1169.38
- `source/NVDAObjects/__init__.py` -> **Leonard de Ruijter** (100.0% isolated ownership) | Magnitude: 1107.64
- `source/virtualBuffers/__init__.py` -> **Sascha Cowley** (100.0% isolated ownership) | Magnitude: 884.76

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `source/braille.py` -> **Severity: 3.939** (Bridge: 0.0394 * Flux: 100.0%)
- `source/UIAHandler/__init__.py` -> **Severity: 3.544** (Bridge: 0.0354 * Flux: 99.9964%)
- `source/gui/__init__.py` -> **Severity: 2.909** (Bridge: 0.0291 * Flux: 99.9479%)
- `source/appModuleHandler.py` -> **Severity: 2.478** (Bridge: 0.0248 * Flux: 100.0%)
- `source/globalCommands.py` -> **Severity: 2.473** (Bridge: 0.0247 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `source/extensionPoints/__init__.py` -> **Severity: 17.422** (Embedded: 0.2178 * Error Risk: 80.0%)
- `source/languageHandler.py` -> **Severity: 15.942** (Embedded: 0.1989 * Error Risk: 80.1386%)
- `source/winKernel.py` -> **Severity: 15.458** (Embedded: 0.2129 * Error Risk: 72.6232%)
- `source/baseObject.py` -> **Severity: 15.345** (Embedded: 0.2091 * Error Risk: 73.3819%)
- `source/winBindings/kernel32.py` -> **Severity: 15.094** (Embedded: 0.2283 * Error Risk: 66.1141%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `source/NVDAState.py` -> **Severity: 2867.006** (Blast Radius: 33.557 * Doc Risk: 85.4369%)
- `source/winBindings/advapi32.py` -> **Severity: 2073.6** (Blast Radius: 20.736 * Doc Risk: 100.0%)
- `source/winUser.py` -> **Severity: 964.311** (Blast Radius: 10.646 * Doc Risk: 90.5797%)
- `source/objidl.py` -> **Severity: 869.7** (Blast Radius: 8.697 * Doc Risk: 100.0%)
- `source/baseObject.py` -> **Severity: 740.0** (Blast Radius: 11.248 * Doc Risk: 65.7895%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 50 literal sites + 44 sites through wrappers = 94
- **`panics_and_aborts`:** 1264 literal sites + 2 sites through wrappers = 1266

- `macro_addHTMLAttributeToMap` (macro, memory_alloc, primitive): 41 call sites in 1 files -- `nvdaHelper/vbufBackends/mshtml/mshtml.cpp`
- `getCompositionString` (function, memory_alloc, primitive): 3 call sites in 1 files -- `nvdaHelper/remote/ime.cpp`
- `IAccessibleFromHTMLNode` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `source/NVDAObjects/IAccessible/MSHTML.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 35996 call pairs -- scoped 38.0%, unique 0.1%, ambiguous 12.1%, external 49.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 32864 | 39.3% | 0.0% | 13.0% | 47.8% |
| cpp | 3098 | 25.0% | 1.5% | 3.5% | 70.0% |
| powershell | 19 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 15 | 13.3% | 0.0% | 0.0% | 86.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 641 source files by call graph, 50 headers by include count, 223 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `source/logHandler.py` | 206 (+2 possible) | 730 | 1183 |
| `source/UIAHandler/_remoteOps/remoteTypes/__init__.py` | 179 (+4 possible) | 434 | 510 |
| `source/argsParsing.py` | 106 | 218 | 246 |
| `source/api.py` | 89 (+4 possible) | 288 | 137 |
| `source/config/__init__.py` | 80 (+50 possible) | 127 | 161 |

| Header | Files that include it |
|---|---|
| `nvdaHelper/common/log.h` | 40 |
| `nvdaHelper/remote/nvdaHelperRemote.h` | 17 |
| `nvdaHelper/vbufBase/backend.h` | 13 |
| `nvdaHelper/common/ia2utils.h` | 7 |
| `nvdaHelper/common/lock.h` | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| comtypes | 80 | 125 | 0 |
| serial | 26 | 31 | 0 |
| configobj | 11 | 16 | 0 |
| requests | 10 | 12 | 0 |
| rpyc | 5 | 9 | 0 |
| libmathcat_py | 4 | 4 | 0 |
| louis | 4 | 4 | 0 |
| markdown | 4 | 5 | 0 |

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
