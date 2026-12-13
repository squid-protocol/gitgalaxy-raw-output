# ARCHITECTURAL_BRIEF: core
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/home-assistant/core.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 22697 analyzed artifact(s), 2859769 LOC.
- **Load-bearing artifact:** `homeassistant/core.py` -- 12302 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/conftest.py` -- pulls in 75 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/test_config_entries.py` at magnitude 6212.74 (structural weight, not risk).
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
| Total Artifacts | 24818 |
| Analyzed Artifacts (Scanned) | 22697 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2121 |
| Total LOC | 2859769 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3776 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1575 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 191 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 16679 | 2397211 | 73.5% |
| JSON | 5373 | 444655 | 23.7% |
| YAML | 539 | 17650 | 2.4% |
| XML | 63 | 0 | 0.3% |
| PLAINTEXT | 15 | 1 | 0.1% |
| MARKDOWN | 12 | 0 | 0.1% |
| SHELL | 12 | 180 | 0.1% |
| JAVASCRIPT | 2 | 24 | 0.0% |
| DOCKERFILE | 1 | 43 | 0.0% |
| CSV | 1 | 5 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 22697 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (2) 22%, Parameter Forwarders Files 9%, Encapsulated Accessors Files 8%, Large Core Modules (3) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 22670 | 99.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 26 | 0.1% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2121*

**Composition by Extension & Reason:**
- `.ambr`: 1490x Excluded (Unsupported Extension: '.ambr')
- `.yaml`: 11x Zero-Density Threshold (LOC: 61, Signals: 0), 11x Zero-Density Threshold (LOC: 65, Signals: 0), 11x Zero-Density Threshold (LOC: 69, Signals: 0)
- `.json`: 3x Excluded (ignored directory: .vscode), 2x Excluded (Static Asset Blob without Intent: 1366 LOC), 2x Excluded (Static Asset Blob without Intent: 1431 LOC)
- `no_extension`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Unsupported Format (.undeterminable), 8x Excluded (Machine-Generated Source Code Signature: 8 LOC)
- `.xml`: 17x Excluded (Saturation: Line 1 exceeds 500 chars), 7x Excluded (Saturation: Line 2 exceeds 500 chars), 3x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.py`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 11 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 349 LOC)
- `.tar`: 17x Excluded (Explicitly Denied Extension: '.tar')
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.pls`: 9x Excluded (Unsupported Extension: '.pls')
- `.toml`: 8x Excluded (Unsupported Extension: '.toml')
- `.jpg`: 8x Excluded (Explicitly Denied Extension: '.jpg')
- `.md`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 39 LOC)
- `.mp3`: 7x Excluded (Explicitly Denied Extension: '.mp3')
- `.pcm`: 5x Excluded (Unsupported Extension: '.pcm')
- `.m3u`: 5x Excluded (Unsupported Extension: '.m3u')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 81.6 | 12.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.0 | 34.8 | 44.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.3 | 7.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 49.0 | 32.5 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 51.5 | 55.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.2 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.9 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 31.8 | 11.1 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 14503 | 3950 | 2 | `tests/components/statistics/test_sensor.py` |
| cleanup | 17772 | 4680 | 2 | `tests/test_config_entries.py` |
| guards | 217421 | 11906 | 23 | `tests/components/zwave_js/test_config_flow.py` |
| danger | 51013 | 8329 | 6 | `homeassistant/core.py` |
| concurrency | 207000 | 12845 | 22 | `tests/test_config_entries.py` |
| connectivity | 106784 | 14402 | 11 | `tests/test_config_entries.py` |
| io | 1904 | 617 | 0 | `tests/components/brands/test_init.py` |
| crypto | 81 | 70 | 0 | `homeassistant/components/http/__init__.py` |
| ipc | 274 | 168 | 0 | `homeassistant/util/package.py` |
| time | 11501 | 2516 | 1 | `tests/components/sensor/test_recorder.py` |
| serialization | 1084 | 356 | 0 | `tests/components/mqtt/test_tag.py` |
| regex | 363 | 149 | 0 | `pylint/plugins/hass_imports.py` |
| events | 3008 | 808 | 0 | `homeassistant/components/zwave_js/api.py` |
| tests | 106091 | 6114 | 14 | `tests/test_config_entries.py` |
| docs | 131837 | 16732 | 13 | `tests/test_config_entries.py` |
| debt | 3904 | 740 | 0 | `tests/test_config_entries.py` |
| mutation | 752479 | 14888 | 81 | `tests/test_config_entries.py` |
| dead_code | 20419 | 3713 | 2 | `tests/test_core.py` |
| credential | 1261 | 408 | 0 | `tests/components/freedompro/const.py` |
| threat | 755 | 115 | 0 | `tests/components/switchbot/__init__.py` |
| ml_ai | 88 | 42 | 0 | `homeassistant/components/openai_conversation/entity.py` |
| ui | 649 | 30 | 0 | `tests/helpers/template/test_init.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/components/brands/test_init.py` (Hits: 36)
- `tests/components/http/test_forwarded.py` (Hits: 31)
- `tests/components/mcp/test_config_flow.py` (Hits: 31)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **core.py** (`homeassistant/core.py`) — 12302 inbound connections
2. **const.py** (`homeassistant/const.py`) — 8760 inbound connections
3. **config_entries.py** (`homeassistant/config_entries.py`) — 5639 inbound connections
4. **common.py** (`tests/common.py`) — 4706 inbound connections
5. **entity_platform.py** (`homeassistant/helpers/entity_platform.py`) — 2964 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **conftest.py** (`tests/conftest.py`) — 75 outbound dependencies
2. **__init__.py** (`homeassistant/components/homekit/__init__.py`) — 62 outbound dependencies
3. **__init__.py** (`homeassistant/components/http/__init__.py`) — 54 outbound dependencies
4. **config.py** (`homeassistant/components/template/config.py`) — 52 outbound dependencies
5. **helpers.py** (`homeassistant/components/zha/helpers.py`) — 50 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_async_update_device` **(Many-Argument Workhorses)** (@ `homeassistant/helpers/device_registry.py`) -> Impact: **332.9** | LOC: 303
- `async_match_targets` **(Many-Argument Workhorses)** (@ `homeassistant/helpers/intent.py`) -> Impact: **248.5** | LOC: 267
- `async_get_or_create` **(Many-Argument Workhorses)** (@ `homeassistant/helpers/device_registry.py`) -> Impact: **183.8** | LOC: 177
- `_async_update_entity` **(Many-Argument Workhorses)** (@ `homeassistant/helpers/entity_registry.py`) -> Impact: **175.7** | LOC: 173
- `async_get_broker_settings` **(Many-Argument Workhorses)** (@ `homeassistant/components/mqtt/config_flow.py`) -> Impact: **172.2** | LOC: 322
- `get_accessory` **(Many-Argument Workhorses)** (@ `homeassistant/components/homekit/accessories.py`) -> Impact: **155.8** | LOC: 177
- `put` **(Many-Argument Workhorses)** (@ `homeassistant/components/emulated_hue/hue_api.py`) -> Impact: **152.9** | LOC: 286
- `compile_statistics` **(Many-Argument Workhorses)** (@ `homeassistant/components/sensor/recorder.py`) -> Impact: **147.0** | LOC: 294
- `make_device_data` **(Many-Argument Workhorses)** (@ `homeassistant/components/switchbot_cloud/__init__.py`) -> Impact: **143.0** | LOC: 215
- `async_get_or_create` **(Many-Argument Workhorses)** (@ `homeassistant/helpers/entity_registry.py`) -> Impact: **141.3** | LOC: 200

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/helpers` | 69 | 36151.52 | 28.96% | 0.0% |
| `tests/components/mqtt` | 43 | 30708.38 | 18.29% | 0.0% |
| `homeassistant/helpers` | 74 | 28059.32 | 39.93% | 3.14% |
| `tests/components/recorder` | 39 | 20606.72 | 19.38% | 0.0% |
| `tests` | 25 | 19623.4 | 17.14% | 0.0% |
| `tests/components/zwave_js` | 34 | 18971.8 | 15.82% | 0.0% |
| `tests/components/shelly` | 25 | 12268.54 | 16.22% | 0.0% |
| `tests/components/esphome` | 41 | 12027.78 | 9.36% | 0.0% |
| `homeassistant/components/mqtt` | 52 | 12021.54 | 28.33% | 3.25% |
| `homeassistant/components/zwave_js` | 40 | 11217.06 | 30.83% | 10.52% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `homeassistant/components/nest/quality_scale.yaml` -> **100.0%** Exposure
- `homeassistant/components/rainbird/quality_scale.yaml` -> **100.0%** Exposure
- `homeassistant/components/russound_rnet/quality_scale.yaml` -> **100.0%** Exposure
- `homeassistant/components/local_todo/todo.py` -> **100.0%** Exposure
- `homeassistant/components/risco/switch.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `homeassistant/auth/auth_store.py` -> **100.0%** Exposure
- `homeassistant/components/abode/__init__.py` -> **100.0%** Exposure
- `homeassistant/components/abode/camera.py` -> **100.0%** Exposure
- `homeassistant/components/abode/config_flow.py` -> **100.0%** Exposure
- `homeassistant/components/abode/const.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_core.py` -> **147** Orphaned Functions | **54** Duplicates
- `tests/helpers/test_event.py` -> **87** Orphaned Functions | **67** Duplicates
- `tests/helpers/test_script.py` -> **127** Orphaned Functions | **5** Duplicates
- `tests/helpers/test_entity.py` -> **80** Orphaned Functions | **39** Duplicates
- `tests/components/config/test_config_entries.py` -> **56** Orphaned Functions | **54** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/components/ecobee/fixtures/ecobee-token.json` -> **100.0%** Exposure
- `tests/components/github/fixtures/device_activate.json` -> **100.0%** Exposure
- `tests/components/homewizard/fixtures/v2/generic/token.json` -> **100.0%** Exposure
- `tests/components/intellifire/fixtures/user_data_3.json` -> **100.0%** Exposure
- `tests/components/lametric/fixtures/cloud_devices.json` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `42` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `127672` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/test_config_entries.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.66)
- **Top Global Matches:** file_cluster_12: 7.66, file_cluster_15: 9.377, file_cluster_16: 9.787
- **Magnitude:** 6212.74 | **LOC:** 10053 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (72.3%), Guard Balance (formerly Safety Score) (43.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.2%)
- **Documentation Coverage:** 60.9929% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_update_entry_and_reload` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `test_unique_id_collision_issues` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `test_saving_and_loading` **(Many-Argument Workhorses)** (Impact: 14.2)
  * `test_as_dict` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* """Test ConfigEntry.as_dict."""
  * `test_create_entry_next_flow` **(Defensive Guards)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 428 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 3129
* *State Mutation (weighted view):* 960
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 2414`, Calls & Signatures With Arguments `args: 434`, Function Declarations `func_start: 434`, Class / Struct Declarations `class_start: 104`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 114`, State Mutation `state_mutation: 838`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 97`
* *Architecture:* Public / Exported Surface `api: 505`, Async & Concurrency `concurrency: 989`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 895`, Documentation Blocks `doc: 453`, Test Assertions `test: 402`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 132`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 22):` .common, __future__, asyncio, collections.abc, contextlib, datetime, freezegun.api, homeassistant...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/components/zwave_js/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.304)
- **Top Global Matches:** file_cluster_15: 8.304, file_cluster_12: 8.828, file_cluster_11: 9.055
- **Magnitude:** 4567.9 | **LOC:** 6045 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (43.1%), Guard Balance (formerly Safety Score) (40.8%)
- **Documentation Coverage:** 97.2028% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add_node` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `test_replace_failed_node` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `test_update_log_config` **(Many-Argument Workhorses)** (Impact: 16.7)
  * `test_restore_nvm` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `test_set_config_parameter` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 511 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 3295
* *State Mutation (weighted view):* 639
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1610`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 637`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* Public / Exported Surface `api: 71`, Async & Concurrency `concurrency: 740`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 736`, Documentation Blocks `doc: 68`, Test Assertions `test: 122`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 8):` aiohttp, asyncio, copy, homeassistant.components.websocket_api, homeassistant.components.zwave_js.api, homeassistant.components.zwave_js.const, homeassistant.components.zwave_js.helpers, homeassistant.core...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/sensor/test_recorder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.435)
- **Top Global Matches:** file_cluster_15: 8.435, file_cluster_16: 8.543, file_cluster_12: 9.24
- **Magnitude:** 4396.54 | **LOC:** 6922 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (51.7%), Complexity Load (formerly Cognitive Load) (43.7%)
- **Documentation Coverage:** 85.9756% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compile_statistics_hourly_daily_monthly_summary` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `test_compile_hourly_statistics_changing_device_class_1` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `test_list_statistic_ids` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `verify_stats` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `test_compile_hourly_sum_statistics_negative_state` **(Many-Argument Workhorses)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 412 instances
* *Amplified Cascading Flux:* 108 instances
* *Async & Concurrency (weighted view):* 2668
* *State Mutation (weighted view):* 901
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 982`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 685`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Public / Exported Surface `api: 77`, Async & Concurrency `concurrency: 608`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 188`, Documentation Blocks `doc: 77`, Test Assertions `test: 339`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 23):` .common, collections.abc, datetime, freezegun, freezegun.api, homeassistant, homeassistant.components.recorder, homeassistant.components.recorder.db_schema...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/helpers/test_script.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.334)
- **Top Global Matches:** file_cluster_15: 7.334, file_cluster_16: 8.457, file_cluster_13: 8.65
- **Magnitude:** 4071.38 | **LOC:** 6901 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.0%), Guard Balance (formerly Safety Score) (48.2%)
- **Documentation Coverage:** 55.9871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_max_exceeded` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `test_wait_variables_out` **(Defensive Guards)** (Impact: 29.3)
    * *Intent:* """Test the wait output variable."""
  * `test_script_mode_2` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `test_choose` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `test_repeat_conditional` **(Many-Argument Workhorses)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 303 instances
* *Amplified Cascading Flux:* 129 instances
* *Async & Concurrency (weighted view):* 2016
* *State Mutation (weighted view):* 971
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 938`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 713`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 127`
* *Architecture:* Public / Exported Surface `api: 154`, Async & Concurrency `concurrency: 501`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 464`, Documentation Blocks `doc: 142`, Test Assertions `test: 252`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 16):` asyncio, contextlib, datetime, freezegun, functools, homeassistant, homeassistant.components, homeassistant.const...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/logbook/test_websocket_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.614)
- **Top Global Matches:** file_cluster_12: 7.614, file_cluster_16: 8.691, file_cluster_15: 9.193
- **Magnitude:** 3933.54 | **LOC:** 3205 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (42.2%), Guard Balance (formerly Safety Score) (39.4%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_subscribe_unsubscribe_logbook_stream_included_entities` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `test_subscribe_unsubscribe_logbook_stream` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `test_subscribe_entities_some_have_uom_multiple` **(Defensive Guards)** (Impact: 17.2)
  * `test_subscribe_all_entities_are_continuous_with_device` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `test_logbook_stream_excluded_entities_inherits_filters_from_recorder` **(Many-Argument Workhorses)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 507 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 3140
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 1000`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 258`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 605`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 479`, Documentation Blocks `doc: 42`, Test Assertions `test: 59`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` asyncio, collections.abc, datetime, freezegun, homeassistant, homeassistant.components, homeassistant.components.automation, homeassistant.components.logbook...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/alexa/test_smart_home.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.241)
- **Top Global Matches:** file_cluster_15: 7.241, file_cluster_12: 8.259, file_cluster_2: 8.757
- **Magnitude:** 3564.48 | **LOC:** 5871 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (40.4%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 17.5439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thermostat` **(Defensive Guards)** (Impact: 16.3)
    * *Intent:* """Test thermostat discovery."""
  * `test_water_heater` **(Defensive Guards)** (Impact: 12.9)
    * *Intent:* """Test water_heater discovery."""
  * `get_capability` **(Compute Cores)** (Impact: 12.4)
    * *Intent:* """Search a set of capabilities for a specific one."""
  * `test_media_player` **(I/O & Config Routines)** (Impact: 10.8)
    * *Intent:* """Test media player discovery."""
  * `test_valve_position` **(Many-Argument Workhorses)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 352 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 2180
* *State Mutation (weighted view):* 689
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 1244`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 114`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 651`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* Public / Exported Surface `api: 114`, Async & Concurrency `concurrency: 420`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 762`, Documentation Blocks `doc: 115`, Test Assertions `test: 150`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 19):` .test_common, homeassistant.components, homeassistant.components.alexa, homeassistant.components.climate, homeassistant.components.cover, homeassistant.components.media_player, homeassistant.components.vacuum, homeassistant.components.valve...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/components/zwave_js/test_config_flow.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.312)
- **Top Global Matches:** file_cluster_12: 8.312, file_cluster_15: 9.645, file_cluster_11: 10.051
- **Magnitude:** 3546.68 | **LOC:** 5566 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (79.3%), Complexity Load (formerly Cognitive Load) (39.9%)
- **Documentation Coverage:** 66.3551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_reconfigure_migrate_with_addon` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `test_addon_rf_region_migrate_network` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `test_usb_discovery_migration` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `test_usb_discovery_migration_restore_driver_ready_timeout` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `test_reconfigure_migrate_restore_driver_ready_timeout` **(Defensive Guards)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 379 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 2378
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 1626`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 107`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 525`, Duplicated Logic `duplicate_logic: 17`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 483`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 984`, Documentation Blocks `doc: 91`, Test Assertions `test: 227`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` aiohasupervisor, aiohasupervisor.models, aiohttp, asyncio, collections.abc, copy, homeassistant, homeassistant.components.zwave_js.config_flow...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/shelly/test_config_flow.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.023)
- **Top Global Matches:** file_cluster_12: 7.023, file_cluster_15: 8.88, file_cluster_13: 9.438
- **Magnitude:** 3400.96 | **LOC:** 5273 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.6%), Guard Balance (formerly Safety Score) (42.0%)
- **Documentation Coverage:** 87.9518% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_user_flow_with_ble_devices` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `test_bluetooth_provisioning_clears_match_history` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `test_zeroconf` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `test_zeroconf_sleeping_device` **(Many-Argument Workhorses)** (Impact: 9.9)
  * `test_bluetooth_provision_timeout_ble_fallback_succeeds` **(Many-Argument Workhorses)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 340 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 2148
* *State Mutation (weighted view):* 556
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 1127`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 480`
* *Architecture:* Public / Exported Surface `api: 112`, Async & Concurrency `concurrency: 448`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 501`, Documentation Blocks `doc: 109`, Test Assertions `test: 373`, Resource Cleanup (close/free/dispose) `cleanup: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 16):` .init_integration, aioshelly.const, aioshelly.exceptions, collections.abc, dataclasses, datetime, homeassistant, homeassistant.components.bluetooth...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/recorder/test_websocket_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.825)
- **Top Global Matches:** file_cluster_4: 8.825, file_cluster_12: 9.469, file_cluster_16: 9.661
- **Magnitude:** 3400.46 | **LOC:** 4757 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (44.9%)
- **Documentation Coverage:** 91.4894% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_statistic_during_period` **(Many-Argument Workhorses)** (Impact: 113.1)
  * `test_statistic_during_period_hole` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `test_statistic_during_period_partial_overlap` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `test_statistic_during_period_circular_mean` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `test_list_statistic_ids` **(Many-Argument Workhorses)** (Impact: 22.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 350 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 2209
* *State Mutation (weighted view):* 589
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 856`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 453`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 459`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 324`, Documentation Blocks `doc: 43`, Test Assertions `test: 206`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` .common, .conftest, _pytest.python_api, collections.abc, datetime, freezegun, freezegun.api, homeassistant.components...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/helpers/test_event.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.073)
- **Top Global Matches:** file_cluster_5: 8.073, file_cluster_12: 8.088, file_cluster_7: 9.253
- **Magnitude:** 3145.86 | **LOC:** 5000 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.4%), Guard Balance (formerly Safety Score) (46.6%)
- **Documentation Coverage:** 73.2804% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_track_template_result_super_template_2` **(Defensive Guards)** (Impact: 29.4)
  * `test_track_template_result_super_template_2_initially_false` **(Defensive Guards)** (Impact: 29.4)
  * `test_track_template_result_super_template_initially_false` **(Defensive Guards)** (Impact: 24.7)
  * `test_track_template_result_super_template` **(Defensive Guards)** (Impact: 24.5)
    * *Intent:* """Test tracking template with super template listening to same entity."""
  * `test_track_template_result_none` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* """Test tracking template."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 162 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 1295
* *State Mutation (weighted view):* 795
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 1383`, Calls & Signatures With Arguments `args: 230`, Function Declarations `func_start: 191`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 177`, State Mutation `state_mutation: 641`, Duplicated Logic `duplicate_logic: 67`, Unreferenced Definitions `unreferenced_by_name: 87`
* *Architecture:* Public / Exported Surface `api: 187`, Async & Concurrency `concurrency: 485`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 728`, Documentation Blocks `doc: 89`, Test Assertions `test: 120`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` astral, astral.sun, asyncio, collections.abc, contextlib, datetime, freezegun, freezegun.api...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/websocket_api/test_commands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.209)
- **Top Global Matches:** file_cluster_12: 7.209, file_cluster_15: 7.771, file_cluster_16: 8.635
- **Magnitude:** 3055.08 | **LOC:** 4349 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (40.9%), Complexity Load (formerly Cognitive Load) (38.0%)
- **Documentation Coverage:** 94.7644% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_extract_from_target_command_result` **(Type Conversions)** (Impact: 25.1)
  * `test_get_triggers_conditions_for_target` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `test_get_services_for_target` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `_apply_entities_changes` **(Stateful Encapsulated Methods)** (Impact: 16.6)
    * *Intent:* """Apply a diff set to a dict. Port of the client side merging """
  * `test_render_template_error_in_template_code` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 290 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 1885
* *State Mutation (weighted view):* 487
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 1071`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 403`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 435`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 521`, Documentation Blocks `doc: 83`, Test Assertions `test: 145`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 25):` asyncio, copy, homeassistant, homeassistant.components.device_automation, homeassistant.components.group, homeassistant.components.light, homeassistant.components.logger, homeassistant.components.websocket_api...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/backup/test_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.138)
- **Top Global Matches:** file_cluster_12: 7.138, file_cluster_15: 8.545, file_cluster_16: 8.957
- **Magnitude:** 3000.62 | **LOC:** 3996 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.4%), Guard Balance (formerly Safety Score) (46.2%)
- **Documentation Coverage:** 84.7826% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_upload_progress_debounced` **(Defensive Guards)** (Impact: 24.4)
  * `test_initiate_backup` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `test_initiate_backup_per_agent_encryption` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `test_initiate_backup_with_agent_error` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `test_upload_progress_event` **(Defensive Guards)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 350 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 2166
* *State Mutation (weighted view):* 405
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 836`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 349`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 416`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 305`, Documentation Blocks `doc: 44`, Test Assertions `test: 164`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 15):` .common, __future__, aiohttp, asyncio, collections.abc, dataclasses, datetime, freezegun.api...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/assist_pipeline/test_websocket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.283)
- **Top Global Matches:** file_cluster_12: 7.283, file_cluster_15: 7.842, file_cluster_11: 8.913
- **Magnitude:** 2967.92 | **LOC:** 2731 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (38.8%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_device_capture_override` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `test_device_capture` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `test_wake_word_cooldown_different_entities` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `test_intent_progress_event` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `test_wake_word_cooldown_same_id` **(Many-Argument Workhorses)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 338 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 2102
* *State Mutation (weighted view):* 488
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 822`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 424`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 412`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 357`, Documentation Blocks `doc: 48`, Test Assertions `test: 72`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 11):` .conftest, asyncio, base64, collections.abc, homeassistant.components, homeassistant.components.assist_pipeline.const, homeassistant.components.assist_pipeline.pipeline, homeassistant.core...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `homeassistant/config_entries.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_5: 7.352, file_cluster_12: 8.117, file_cluster_7: 10.398
- **Magnitude:** 2909.86 | **LOC:** 4084 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5639** in-repo importer(s); it depends on **43**; blast radius 22.527; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (74.9%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 46.7532% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__async_setup_with_context` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `_async_update_entry` **(Many-Argument Workhorses)** (Impact: 62.2)
  * `async_finish_flow` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `async_init` **(Many-Argument Workhorses)** (Impact: 46.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 80 instances
* *Amplified Cascading Flux:* 205 instances
* *Async & Concurrency (weighted view):* 573
* *State Mutation (weighted view):* 771
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 108`, State Mutation `state_mutation: 361`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 146`, Async & Concurrency `concurrency: 173`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 212`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.527
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 29):` .components.bluetooth, .const, .core, .data_entry_flow, .exceptions, .helpers, .helpers.debounce, .helpers.discovery_flow...
  * `Imported By (In-Degree: 5639):` (Excluded from Brief to save tokens)

### `tests/test_core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.087)
- **Top Global Matches:** file_cluster_12: 8.087, file_cluster_5: 10.7, file_cluster_7: 10.897
- **Magnitude:** 2731.18 | **LOC:** 3325 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (38.4%), Complexity Load (formerly Cognitive Load) (25.0%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 38.9222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_get_hass_can_be_called` **(Stateful Encapsulated Methods)** (Impact: 11.6)
    * *Intent:* """Test calling async_get_hass via different paths. The test asserts async_get_hass can be called fr...
  * `test_stage_shutdown_with_exit_code` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """Simulate a shutdown, test calling stuff with exit code checks."""
  * `test_async_all` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* """Test async_all."""
  * `test_chained_logging_hits_log_timeout` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `test_chained_logging_misses_log_timeout` **(Stateful Encapsulated Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 219 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 1509
* *State Mutation (weighted view):* 391
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 983`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 268`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 307`, Duplicated Logic `duplicate_logic: 54`, Unreferenced Definitions `unreferenced_by_name: 147`
* *Architecture:* Public / Exported Surface `api: 233`, Async & Concurrency `concurrency: 414`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 425`, Documentation Blocks `doc: 183`, Test Assertions `test: 227`, Resource Cleanup (close/free/dispose) `cleanup: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 8):` .common, __future__, array, asyncio, datetime, freezegun, functools, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/logbook/test_init.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.375)
- **Top Global Matches:** file_cluster_15: 8.375, file_cluster_16: 8.685, file_cluster_13: 8.706
- **Magnitude:** 2716.98 | **LOC:** 3005 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (73.5%), Guard Balance (formerly Safety Score) (39.4%)
- **Documentation Coverage:** 83.6066% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_entry` **(Stateful Encapsulated Methods)** (Impact: 20.8)
  * `test_logbook_entity_context_parent_id` **(Defensive Guards)** (Impact: 12.5)
  * `test_logbook_entity_context_id` **(Defensive Guards)** (Impact: 11.0)
  * `test_get_events_with_device_ids` **(Defensive Guards)** (Impact: 10.9)
  * `test_logbook_select_entities_context_id` **(Defensive Guards)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 291 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 1918
* *State Mutation (weighted view):* 390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 896`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 346`
* *Architecture:* Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 463`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 404`, Documentation Blocks `doc: 64`, Test Assertions `test: 103`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` .common, asyncio, collections.abc, datetime, freezegun, homeassistant, homeassistant.components, homeassistant.components.alexa.smart_home...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/config/test_config_entries.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.492)
- **Top Global Matches:** file_cluster_12: 7.492, file_cluster_15: 8.765, file_cluster_5: 9.713
- **Magnitude:** 2671.54 | **LOC:** 3666 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.1%), Complexity Load (formerly Cognitive Load) (50.9%), Guard Balance (formerly Safety Score) (47.1%)
- **Documentation Coverage:** 75.3731% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_matching_entries_ws` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `test_get_progress_subscribe_in_progress` **(Defensive Guards)** (Impact: 16.3)
  * `test_get_progress_subscribe` **(Defensive Guards)** (Impact: 16.0)
  * `test_get_progress_subscribe_in_progress_bad_flow` **(Defensive Guards)** (Impact: 14.3)
  * `test_subscribe_entries_ws_filtered` **(Many-Argument Workhorses)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 248 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 1620
* *State Mutation (weighted view):* 351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 894`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 317`, Duplicated Logic `duplicate_logic: 54`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 176`, Async & Concurrency `concurrency: 380`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 279`, Documentation Blocks `doc: 85`, Test Assertions `test: 81`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 14):` aiohttp.test_utils, collections.abc, freezegun.api, homeassistant, homeassistant.components.config, homeassistant.config_entries, homeassistant.const, homeassistant.core...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `homeassistant/components/google_assistant/trait.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.777)
- **Top Global Matches:** file_cluster_5: 6.777, file_cluster_12: 7.631, file_cluster_7: 9.396
- **Magnitude:** 2521.48 | **LOC:** 2895 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **28**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.0%), Connectivity (formerly Api Exposure) (61.8%)
- **Documentation Coverage:** 4.1152% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute` **(Many-Argument Workhorses)** (Impact: 50.4)
    * *Intent:* """Execute a temperature point or mode command."""
  * `execute` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* """Execute an Open, close, Set position command."""
  * `execute` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* """Execute a media command."""
  * `execute` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* """Execute an ArmDisarm command."""
  * `supported` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* """Test if state is supported."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Amplified Cascading Flux:* 284 instances
* *Async & Concurrency (weighted view):* 297
* *State Mutation (weighted view):* 1024
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 424`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 98`, State Mutation `state_mutation: 456`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 137`, Async & Concurrency `concurrency: 82`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 149`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 34):` .const, .error, __future__, abc, datetime, homeassistant.components, homeassistant.components.alarm_control_panel, homeassistant.components.camera...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/components/zha/test_config_flow.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.095)
- **Top Global Matches:** file_cluster_12: 8.095, file_cluster_15: 10.1, file_cluster_13: 10.412
- **Magnitude:** 2514.8 | **LOC:** 3630 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.9%), Connectivity (formerly Api Exposure) (80.9%), Guard Balance (formerly Safety Score) (42.2%)
- **Documentation Coverage:** 48.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consume_progress_flow` **(Defensive Guards)** (Impact: 10.2)
  * `test_options_flow_defaults` **(Many-Argument Workhorses)** (Impact: 9.5)
  * `test_plug_in_new_radio_retry` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `test_plug_in_old_radio_retry` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* """Test plug_in_old_radio step when reset fails due to unplugged adapter."""
  * `test_options_flow_migration_reset_old_adapter` **(Many-Argument Workhorses)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 275 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 1716
* *State Mutation (weighted view):* 329
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 837`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 323`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 341`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 328`, Documentation Blocks `doc: 88`, Test Assertions `test: 257`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 15):` asyncio, collections.abc, datetime, homeassistant, homeassistant.components.hassio, homeassistant.components.usb, homeassistant.components.zha, homeassistant.components.zha.const...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/conversation/test_default_agent.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.141)
- **Top Global Matches:** file_cluster_15: 8.141, file_cluster_12: 8.738, file_cluster_13: 8.831
- **Magnitude:** 2482.96 | **LOC:** 3668 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (41.8%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 59.375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_satellite_area_context` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `test_fuzzy_matching` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `test_intent_tool_call_in_chat_log` **(Defensive Guards)** (Impact: 13.7)
    * *Intent:* """Test that intent tool calls are stored in the chat log."""
  * `test_handle_failed_intents` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `test_handle_intents_with_response_errors` **(Many-Argument Workhorses)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 206 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 1319
* *State Mutation (weighted view):* 557
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 843`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 461`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 94`, Async & Concurrency `concurrency: 289`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 433`, Documentation Blocks `doc: 87`, Test Assertions `test: 177`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 25):` .expose_entity, .expose_new, collections, hassil.recognize, homeassistant.components, homeassistant.components.conversation, homeassistant.components.conversation.chat_log, homeassistant.components.conversation.default_agent...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/components/hassio/test_backup.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.754)
- **Top Global Matches:** file_cluster_12: 6.754, file_cluster_15: 8.833, file_cluster_5: 8.943
- **Magnitude:** 2455.7 | **LOC:** 2996 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (50.2%), Complexity Load (formerly Cognitive Load) (41.6%)
- **Documentation Coverage:** 88.3721% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_reader_writer_create_per_agent_encryption` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `test_agent_upload` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `test_reader_writer_create_report_progress` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `test_reader_writer_restore_report_progress` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `mock_backup_agent` **(Generic / Templated Code)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 261 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 1621
* *State Mutation (weighted view):* 441
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 335`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 316`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 223`, Documentation Blocks `doc: 44`, Test Assertions `test: 103`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` .test_init, aiohasupervisor.exceptions, aiohasupervisor.models, aiohasupervisor.models.backups, aiohasupervisor.models.mounts, collections.abc, dataclasses, datetime...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `homeassistant/components/recorder/statistics.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.302)
- **Top Global Matches:** file_cluster_4: 8.302, file_cluster_5: 9.654, file_cluster_12: 10.287
- **Magnitude:** 2441.9 | **LOC:** 3203 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **37**; blast radius 0.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (49.1%)
- **Documentation Coverage:** 71.8954% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `statistic_during_period` **(Many-Argument Workhorses)** (Impact: 100.3)
  * `_statistics_during_period_with_session` **(Many-Argument Workhorses)** (Impact: 78.6)
  * `_sorted_statistics_to_dict` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `_reduce_statistics` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `_get_max_mean_min_statistic_in_sub_period` **(Many-Argument Workhorses)** (Impact: 62.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 333 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 1084
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 418`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 109`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` .Recorder, .const, .db_schema, .migration, .models, .util, __future__, collections...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `tests/helpers/test_condition.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.053)
- **Top Global Matches:** file_cluster_12: 8.053, file_cluster_15: 8.52, file_cluster_16: 8.888
- **Magnitude:** 2351.48 | **LOC:** 3942 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 62.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.4%), Complexity Load (formerly Cognitive Load) (71.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.5%)
- **Documentation Coverage:** 48.8584% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_get_all_descriptions` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `assert_element` **(Defensive Guards)** (Impact: 12.9)
    * *Intent:* """Assert a trace element is as expected. Note: Unused variable 'path' is passed to get helpful erro...
  * `test_subscribe_conditions_experimental_conditions` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `test_subscribe_conditions_no_conditions` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `_setup_numerical_condition_with_unit` **(Stateful Encapsulated Methods)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 224 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 1428
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 791`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 299`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 111`, Async & Concurrency `concurrency: 308`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 284`, Documentation Blocks `doc: 101`, Test Assertions `test: 208`, Resource Cleanup (close/free/dispose) `cleanup: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 23):` collections.abc, contextlib, datetime, freezegun, homeassistant.components.device_automation, homeassistant.components.light, homeassistant.components.sensor, homeassistant.components.sun...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/helpers/test_entity.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.372)
- **Top Global Matches:** file_cluster_12: 7.372, file_cluster_15: 9.533, file_cluster_16: 9.589
- **Magnitude:** 2336.6 | **LOC:** 2968 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 0.031; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (52.5%), Guard Balance (formerly Safety Score) (42.9%)
- **Documentation Coverage:** 53.7459% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_parallel_updates_with_one` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* """Test parallel updates with 1 (sequential)."""
  * `test_extending_entity_description` **(Defensive Guards)** (Impact: 14.2)
    * *Intent:* """Test extending entity descriptions."""
  * `test_async_parallel_updates_with_two` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* """Test parallel updates with 2 (parallel)."""
  * `test_cached_entity_property_class_attribute` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """Test entity properties on class level work in derived classes."""
  * `test_entity_name_translation_placeholder_errors` **(Many-Argument Workhorses)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 182 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 1164
* *State Mutation (weighted view):* 510
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 802`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 472`, Duplicated Logic `duplicate_logic: 39`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* Public / Exported Surface `api: 185`, Async & Concurrency `concurrency: 254`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 377`, Documentation Blocks `doc: 139`, Test Assertions `test: 148`, Locks & Synchronization `sync_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.031
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` asyncio, collections.abc, dataclasses, datetime, freezegun.api, homeassistant.config_entries, homeassistant.const, homeassistant.core...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/components/recorder/test_init.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.872)
- **Top Global Matches:** file_cluster_12: 6.872, file_cluster_15: 9.215, file_cluster_16: 9.329
- **Magnitude:** 2288.82 | **LOC:** 2824 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.3%), Guard Balance (formerly Safety Score) (44.9%)
- **Documentation Coverage:** 82.4561% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_database_lock_and_overflow_checks_available_memory` **(Stateful Encapsulated Methods)** (Impact: 14.0)
  * `test_saving_event_exclude_event_type` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `test_commit_before_commits_pending_writes` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `test_service_disable_events_not_recording` **(Defensive Guards)** (Impact: 9.2)
  * `test_deduplication_event_data_inside_commit_interval` **(Defensive Guards)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 195 instances
* *Amplified Cascading Flux:* 43 instances
* *Api Near Db Sink:* 3 instances
* *Async & Concurrency (weighted view):* 1280
* *State Mutation (weighted view):* 404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 833`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 121`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 318`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 305`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 256`, Documentation Blocks `doc: 93`, Test Assertions `test: 206`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 29):` .common, __future__, asyncio, collections.abc, datetime, freezegun.api, homeassistant.components, homeassistant.components.lock...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `homeassistant/components/qwikswitch/light.py` (PYTHON) | Magnitude: 27.56 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Space Indentation (indent_spaces: 18), Imports & Includes (import: 7), Documentation Blocks (doc: 6)
- `tests/components/google_assistant_sdk/test_application_credentials.py` (PYTHON) | Magnitude: 23.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 4), Test Assertions (test: 3)
- `tests/components/google_drive/test_application_credentials.py` (PYTHON) | Magnitude: 23.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 4), Test Assertions (test: 3)
- `homeassistant/components/pvpc_hourly_pricing/__init__.py` (PYTHON) | Magnitude: 30.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 11), Async & Concurrency (concurrency: 5), Imports & Includes (import: 5)
- `homeassistant/components/tts/const.py` (PYTHON) | Magnitude: 30.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 14), State Mutation (state_mutation: 13), UPPER_CASE Names (design_upper_case: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `homeassistant/components/osoenergy/sensor.py` (PYTHON) | Magnitude: 62.08 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), Variable Declarations (core_var_decl: 69), snake_case Names (design_snake_case: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `homeassistant/components/portainer/sensor.py` (PYTHON) | Magnitude: 90.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 345), Variable Declarations (core_var_decl: 164), snake_case Names (design_snake_case: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 39)
- `homeassistant/components/vesync/sensor.py` (PYTHON) | Magnitude: 42.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), Variable Declarations (core_var_decl: 120), snake_case Names (design_snake_case: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 43)
- `homeassistant/components/gpsd/__init__.py` (PYTHON) | Magnitude: 52.38 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)
- `homeassistant/components/v2c/sensor.py` (PYTHON) | Magnitude: 29.4 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/components/nexia/test_util.py` (PYTHON) | Magnitude: 6.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Defensive Checks (assert/try/guards) (safety: 5), Space Indentation (indent_spaces: 5), Documentation Blocks (doc: 3)
- `tests/components/sonos/test_helpers.py` (PYTHON) | Magnitude: 3.56 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), Test Assertions (test: 3)
- `tests/components/backup/test_models.py` (PYTHON) | Magnitude: 3.28 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)
- `tests/components/vallox/conftest.py` (PYTHON) | Magnitude: 71.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 15)
- `homeassistant/components/zha/silabs_multiprotocol.py` (PYTHON) | Magnitude: 79.12 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 33), Space Indentation (indent_spaces: 27), Async & Concurrency (concurrency: 12), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `homeassistant/components/camera/img_util.py` (PYTHON) | Magnitude: 61.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 11)
- `homeassistant/helpers/storage.py` (PYTHON) | Magnitude: 583.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 380), Structural Keywords (return/def/void/export) (structural_boundaries: 137), State Mutation (state_mutation: 80), Variable Declarations (core_var_decl: 58)
- `homeassistant/components/fibaro/entity.py` (PYTHON) | Magnitude: 96.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 21), Documentation Blocks (doc: 16)
- `tests/components/config/test_floor_registry.py` (PYTHON) | Magnitude: 348.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 326), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Async & Concurrency (concurrency: 50), Defensive Checks (assert/try/guards) (safety: 47)
- `homeassistant/components/led_ble/light.py` (PYTHON) | Magnitude: 97.62 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 45), State Mutation (state_mutation: 18), Async & Concurrency (concurrency: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/components/devolo_home_network/test_button.py` (PYTHON) | Magnitude: 98.5 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Defensive Checks (assert/try/guards) (safety: 15), Variable Declarations (core_var_decl: 15)
- `tests/components/metoffice/test_sensor.py` (PYTHON) | Magnitude: 134.84 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 50)
- `tests/components/axis/test_hub.py` (PYTHON) | Magnitude: 94.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28)
- `homeassistant/components/firefly_iii/sensor.py` (PYTHON) | Magnitude: 121.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 30)
- `tests/components/luftdaten/test_config_flow.py` (PYTHON) | Magnitude: 116.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Defensive Checks (assert/try/guards) (safety: 25), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `homeassistant/util/read_only_dict.py` (PYTHON) | Magnitude: 17.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `homeassistant/components/velbus/diagnostics.py` (PYTHON) | Magnitude: 33.72 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 20), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8), Generics & Type Parameters (generics: 7)
- `homeassistant/components/recorder/executor.py` (PYTHON) | Magnitude: 41.06 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10), Variable Declarations (core_var_decl: 9)
- `homeassistant/components/remote_calendar/diagnostics.py` (PYTHON) | Magnitude: 11.64 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 9), Imports & Includes (import: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `tests/components/fjaraskupan/__init__.py` (PYTHON) | Magnitude: 16.32 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 13), Space Indentation (indent_spaces: 12), snake_case Names (design_snake_case: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `homeassistant/components/volvo/binary_sensor.py` (PYTHON) | Magnitude: 42.04 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 291), Variable Declarations (core_var_decl: 174), snake_case Names (design_snake_case: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `tests/components/twinkly/test_light.py` (PYTHON) | Magnitude: 172.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Async & Concurrency (concurrency: 36), Variable Declarations (core_var_decl: 20)
- `tests/components/cookidoo/test_init.py` (PYTHON) | Magnitude: 79.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 252), Variable Declarations (core_var_decl: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 56), snake_case Names (design_snake_case: 55)
- `homeassistant/components/upcloud/coordinator.py` (PYTHON) | Magnitude: 24.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 6)
- `tests/components/bring/test_services.py` (PYTHON) | Magnitude: 58.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Async & Concurrency (concurrency: 21), Variable Declarations (core_var_decl: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `homeassistant/components/snooz/__init__.py` (PYTHON) | Magnitude: 51.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Space Indentation (indent_spaces: 24), Imports & Includes (import: 10), Async & Concurrency (concurrency: 7)
- `tests/components/netgear_lte/test_config_flow.py` (PYTHON) | Magnitude: 58.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 35), Space Indentation (indent_spaces: 35), Defensive Checks (assert/try/guards) (safety: 11), Variable Declarations (core_var_decl: 11)
- `homeassistant/components/tessie/select.py` (PYTHON) | Magnitude: 112.92 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Documentation Blocks (doc: 16), Imports & Includes (import: 12)
- `tests/components/unifiprotect/test_migrate.py` (PYTHON) | Magnitude: 299.44 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Async & Concurrency (concurrency: 40), Variable Declarations (core_var_decl: 33)
- `homeassistant/components/backup/coordinator.py` (PYTHON) | Magnitude: 19.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 9), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `homeassistant/components/modem_callerid/const.py` (PYTHON) | Magnitude: 21.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Variable Declarations (core_var_decl: 6), State Mutation (state_mutation: 5)
- `homeassistant/components/dlna_dms/const.py` (PYTHON) | Magnitude: 17.36 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Immutability (const/readonly/final) (immutability_locks: 18), Variable Declarations (core_var_decl: 18), PascalCase Names (design_pascal_case: 17)
- `homeassistant/components/adax/const.py` (PYTHON) | Magnitude: 21.2 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 6), UPPER_CASE Names (design_upper_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `homeassistant/components/mikrotik/const.py` (PYTHON) | Magnitude: 15.98 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 27), Variable Declarations (core_var_decl: 26), PascalCase Names (design_pascal_case: 26), Space Indentation (indent_spaces: 20)
- `homeassistant/components/brother/const.py` (PYTHON) | Magnitude: 22.24 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 7), UPPER_CASE Names (design_upper_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/components/zwave_js/test_migrate.py` (PYTHON) | Magnitude: 195.86 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 310), Variable Declarations (core_var_decl: 122), snake_case Names (design_snake_case: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 73)
- `tests/components/everlights/test_light.py` (PYTHON) | Magnitude: 4.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Defensive Checks (assert/try/guards) (safety: 6), Space Indentation (indent_spaces: 6), Documentation Blocks (doc: 3)
- `tests/components/ness_alarm/test_config_flow.py` (PYTHON) | Magnitude: 289.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 331), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 64)
- `tests/components/bond/test_diagnostics.py` (PYTHON) | Magnitude: 28.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 5), Imports & Includes (import: 5)
- `tests/components/input_select/test_reproduce_state.py` (PYTHON) | Magnitude: 22.62 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `homeassistant/components/history/websocket_api.py` (PYTHON) | Magnitude: 441.26 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), Structural Keywords (return/def/void/export) (structural_boundaries: 87), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 50)
- `homeassistant/components/deconz/light.py` (PYTHON) | Magnitude: 331.5 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 270), Structural Keywords (return/def/void/export) (structural_boundaries: 83), State Mutation (state_mutation: 52), Branches & Conditionals (branch: 47)
- `homeassistant/components/elevenlabs/tts.py` (PYTHON) | Magnitude: 269.72 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 65), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 50)
- `homeassistant/components/growatt_server/config_flow.py` (PYTHON) | Magnitude: 322.52 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 325), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Variable Declarations (core_var_decl: 75), snake_case Names (design_snake_case: 61)
- `homeassistant/components/config/entity_registry.py` (PYTHON) | Magnitude: 233.28 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), State Mutation (state_mutation: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `homeassistant/components/sensorpush_cloud/config_flow.py` (PYTHON) | Magnitude: 32.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 11)
- `homeassistant/components/switchbot_cloud/entity.py` (PYTHON) | Magnitude: 39.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `homeassistant/components/rainmachine/switch.py` (PYTHON) | Magnitude: 341.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 345), Structural Keywords (return/def/void/export) (structural_boundaries: 105), State Mutation (state_mutation: 71), Variable Declarations (core_var_decl: 71)
- `tests/components/mcp/conftest.py` (PYTHON) | Magnitude: 37.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 17), Test Assertions (test: 15)
- `homeassistant/components/aws_s3/diagnostics.py` (PYTHON) | Magnitude: 26.18 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 9), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `homeassistant/components/habitica/todo.py` (PYTHON) | Magnitude: 231.24 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Variable Declarations (core_var_decl: 85), snake_case Names (design_snake_case: 78)
- `homeassistant/components/switchbot_cloud/__init__.py` (PYTHON) | Magnitude: 667.64 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 377), Structural Keywords (return/def/void/export) (structural_boundaries: 86), State Mutation (state_mutation: 84), Variable Declarations (core_var_decl: 48)
- `homeassistant/components/conversation/chat_log.py` (PYTHON) | Magnitude: 582.42 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 550), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Variable Declarations (core_var_decl: 102), State Mutation (state_mutation: 81)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `homeassistant/components/yalexs_ble/lock.py` (PYTHON) | Magnitude: 78.3 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 16), Private Scope (private/static/_name) (encapsulation: 12)
- `tests/components/kegtron/__init__.py` (PYTHON) | Magnitude: 19.86 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 28), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8)
- `homeassistant/components/litejet/diagnostics.py` (PYTHON) | Magnitude: 4.62 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 9), Imports & Includes (import: 5), Explicit Casts & Conversions (explicit_casts: 3)
- `homeassistant/components/foscam/config_flow.py` (PYTHON) | Magnitude: 67.86 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 18), State Mutation (state_mutation: 16)
- `homeassistant/components/balboa/fan.py` (PYTHON) | Magnitude: 78.66 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Imports & Includes (import: 11), Documentation Blocks (doc: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `homeassistant/components/sfr_box/__init__.py` (PYTHON) | Magnitude: 101.74 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25)
- `script/hassfest/integration_info.py` (PYTHON) | Magnitude: 34.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 7)
- `homeassistant/components/ecowitt/sensor.py` (PYTHON) | Magnitude: 67.4 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Variable Declarations (core_var_decl: 143), snake_case Names (design_snake_case: 138), Long Names (design_long_vars: 38)
- `homeassistant/components/pi_hole/coordinator.py` (PYTHON) | Magnitude: 42.86 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 11), Branches & Conditionals (branch: 5)
- `homeassistant/components/airthings_ble/sensor.py` (PYTHON) | Magnitude: 120.16 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Variable Declarations (core_var_decl: 96), snake_case Names (design_snake_case: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 47)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `homeassistant/helpers/trigger.py` -> Churn: **79.42%** | Cog Load: 51.7333% | Debt: 14.7365%
- `homeassistant/bootstrap.py` -> Churn: **76.98%** | Cog Load: 66.4513% | Debt: 8.5891%
- `.github/workflows/ci.yaml` -> Churn: **72.8%** | Cog Load: 7.4752% | Debt: 83.2165%
- `tests/helpers/test_trigger.py` -> Churn: **61.61%** | Cog Load: 66.9408% | Debt: 0.0%
- `homeassistant/components/unifi_access/__init__.py` -> Churn: **56.46%** | Cog Load: 0.0% | Debt: 81.7574%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/components/zwave_js/test_api.py` -> **AlCalzone** (100.0% isolated ownership) | Magnitude: 4567.9
- `tests/components/sensor/test_recorder.py` -> **Sab44** (100.0% isolated ownership) | Magnitude: 4396.54
- `tests/components/zwave_js/test_config_flow.py` -> **Mike Degatano** (100.0% isolated ownership) | Magnitude: 3546.68
- `tests/components/assist_pipeline/test_websocket.py` -> **Artur Pragacz** (100.0% isolated ownership) | Magnitude: 2967.92
- `homeassistant/components/google_assistant/trait.py` -> **Kyle Johnson** (100.0% isolated ownership) | Magnitude: 2521.48

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `homeassistant/core.py` -> **Severity: 2925.648** (Blast Radius: 77.828 * Doc Risk: 37.5912%)
- `homeassistant/config_entries.py` -> **Severity: 1053.209** (Blast Radius: 22.527 * Doc Risk: 46.7532%)
- `homeassistant/exceptions.py` -> **Severity: 1001.63** (Blast Radius: 32.553 * Doc Risk: 30.7692%)
- `homeassistant/helpers/translation.py` -> **Severity: 676.513** (Blast Radius: 10.283 * Doc Risk: 65.7895%)
- `homeassistant/helpers/frame.py` -> **Severity: 676.415** (Blast Radius: 19.616 * Doc Risk: 34.4828%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 361 literal sites + 1 sites through wrappers = 362
- **`panics_and_aborts`:** 7789 literal sites + 93 sites through wrappers = 7882

- `parse_yaml` (function, panics_and_aborts, primitive): 22 call sites in 8 files -- `homeassistant/util/yaml/loader.py`
- `load_json_from_path` (function, panics_and_aborts, primitive): 16 call sites in 6 files -- `script/translations/util.py`
- `await_or_reraise` (function, panics_and_aborts, primitive): 12 call sites in 4 files -- `homeassistant/components/iaqualink/utils.py`
- `get_knx_module` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `homeassistant/components/knx/services.py`
- `test_task` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `tests/test_config_entries.py`
- `unsupported` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `homeassistant/helpers/template/__init__.py`
- `parse_calendar` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `homeassistant/components/remote_calendar/ics.py`
- `raise_unsupported_forecast` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `homeassistant/components/weather/__init__.py`
- `_raise_timeout_error` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `homeassistant/components/lamarzocco/update.py`
- `_unhandled_exception` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `tests/test_runner.py`
- `async_raise` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `tests/test_runner.py`
- `ecobee_date` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `homeassistant/components/ecobee/util.py`
*(+11 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 397151 call pairs -- scoped 49.3%, unique 0.0%, ambiguous 15.6%, external 35.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 397112 | 49.3% | 0.0% | 15.6% | 35.1% |
| shell | 39 | 2.6% | 0.0% | 0.0% | 97.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 14221 source files by call graph, 0 headers by include count, 8476 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `homeassistant/config_entries.py` | 2263 (+2679 possible) | 4131 | 4388 |
| `homeassistant/components/assist_pipeline/vad.py` | 1646 (+3 possible) | 2810 | 6598 |
| `homeassistant/setup.py` | 1223 | 4971 | 1669 |
| `homeassistant/core.py` | 1125 (+6408 possible) | 3156 | 3875 |
| `homeassistant/util/hass_dict.pyi` | 797 (+8 possible) | 1333 | 7023 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 4333 | 4333 | 0 |
| voluptuous | 2185 | 2206 | 0 |
| freezegun | 731 | 745 | 0 |
| yarl | 120 | 120 | 0 |
| pytest_unordered | 97 | 97 | 0 |
| httpx | 93 | 93 | 0 |
| propcache | 91 | 91 | 0 |
| bleak | 78 | 91 | 0 |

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
