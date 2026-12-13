# ARCHITECTURAL_BRIEF: esphome
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/esphome/esphome.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 7243 analyzed artifact(s), 468382 LOC.
- **Load-bearing artifact:** `esphome/core/component.h` -- 1087 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `esphome/dashboard/web_server.py` -- pulls in 61 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `esphome/components/http_request/httplib.h` at magnitude 6931.2 (structural weight, not risk).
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
| Total Artifacts | 7498 |
| Analyzed Artifacts (Scanned) | 7243 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 255 |
| Total LOC | 468382 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 96.6% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5789 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.111 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1658 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 84 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| YAML | 2771 | 32764 | 38.3% |
| CPP | 2546 | 262176 | 35.2% |
| PYTHON | 1867 | 169807 | 25.8% |
| PLAINTEXT | 13 | 0 | 0.2% |
| MARKDOWN | 12 | 0 | 0.2% |
| SHELL | 11 | 125 | 0.2% |
| JAVASCRIPT | 7 | 739 | 0.1% |
| JSON | 6 | 127 | 0.1% |
| C | 4 | 409 | 0.1% |
| PROTO | 2 | 2153 | 0.0% |
| DOCKERFILE | 1 | 60 | 0.0% |
| BATCH | 1 | 16 | 0.0% |
| XML | 1 | 0 | 0.0% |
| CSV | 1 | 6 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 7240 |
| utf-8 | bom | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Parameter Forwarders Files 16%, Large Core Modules (3) 9%, Compute Cores Files 7%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7218 | 99.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 25 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 255*

**Composition by Extension & Reason:**
- `.yaml`: 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 13x Excluded (ignored directory: debug), 4x Zero-Density Threshold (LOC: 51, Signals: 0)
- `no_extension`: 22x Unsupported Format (.undeterminable), 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 604 LOC)
- `.py`: 3x Excluded (Machine-Generated Source Code Signature: 68 LOC), 3x Excluded (ignored directory: debug), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.script`: 13x Excluded (Unsupported Extension: '.script')
- `.cpp`: 7x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 3900 LOC), 1x Excluded (Machine-Generated Source Code Signature: 2684 LOC)
- `.h`: 1x Excluded (Machine-Generated Source Code Signature: 3291 LOC), 1x Excluded (Machine-Generated Source Code Signature: 13 LOC), 1x Excluded (Machine-Generated Source Code Signature: 242 LOC)
- `.ttf`: 6x Excluded (Explicitly Denied Extension: '.ttf')
- `.conf`: 5x Excluded (Unsupported Extension: '.conf')
- `.j2`: 5x Excluded (Unsupported Extension: '.j2')
- `.md`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 249 LOC)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode)
- `.gtpl`: 2x Excluded (Unsupported Extension: '.gtpl')
- `.wav`: 2x Excluded (Explicitly Denied Extension: '.wav')
- `.bdf`: 2x Excluded (Unsupported Extension: '.bdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 16.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.8 | 26.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 15.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.7 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6091 | 1135 | 2 | `esphome/components/http_request/httplib.h` |
| cleanup | 1205 | 322 | 0 | `tests/unit_tests/test_main.py` |
| guards | 37465 | 2937 | 13 | `esphome/components/http_request/httplib.h` |
| danger | 3464 | 647 | 0 | `esphome/config_validation.py` |
| concurrency | 10951 | 1450 | 4 | `tests/dashboard/test_web_server.py` |
| connectivity | 14811 | 2665 | 5 | `esphome/components/http_request/httplib.h` |
| io | 1598 | 230 | 0 | `tests/unit_tests/test_writer.py` |
| crypto | 30 | 24 | 0 | `esphome/components/wifi/wpa2_eap.py` |
| ipc | 172 | 43 | 0 | `script/helpers.py` |
| time | 133 | 38 | 0 | `esphome/components/http_request/httplib.h` |
| serialization | 170 | 42 | 0 | `tests/dashboard/test_web_server.py` |
| regex | 615 | 111 | 0 | `tests/integration/test_continuation_actions.py` |
| events | 700 | 150 | 0 | `esphome/components/http_request/httplib.h` |
| tests | 5253 | 211 | 0 | `tests/components/time/posix_tz_parser.cpp` |
| docs | 11182 | 1483 | 3 | `esphome/core/helpers.h` |
| debt | 1376 | 264 | 0 | `.github/workflows/ci.yml` |
| mutation | 134952 | 3770 | 49 | `esphome/const.py` |
| dead_code | 12393 | 2028 | 4 | `esphome/components/waveshare_epaper/waveshare_epaper.cpp` |
| credential | 25 | 17 | 0 | `script/api_protobuf/api_protobuf.py` |
| threat | 28 | 8 | 0 | `esphome/core/helpers.cpp` |
| ml_ai | 8 | 5 | 0 | `esphome/components/display/display.cpp` |
| ui | 13 | 4 | 0 | `script/ci_memory_impact_comment.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/unit_tests/test_writer.py` (Hits: 159)
- `esphome/components/web_server/web_server.cpp` (Hits: 99)
- `esphome/components/http_request/httplib.h` (Hits: 97)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **component.h** (`esphome/core/component.h`) — 1087 inbound connections
2. **config_validation.py** (`esphome/config_validation.py`) — 1080 inbound connections
3. **codegen.py** (`esphome/codegen.py`) — 1049 inbound connections
4. **const.py** (`esphome/const.py`) — 1032 inbound connections
5. **log.h** (`esphome/core/log.h`) — 1014 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **web_server.py** (`esphome/dashboard/web_server.py`) — 61 outbound dependencies
2. **httplib.h** (`esphome/components/http_request/httplib.h`) — 61 outbound dependencies
3. **application.h** (`esphome/core/application.h`) — 50 outbound dependencies
4. **__main__.py** (`esphome/__main__.py`) — 43 outbound dependencies
5. **__init__.py** (`esphome/components/lvgl/__init__.py`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `PrometheusHandler::print_metric_labels_` **(Many-Argument Workhorses)** (@ `esphome/components/prometheus/prometheus_handler.cpp`) -> Impact: **299.0** | LOC: 953
- `SSLSocketStream::read` **(Many-Argument Workhorses)** (@ `esphome/components/http_request/httplib.h`) -> Impact: **288.1** | LOC: 1051
- `run_grouped_component_tests` **(Many-Argument Workhorses)** (@ `script/test_build_components`) -> Impact: **273.8** | LOC: 315
- `run_grouped_component_tests` **(Many-Argument Workhorses)** (@ `script/test_build_components.py`) -> Impact: **273.8** | LOC: 315
- `MCP2515::set_bitrate_` **(Many-Argument Workhorses)** (@ `esphome/components/mcp2515/mcp2515.cpp`) -> Impact: **242.7** | LOC: 316
- `Sim800LComponent::parse_cmd_` **(Compute Cores)** (@ `esphome/components/sim800l/sim800l.cpp`) -> Impact: **203.0** | LOC: 354
- `MQTTClientComponent::dns_found_callback` **(Many-Argument Workhorses)** (@ `esphome/components/mqtt/mqtt_client.cpp`) -> Impact: **199.2** | LOC: 503
- `SpeakerMediaPlayer::watch_media_commands_` **(I/O & Config Routines)** (@ `esphome/components/speaker/media_player/speaker_media_player.cpp`) -> Impact: **193.9** | LOC: 499
- `BLEClientBase::gattc_event_handler` **(Many-Argument Workhorses)** (@ `esphome/components/esp32_ble_client/ble_client_base.cpp`) -> Impact: **185.4** | LOC: 268
- `WiFiComponent::wifi_process_event_` **(Compute Cores)** (@ `esphome/components/wifi/wifi_component_esp_idf.cpp`) -> Impact: **177.3** | LOC: 492
  * *Intent:* // Events are processed from queue in main loop context, but listener notifications // must be deferred until after the state machine transitions (in ...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/integration` | 108 | 16404.08 | 30.48% | 0.0% |
| `esphome` | 37 | 13294.06 | 42.67% | 8.81% |
| `script` | 43 | 8433.54 | 34.36% | 3.14% |
| `esphome/core` | 58 | 8148.18 | 18.9% | 20.33% |
| `esphome/components/http_request` | 10 | 8086.76 | 38.52% | 23.56% |
| `tests/unit_tests` | 32 | 6942.3 | 9.5% | 0.0% |
| `esphome/components/remote_base` | 73 | 6332.12 | 39.72% | 39.19% |
| `esphome/components/api` | 30 | 4711.98 | 26.88% | 26.75% |
| `esphome/components/lvgl` | 18 | 4231.34 | 68.55% | 16.54% |
| `esphome/components/wifi` | 9 | 4202.66 | 56.84% | 61.79% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `esphome/components/ade7880/ade7880_i2c.cpp` -> **100.0%** Exposure
- `esphome/components/climate/climate.h` -> **100.0%** Exposure
- `esphome/components/esp32/core.cpp` -> **100.0%** Exposure
- `esphome/components/esp8266/core.cpp` -> **100.0%** Exposure
- `esphome/components/globals/globals_component.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docker/build.py` -> **100.0%** Exposure
- `docker/generate_tags.py` -> **100.0%** Exposure
- `esphome/analyze_memory/__init__.py` -> **100.0%** Exposure
- `esphome/analyze_memory/cli.py` -> **100.0%** Exposure
- `esphome/analyze_memory/demangle.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `esphome/components/waveshare_epaper/waveshare_epaper.cpp` -> **255** Orphaned Functions | **0** Duplicates
- `esphome/components/api/api_connection.cpp` -> **168** Orphaned Functions | **0** Duplicates
- `esphome/components/thermostat/thermostat_climate.cpp` -> **152** Orphaned Functions | **0** Duplicates
- `esphome/components/sprinkler/sprinkler.cpp` -> **144** Orphaned Functions | **0** Duplicates
- `tests/unit_tests/test_main.py` -> **138** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/unit_tests/fixtures/yaml_util/secrets.yaml` -> **100.0%** Exposure
- `tests/components/web_server/test_ota.esp32-idf.yaml` -> **99.9977%** Exposure
- `tests/components/ota/common.yaml` -> **99.9954%** Exposure
- `tests/components/opentherm/common.yaml` -> **83.3175%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `17182` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `esphome/components/http_request/httplib.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.758)
- **Top Global Matches:** file_cluster_4: 10.758, file_cluster_15: 11.7, file_cluster_12: 12.673
- **Magnitude:** 6931.2 | **LOC:** 9696 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **61**; blast radius 0.067; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.7%), Connectivity (formerly Api Exposure) (63.6%)
- **Documentation Coverage:** 99.889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SSLSocketStream::read` **(Many-Argument Workhorses)** (Impact: 288.1)
  * `Server::process_request` **(Many-Argument Workhorses)** (Impact: 129.0)
  * `parse` **(Many-Argument Workhorses)** (Impact: 103.6)
  * `find_content_type` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `status_message` **(Compute Cores)** (Impact: 99.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 569 instances
* *Async & Concurrency (weighted view):* 72
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 1944
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1190`, Structural Keywords (return/def/void/export) `structural_boundaries: 2539`, Calls & Signatures With Arguments `args: 1215`, Function Declarations `func_start: 639`, Class / Struct Declarations `class_start: 65`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 806`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 97`, Public / Exported Surface `api: 277`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 40`, Immutability (const/readonly/final) `immutability_locks: 1867`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000937
  * `Imports (Out-Degree: 1):` CoreFoundation.h, Security.h, TargetConditionals.h, algorithm, inet.h, array, atomic, decode.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `script/api_protobuf/api_protobuf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.939)
- **Top Global Matches:** file_cluster_12: 7.939, file_cluster_5: 8.643, file_cluster_15: 10.047
- **Magnitude:** 2826.98 | **LOC:** 3253 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 93.1%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.055; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.9%)
- **Documentation Coverage:** 81.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_message_type` **(Many-Argument Workhorses)** (Impact: 127.0)
  * `main` **(I/O & Config Routines)** (Impact: 75.8)
    * *Intent:* """Main function to generate the C++ classes."""
  * `build_type_usage_map` **(Compute Cores)** (Impact: 73.6)
  * `build_service_message_type` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `get_size_calculation` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* # For repeated fields, we always need to pass force=True to the underlying type's calculation # This...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 409 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 615`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 685`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 61`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 230`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 64`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, abc, aioesphomeapi.api_options_pb2, clang_format, enum, google.protobuf.descriptor_pb2, pathlib, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/config_validation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.225)
- **Top Global Matches:** file_cluster_12: 6.225, file_cluster_15: 8.605, file_cluster_16: 9.391
- **Magnitude:** 1897.4 | **LOC:** 2325 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 31.2%
- **Blast Radius:** changing it is visible to **1080** in-repo importer(s); it depends on **26**; blast radius 17.397; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.6%)
- **Documentation Coverage:** 63.8989% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `date_time` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `one_of` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* """Validate that the config option is one of the given values. :param values: The valid values for t...
  * `require_framework_version` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `validate_registry_entry` **(Defensive Guards)** (Impact: 24.9)
  * `validator` **(Defensive Guards)** (Impact: 23.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 239 instances
* *State Mutation (weighted view):* 819
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 341`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 141`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 127`, Documentation Blocks `doc: 60`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.397
  * `Betweenness (structural):` 0.00042 | `Closeness (structural):` 0.135571
  * `Imports (Out-Degree: 10):` __future__, collections.abc, contextlib, dataclasses, datetime, difflib, esphome, esphome.codegen...
  * `Imported By (In-Degree: 1080):` (Excluded from Brief to save tokens)

### `esphome/components/remote_base/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.094)
- **Top Global Matches:** file_cluster_15: 7.094, file_cluster_13: 7.106, file_cluster_12: 8.552
- **Magnitude:** 1788.8 | **LOC:** 2234 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 0.129; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (82.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `abbwelcome_action` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `validate_rc_switch_code` **(Defensive Guards)** (Impact: 9.2)
  * `validate_rc_switch_raw_code` **(Defensive Guards)** (Impact: 9.2)
  * `raw_action` **(Compute Cores)** (Impact: 6.5)
  * `validate_raw_alternating` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* # Raw
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 136 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 843
* *State Mutation (weighted view):* 309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 416`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 239`
* *Architecture:* Public / Exported Surface `api: 177`, Async & Concurrency `concurrency: 163`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.129
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.002276
  * `Imports (Out-Degree: 10):` esphome, esphome.codegen, esphome.components, esphome.config_validation, esphome.const, esphome.core, esphome.schema_extractors, esphome.util
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `esphome/dashboard/web_server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.396)
- **Top Global Matches:** file_cluster_5: 6.396, file_cluster_12: 7.075, file_cluster_7: 9.49
- **Magnitude:** 1497.92 | **LOC:** 1638 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **61**; blast radius 0.12; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%)
- **Documentation Coverage:** 74.4048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_cache_arguments` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `get` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* """Download a binary file."""
  * `get` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* # filter all ESP32 variants by requested platform if platform.startswith("esp32"): from esphome.comp...
  * `make_app` **(Compute Cores)** (Impact: 19.9)
  * `post` **(Compute Cores)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 159 instances
* *Async & Concurrency (weighted view):* 295
* *State Mutation (weighted view):* 545
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 227`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 113`, Async & Concurrency `concurrency: 70`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.12
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.00057
  * `Imports (Out-Degree: 20):` ..helpers, .const, .core, .entries, .models, .util.subprocess, .util.text, __future__...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `esphome/components/web_server/web_server.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.962)
- **Top Global Matches:** file_cluster_12: 7.962, file_cluster_4: 8.614, file_cluster_15: 9.464
- **Magnitude:** 1490.26 | **LOC:** 2535 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 86.4%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.062; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.0%), Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebServer::handleRequest` **(Compute Cores)** (Impact: 80.2)
  * `WebServer::climate_json_` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `WebServer::canHandle` **(Compute Cores)** (Impact: 55.1)
  * `match_url` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* // Parse URL and return match info // URL formats (disambiguated by HTTP method for 3-segment case):...
  * `WebServer::handle_fan_request` **(Compute Cores)** (Impact: 38.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 412`, Structural Keywords (return/def/void/export) `structural_boundaries: 468`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 146`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 116`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 136`
* *Architecture:* File & Network I/O `io: 99`, Imports & Includes `import: 21`
* *Defense:* Locks & Synchronization `sync_locks: 19`, Immutability (const/readonly/final) `immutability_locks: 108`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.062
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.003734
  * `Imports (Out-Degree: 61):` StreamString.h, cstdlib, climate.h, infrared.h, json_util.h, light_json_schema.h, logger.h, util.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `esphome/config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.041)
- **Top Global Matches:** file_cluster_12: 8.041, file_cluster_4: 8.537, file_cluster_5: 9.584
- **Magnitude:** 1433.1 | **LOC:** 1381 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **31**; blast radius 0.844; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Connectivity (formerly Api Exposure) (68.7%)
- **Documentation Coverage:** 91.1504% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `dump_dict` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `run` **(Many-Argument Workhorses)** (Impact: 49.3)
  * `validate_config` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `get_deepest_document_range_for_path` **(Defensive Guards)** (Impact: 29.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 211 instances
* *State Mutation (weighted view):* 684
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 262`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 85`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.844
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.057669
  * `Imports (Out-Degree: 19):` __future__, abc, contextlib, contextvars, difflib, esphome, esphome.components.external_components, esphome.components.packages...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `esphome/components/api/api_connection.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.245)
- **Top Global Matches:** file_cluster_15: 6.245, file_cluster_11: 8.308, file_cluster_16: 8.328
- **Magnitude:** 1430.78 | **LOC:** 2421 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 85.1%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **25**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `APIConnection::try_send_climate_state` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `APIConnection::dispatch_message_` **(Many-Argument Workhorses)** (Impact: 30.1)
    * *Intent:* // Dispatch message encoding based on message_type // Switch assigns function pointer, single call s...
  * `APIConnection::on_serial_proxy_request` **(Compute Cores)** (Impact: 28.7)
  * `APIConnection::process_batch_multi_` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* // Separated from process_batch_() so the single-message fast path gets a minimal // stack frame wit...
  * `APIConnection::on_alarm_control_panel_command_request` **(Compute Cores)** (Impact: 24.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 302`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 168`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 106`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.000282 | `Closeness (structural):` 0.004971
  * `Imports (Out-Degree: 75):` api_connection.h, api_frame_helper_noise.h, api_frame_helper_plaintext.h, cerrno, cinttypes, bluetooth_proxy.h, climate_mode.h, deep_sleep_component.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `esphome/components/haier/hon_climate.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.392)
- **Top Global Matches:** file_cluster_4: 7.392, file_cluster_6: 8.22, file_cluster_15: 14.346
- **Magnitude:** 1365.32 | **LOC:** 1383 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 0.143; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HonClimate::process_status_message_` **(Many-Argument Workhorses)** (Impact: 168.9)
  * `HonClimate::process_phase` **(Compute Cores)** (Impact: 98.6)
  * `HonClimate::fill_control_messages_queue_` **(I/O & Config Routines)** (Impact: 81.6)
  * `HonClimate::get_control_message` **(I/O & Config Routines)** (Impact: 76.9)
  * `HonClimate::status_handler_` **(Many-Argument Workhorses)** (Impact: 54.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 191 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 617
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 367`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 41`
* *Risk/State:* State Mutation `state_mutation: 235`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 44`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.000683
  * `Imports (Out-Degree: 13):` chrono, climate.h, uart.h, helpers.h, hon_climate.h, hon_packet.h, string
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `esphome/components/thermostat/thermostat_climate.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.777)
- **Top Global Matches:** file_cluster_4: 6.777, file_cluster_15: 8.532, file_cluster_11: 9.587
- **Magnitude:** 1361.76 | **LOC:** 1683 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 44.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (91.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ThermostatClimate::compute_action_` **(Compute Cores)** (Impact: 78.9)
  * `ThermostatClimate::switch_to_action_` **(Many-Argument Workhorses)** (Impact: 75.1)
  * `ThermostatClimate::switch_to_fan_mode_` **(Compute Cores)** (Impact: 52.0)
  * `ThermostatClimate::call_timer_callback_` **(Compute Cores)** (Impact: 37.2)
  * `ThermostatClimate::dump_config` **(I/O & Config Routines)** (Impact: 37.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 429
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 382`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 156`
* *Risk/State:* State Mutation `state_mutation: 181`, Commented-Out Code `dead_code: 13`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 152`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` cinttypes, application.h, helpers.h, log.h, thermostat_climate.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/const.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.967)
- **Top Global Matches:** file_cluster_2: 2.967, file_cluster_17: 5.402, file_cluster_15: 6.39
- **Magnitude:** 1360.46 | **LOC:** 1410 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **1032** in-repo importer(s); it depends on **2**; blast radius 19.227; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.4%), Connectivity (formerly Api Exposure) (44.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 1315`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.227
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.139992
  * `Imports (Out-Degree: 1):` enum, esphome.enum
  * `Imported By (In-Degree: 1032):` (Excluded from Brief to save tokens)

### `tests/dashboard/test_web_server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.23)
- **Top Global Matches:** file_cluster_13: 8.23, file_cluster_15: 8.774, file_cluster_11: 9.253
- **Magnitude:** 1334.58 | **LOC:** 1827 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (40.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.9%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 60.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* """Get a response for the given path."""
  * `test_archive_handler_with_build_folder` **(Many-Argument Workhorses)** (Impact: 5.0)
  * `test_download_binary_handler_path_traversal_protection` **(Many-Argument Workhorses)** (Impact: 4.7)
  * `_make_auth_handler` **(Stateful Encapsulated Methods)** (Impact: 4.7)
    * *Intent:* """Create a mock handler with the given Authorization header."""
  * `test_archive_handler_no_build_folder` **(Many-Argument Workhorses)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 97 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 671
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 450`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 320`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 80`, Async & Concurrency `concurrency: 186`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 165`, Documentation Blocks `doc: 77`, Test Assertions `test: 244`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` .common, __future__, argparse, asyncio, base64, collections.abc, contextlib, esphome...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/__main__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_12: 6.955, file_cluster_15: 8.005, file_cluster_4: 8.397
- **Magnitude:** 1315.72 | **LOC:** 1935 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 42.1%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **43**; blast radius 0.081; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.6%), Complexity Load (formerly Cognitive Load) (61.2%)
- **Documentation Coverage:** 76.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `choose_upload_log_host` **(Many-Argument Workhorses)** (Impact: 117.8)
  * `upload_using_esptool` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `run_miniterm` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `upload_program` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `command_rename` **(Many-Argument Workhorses)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 176 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 593
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 336`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 241`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.081
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000669
  * `Imports (Out-Degree: 30):` aioesphomeapi, argcomplete, argparse, click, collections.abc, contextlib, datetime, esphome...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/unit_tests/test_main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.11)
- **Top Global Matches:** file_cluster_12: 7.11, file_cluster_5: 9.42, file_cluster_13: 9.575
- **Magnitude:** 1310.84 | **LOC:** 3887 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.7%), Guard Balance (formerly Safety Score) (44.7%), Connectivity (formerly Api Exposure) (12.1%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 50.3012% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setup_build_info_test` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `setup_core` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `read` **(Compute Cores)** (Impact: 11.8)
    * *Intent:* """Read up to size bytes from the current chunk. This method respects the size argument and keeps an...
  * `test_command_rename_success` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `test_run_miniterm_batches_lines_with_same_timestamp` **(Defensive Guards)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 617
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 610`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 168`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 543`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 138`
* *Architecture:* File & Network I/O `io: 44`, Public / Exported Surface `api: 167`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 276`, Documentation Blocks `doc: 168`, Test Assertions `test: 447`, Resource Cleanup (close/free/dispose) `cleanup: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, collections.abc, dataclasses, esphome, esphome.__main__, esphome.components.esp32, esphome.const, esphome.core...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/components/waveshare_epaper/waveshare_epaper.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.031)
- **Top Global Matches:** file_cluster_15: 9.031, file_cluster_11: 9.283, file_cluster_16: 10.072
- **Magnitude:** 1295.38 | **LOC:** 4775 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.2%), Mutation Surface (formerly State Flux) (94.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WaveshareEPaperTypeA::display` **(I/O & Config Routines)** (Impact: 68.1)
  * `WaveshareEPaperTypeA::dump_config` **(Compute Cores)** (Impact: 24.0)
  * `WaveshareEPaperBWR::draw_absolute_pixel_internal` **(Compute Cores)** (Impact: 23.1)
  * `WaveshareEPaper7C::color_to_hex` **(Compute Cores)** (Impact: 22.8)
  * `WaveshareEPaper7C::draw_absolute_pixel_internal` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 255`
* *Risk/State:* State Mutation `state_mutation: 152`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 255`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 92`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000273
  * `Imports (Out-Degree: 13):` bitset, cinttypes, application.h, helpers.h, log.h, waveshare_epaper.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `script/build_language_schema.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.326)
- **Top Global Matches:** file_cluster_6: 9.326, file_cluster_4: 11.981, file_cluster_12: 17.149
- **Magnitude:** 1275.94 | **LOC:** 1093 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Complexity Load (formerly Cognitive Load) (77.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.1%)
- **Documentation Coverage:** 90.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 132.1)
    * *Intent:* """config_var can be a config_var or a schema: both are dicts config_var has a S_TYPE property, if t...
  * `convert_keys` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `add_referenced_recursive` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `shrink` **(I/O & Config Routines)** (Impact: 34.4)
    * *Intent:* """Shrink the extending schemas which has just an end type, e.g. at this point ota / port is type sc...
  * `build_schema` **(I/O & Config Routines)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 231 instances
* *State Mutation (weighted view):* 748
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 286`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 38`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` argparse, esphome, esphome.components, esphome.components.adc, esphome.components.esp32.boards, esphome.components.esp8266.boards, esphome.components.globals, esphome.components.image...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/components/display/display.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.66)
- **Top Global Matches:** file_cluster_4: 5.66, file_cluster_15: 8.771, file_cluster_16: 10.311
- **Magnitude:** 1162.22 | **LOC:** 932 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **6**; blast radius 0.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.9%), Complexity Load (formerly Cognitive Load) (93.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Display::filled_gauge` **(Many-Argument Workhorses)** (Impact: 102.4)
  * `Display::filled_flat_side_triangle_` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `Display::get_text_bounds` **(Many-Argument Workhorses)** (Impact: 62.0)
  * `Display::draw_pixels_at` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `Display::image` **(Many-Argument Workhorses)** (Impact: 46.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 74`
* *Risk/State:* State Mutation `state_mutation: 152`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.392
  * `Betweenness (structural):` 5.9e-05 | `Closeness (structural):` 0.009603
  * `Imports (Out-Degree: 14):` display.h, display_color_utils.h, hal.h, log.h, numbers, utility
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `esphome/components/toshiba/toshiba.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.389)
- **Top Global Matches:** file_cluster_8: 9.389, file_cluster_3: 16.715, file_cluster_6: 20.96
- **Magnitude:** 1149.9 | **LOC:** 1377 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ToshibaClimate::on_receive` **(Compute Cores)** (Impact: 142.7)
  * `ToshibaClimate::transmit_rac_pt1411hwru_` **(I/O & Config Routines)** (Impact: 51.1)
  * `ToshibaClimate::transmit_ras_2819t_` **(I/O & Config Routines)** (Impact: 45.1)
  * `ToshibaClimate::process_ras_2819t_command_` **(Compute Cores)** (Impact: 40.9)
  * `is_valid_ras_2819t_command` **(Compute Cores)** (Impact: 35.5)
    * *Intent:* /** * Validate RAS-2819T IR command structure and content */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 199 instances
* *State Mutation (weighted view):* 620
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 222`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 112`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` toshiba_ac_protocol.h, helpers.h, toshiba.h, vector
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `esphome/components/esp32/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.244)
- **Top Global Matches:** file_cluster_4: 5.244, file_cluster_12: 10.105, file_cluster_16: 10.117
- **Magnitude:** 1148.58 | **LOC:** 2292 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 51.8%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **25**; blast radius 4.235; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.2%)
- **Documentation Coverage:** 40.9639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_code` **(I/O & Config Routines)** (Impact: 137.7)
  * `final_validate` **(Compute Cores)** (Impact: 44.0)
    * *Intent:* # Imported locally to avoid circular import issues from esphome.components.psram import DOMAIN as PS...
  * `_check_versions` **(Compute Cores)** (Impact: 27.3)
  * `set_core_data` **(Compute Cores)** (Impact: 24.6)
  * `_validate_partition` **(Stateful Encapsulated Methods)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 150 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 569
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 269`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 34`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.235
  * `Betweenness (structural):` 0.000465 | `Closeness (structural):` 0.084234
  * `Imports (Out-Degree: 16):` .boards, .const, .gpio, contextlib, dataclasses, esphome, esphome.codegen, esphome.components.psram...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `esphome/analyze_memory/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.957)
- **Top Global Matches:** file_cluster_4: 8.957, file_cluster_5: 10.54, file_cluster_12: 10.719
- **Magnitude:** 1097.66 | **LOC:** 1464 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 0.209; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%)
- **Documentation Coverage:** 21.7391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_identify_component` **(Many-Argument Workhorses)** (Impact: 45.5)
    * *Intent:* """Identify which component a symbol belongs to."""
  * `_parse_map_file` **(Stateful Encapsulated Methods)** (Impact: 32.2)
    * *Intent:* """Parse linker map file to build authoritative symbol-to-library mapping. The linker map file conta...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.3)
  * `_source_file_to_component` **(Stateful Encapsulated Methods)** (Impact: 28.1)
    * *Intent:* """Map a source object file path to its component name. Args: source_file: Relative path like 'src/e...
  * `_parse_nm_source_output` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* """Parse nm output to map non-namespaced symbols to ESPHome components. Extracts global defined symb...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 175 instances
* *State Mutation (weighted view):* 558
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 208`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000855
  * `Imports (Out-Degree: 6):` .cli, .const, .demangle, .helpers, .toolchain, collections, dataclasses, esphome.platformio_api...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `esphome/components/sprinkler/sprinkler.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.485)
- **Top Global Matches:** file_cluster_15: 6.485, file_cluster_11: 7.771, file_cluster_4: 8.431
- **Magnitude:** 1088.9 | **LOC:** 1660 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sprinkler::load_next_valve_run_request_` **(Compute Cores)** (Impact: 29.1)
  * `Sprinkler::pump_in_use` **(Compute Cores)** (Impact: 28.7)
  * `Sprinkler::fsm_transition_from_valve_run_` **(I/O & Config Routines)** (Impact: 19.5)
  * `Sprinkler::next_valve_number_` **(Compute Cores)** (Impact: 19.1)
  * `Sprinkler::previous_valve_number_` **(Compute Cores)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 150`
* *Risk/State:* State Mutation `state_mutation: 156`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 144`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000137
  * `Imports (Out-Degree: 14):` automation.h, cinttypes, application.h, helpers.h, log.h, progmem.h, sprinkler.h, utility
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `esphome/components/wifi/wifi_component.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.471)
- **Top Global Matches:** file_cluster_4: 6.471, file_cluster_15: 10.117, file_cluster_11: 11.124
- **Magnitude:** 1085.46 | **LOC:** 2488 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 91.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **23**; blast radius 0.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.5234% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WiFiComponent::loop` **(I/O & Config Routines)** (Impact: 61.4)
  * `WiFiComponent::check_connecting_finished` **(Compute Cores)** (Impact: 43.6)
  * `WiFiComponent::transition_to_phase_` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* /// Transition from current retry phase to a new phase with logging and phase-specific setup /// Thi...
  * `WiFiComponent::determine_next_phase_` **(I/O & Config Routines)** (Impact: 34.5)
    * *Intent:* /// Determine the next retry phase based on current state and failure conditions /// This function e...
  * `WiFiComponent::start_connecting` **(Compute Cores)** (Impact: 31.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 337`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 105`
* *Risk/State:* State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 84`
* *Architecture:* Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 290`, Immutability (const/readonly/final) `immutability_locks: 103`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.000195 | `Closeness (structural):` 0.006105
  * `Imports (Out-Degree: 17):` algorithm, cassert, cinttypes, cmath, esp_eap_client.h, esp_wifi.h, esp_wpa2.h, captive_portal.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `esphome/core/helpers.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.428)
- **Top Global Matches:** file_cluster_15: 6.428, file_cluster_4: 7.757, file_cluster_16: 8.414
- **Magnitude:** 1071.68 | **LOC:** 895 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 77.8%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **14**; blast radius 1.678; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 98.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hsv_to_rgb` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `crc16` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `crc16be` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `format_hex_pretty_to` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `format_hex_internal` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* // Internal helper for hex formatting - base is 'a' for lowercase or 'A' for uppercase
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 464
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 72`
* *Risk/State:* State Mutation `state_mutation: 164`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 81`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.678
  * `Betweenness (structural):` 7.8e-05 | `Closeness (structural):` 0.094602
  * `Imports (Out-Degree: 6):` algorithm, cctype, cmath, cstdarg, cstdio, cstring, defines.h, hal.h...
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `esphome/cpp_generator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.848)
- **Top Global Matches:** file_cluster_12: 6.848, file_cluster_15: 7.372, file_cluster_16: 8.833
- **Magnitude:** 1054.48 | **LOC:** 1151 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **884** in-repo importer(s); it depends on **13**; blast radius 25.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.7352% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_lambda` **(Many-Argument Workhorses)** (Impact: 41.0)
  * `safe_exp` **(Defensive Guards)** (Impact: 30.6)
    * *Intent:* """Try to convert obj to an expression by automatically converting native python types to expression...
  * `templatable` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `Pvariable` **(Many-Argument Workhorses)** (Impact: 12.7)
    * *Intent:* """Declare a new pointer variable in the code generation. :param id_: The ID used to declare the var...
  * `operator` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """Various other operations. Named operator because it's a C++ keyword and can't occur in valid code...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 117 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 447
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 213`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 106`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.186
  * `Betweenness (structural):` 0.00012 | `Closeness (structural):` 0.123397
  * `Imports (Out-Degree: 7):` abc, collections.abc, esphome.components.globals, esphome.core, esphome.cpp_types, esphome.helpers, esphome.types, esphome.util...
  * `Imported By (In-Degree: 884):` (Excluded from Brief to save tokens)

### `esphome/components/wifi/wifi_component_esp_idf.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_6: 6.467, file_cluster_4: 11.125, file_cluster_8: 14.804
- **Magnitude:** 1033.4 | **LOC:** 1227 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 71.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.9%), Debt Markers (formerly Tech Debt) (82.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WiFiComponent::wifi_process_event_` **(Compute Cores)** (Impact: 177.3)
    * *Intent:* // Events are processed from queue in main loop context, but listener notifications // must be defer...
  * `event_handler` **(Compute Cores)** (Impact: 114.5)
    * *Intent:* // general design: event handler translates events and pushes them to a queue, // events get process...
  * `get_disconnect_reason_str` **(Compute Cores)** (Impact: 63.9)
  * `WiFiComponent::wifi_sta_connect_` **(Compute Cores)** (Impact: 62.7)
  * `WiFiComponent::wifi_mode_` **(Compute Cores)** (Impact: 58.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 121 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 135`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` algorithm, cinttypes, dhcpserver.h, esp_eap_client.h, esp_event.h, esp_netif.h, esp_system.h, esp_wifi.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `esphome/components/event/automation.h` (CPP) | Magnitude: 6.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 6), Space Indentation (indent_spaces: 5), Calls & Signatures With Arguments (args: 4)
- `esphome/components/duty_time/duty_time_sensor.h` (CPP) | Magnitude: 26.08 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38), Space Indentation (indent_spaces: 29), Pointers & Addressing (pointers: 18), Calls & Signatures With Arguments (args: 10)
- `esphome/components/hlk_fm22x/hlk_fm22x.h` (CPP) | Magnitude: 62.38 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Variable Declarations (core_var_decl: 48), Pointers & Addressing (pointers: 46)
- `esphome/components/aic3204/automation.h` (CPP) | Magnitude: 5.32 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 5), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 3)
- `esphome/components/sim800l/sim800l.h` (CPP) | Magnitude: 51.72 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Pointers & Addressing (pointers: 39), Calls & Signatures With Arguments (args: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `esphome/components/copy/sensor/copy_sensor.cpp` (CPP) | Magnitude: 3.56 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Function Declarations (func_start: 2)
- `esphome/components/climate/automation.h` (CPP) | Magnitude: 14.82 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Pointers & Addressing (pointers: 22), Calls & Signatures With Arguments (args: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `tests/benchmarks/components/binary_sensor/bench_binary_sensor_publish.cpp` (CPP) | Magnitude: 27.66 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 6), Variable Declarations (core_var_decl: 5)
- `esphome/components/copy/binary_sensor/copy_binary_sensor.cpp` (CPP) | Magnitude: 3.56 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Function Declarations (func_start: 2)
- `esphome/components/text/text_sensor/text_text_sensor.cpp` (CPP) | Magnitude: 3.52 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Immutability (const/readonly/final) (immutability_locks: 3), Space Indentation (indent_spaces: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `esphome/components/pn7150/pn7150.h` (CPP) | Magnitude: 37.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 182), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Pointers & Addressing (pointers: 54), Immutability (const/readonly/final) (immutability_locks: 42)
- `esphome/components/alarm_control_panel/alarm_control_panel_call.cpp` (CPP) | Magnitude: 51.92 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 72), Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Function Declarations (func_start: 15)
- `esphome/components/bmp3xx_i2c/bmp3xx_i2c.cpp` (CPP) | Magnitude: 9.68 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 6), Space Indentation (indent_spaces: 6), Function Declarations (func_start: 5)
- `esphome/components/mdns/mdns_esp8266.cpp` (CPP) | Magnitude: 19.28 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Calls & Signatures With Arguments (args: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)
- `esphome/components/speaker/media_player/speaker_media_player.h` (CPP) | Magnitude: 50.06 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Pointers & Addressing (pointers: 32), Function Declarations (func_start: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `script/clang_tidy_hash.py` (PYTHON) | Magnitude: 134.88 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 39), snake_case Names (design_snake_case: 36)
- `esphome/components/api/api_connection.h` (CPP) | Magnitude: 174.2 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 405), Pointers & Addressing (pointers: 318), Structural Keywords (return/def/void/export) (structural_boundaries: 184), Calls & Signatures With Arguments (args: 162)
- `tests/integration/test_host_mode_batch_delay.py` (PYTHON) | Magnitude: 85.82 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 12), Async & Concurrency (concurrency: 10)
- `esphome/components/lvgl/lvcode.py` (PYTHON) | Magnitude: 288.66 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 122), State Mutation (state_mutation: 65), Calls & Signatures With Arguments (args: 49)
- `tests/integration/test_strftime_to.py` (PYTHON) | Magnitude: 76.8 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/component_tests/packages/test_packages.py` (PYTHON) | Magnitude: 229.34 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 847), State Mutation (state_mutation: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Variable Declarations (core_var_decl: 90)
- `tests/component_tests/mipi_spi/conftest.py` (PYTHON) | Magnitude: 20.72 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 8), Branches & Conditionals (branch: 3)
- `tests/integration/test_object_id_no_friendly_name.py` (PYTHON) | Magnitude: 106.56 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Defensive Checks (assert/try/guards) (safety: 16), State Mutation (state_mutation: 15)
- `esphome/components/media_source/__init__.py` (PYTHON) | Magnitude: 30.52 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 9), Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 8)
- `tests/unit_tests/test_helpers.py` (PYTHON) | Magnitude: 344.66 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 557), Structural Keywords (return/def/void/export) (structural_boundaries: 224), Variable Declarations (core_var_decl: 165), snake_case Names (design_snake_case: 165)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `esphome/components/lvgl/widgets/obj.py` (PYTHON) | Magnitude: 8.92 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `esphome/components/cc1101/__init__.py` (PYTHON) | Magnitude: 247.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Variable Declarations (core_var_decl: 129), State Mutation (state_mutation: 87), snake_case Names (design_snake_case: 62)
- `esphome/components/hc8/hc8.cpp` (CPP) | Magnitude: 38.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Pointers & Addressing (pointers: 28), Calls & Signatures With Arguments (args: 13), Branches & Conditionals (branch: 9)
- `esphome/components/hmc5883l/sensor.py` (PYTHON) | Magnitude: 129.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 28), State Mutation (state_mutation: 27)
- `esphome/components/binary_sensor/automation.cpp` (CPP) | Magnitude: 71.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Pointers & Addressing (pointers: 68), Calls & Signatures With Arguments (args: 29), Branches & Conditionals (branch: 18)
- `esphome/components/sn74hc595/sn74hc595.cpp` (CPP) | Magnitude: 38.66 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 58), Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Function Declarations (func_start: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `esphome/components/sgp4x/sensor.py` (PYTHON) | Magnitude: 101.32 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 24), State Mutation (state_mutation: 21)
- `esphome/components/rp2040/gpio.py` (PYTHON) | Magnitude: 98.42 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 18)
- `esphome/zeroconf.py` (PYTHON) | Magnitude: 219.16 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Variable Declarations (core_var_decl: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 38)
- `esphome/components/factory_reset/__init__.py` (PYTHON) | Magnitude: 54.72 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12)
- `esphome/components/beken_spi_led_strip/light.py` (PYTHON) | Magnitude: 65.6 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Variable Declarations (core_var_decl: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `esphome/components/demo/demo_text_sensor.h` (CPP) | Magnitude: 6.92 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 3)
- `esphome/components/nextion/nextion_component.h` (CPP) | Magnitude: 6.2 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 7), Class / Struct Declarations (class_start: 3)
- `esphome/components/coolix/coolix.h` (CPP) | Magnitude: 16.88 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 5), Pointers & Addressing (pointers: 4)
- `esphome/components/noblex/noblex.h` (CPP) | Magnitude: 17.68 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `esphome/components/speaker/media_player/automation.h` (CPP) | Magnitude: 2.98 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Pointers & Addressing (pointers: 5), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `esphome/components/gcja5/sensor.py` (PYTHON) | Magnitude: 47.9 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `esphome/components/pipsolar/binary_sensor/__init__.py` (PYTHON) | Magnitude: 99.26 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), State Mutation (state_mutation: 63), Variable Declarations (core_var_decl: 62), UPPER_CASE Names (design_upper_case: 59)
- `tests/component_tests/deep_sleep/test_deep_sleep.py` (PYTHON) | Magnitude: 16.16 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Defensive Checks (assert/try/guards) (safety: 6), Documentation Blocks (doc: 5)
- `esphome/components/haier/sensor/__init__.py` (PYTHON) | Magnitude: 56.38 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Variable Declarations (core_var_decl: 79), snake_case Names (design_snake_case: 66), State Mutation (state_mutation: 18)
- `esphome/components/pmsa003i/sensor.py` (PYTHON) | Magnitude: 48.14 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 43), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `esphome/components/esp32_ble_server/ble_characteristic.cpp` (CPP) | Magnitude: 283.54 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 228), Pointers & Addressing (pointers: 173), Branches & Conditionals (branch: 71), State Mutation (state_mutation: 42)
- `esphome/components/speaker_source/speaker_source_media_player.cpp` (CPP) | Magnitude: 713.98 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 602), Pointers & Addressing (pointers: 258), Branches & Conditionals (branch: 213), State Mutation (state_mutation: 86)
- `esphome/components/seeed_mr24hpc1/seeed_mr24hpc1.cpp` (CPP) | Magnitude: 763.18 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 729), Pointers & Addressing (pointers: 481), Branches & Conditionals (branch: 279), State Mutation (state_mutation: 90)
- `esphome/components/rotary_encoder/rotary_encoder.cpp` (CPP) | Magnitude: 161.38 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Pointers & Addressing (pointers: 89), Bitwise Operations (bitwise_ops: 53), Branches & Conditionals (branch: 42)
- `esphome/components/pn7160/pn7160.cpp` (CPP) | Magnitude: 746.16 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 894), Pointers & Addressing (pointers: 309), Branches & Conditionals (branch: 268), Calls & Signatures With Arguments (args: 212)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/component_tests/packages/test_init.py` (PYTHON) | Magnitude: 27.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 12), Imports & Includes (import: 9)
- `esphome/components/substitutions/__init__.py` (PYTHON) | Magnitude: 322.54 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 225), Variable Declarations (core_var_decl: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 62), State Mutation (state_mutation: 60)
- `esphome/components/media_player/automation.h` (CPP) | Magnitude: 31.64 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 113), Generics & Type Parameters (generics: 32), Pointers & Addressing (pointers: 30), Space Indentation (indent_spaces: 30)
- `esphome/core/config.py` (PYTHON) | Magnitude: 491.08 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 473), Variable Declarations (core_var_decl: 97), State Mutation (state_mutation: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `esphome/components/seeed_mr60fda2/seeed_mr60fda2.cpp` (CPP) | Magnitude: 304.5 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Pointers & Addressing (pointers: 138), Branches & Conditionals (branch: 73), State Mutation (state_mutation: 64)
- `script/ci_memory_impact_comment.py` (PYTHON) | Magnitude: 528.6 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 426), Variable Declarations (core_var_decl: 178), snake_case Names (design_snake_case: 155), State Mutation (state_mutation: 119)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `esphome/components/socket/bsd_sockets_impl.h` (CPP) | Magnitude: 73.14 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Pointers & Addressing (pointers: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 30)
- `esphome/components/openthread/openthread.h` (CPP) | Magnitude: 24.72 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Pointers & Addressing (pointers: 30), Immutability (const/readonly/final) (immutability_locks: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `esphome/components/bl0906/sensor.py` (PYTHON) | Magnitude: 175.06 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Variable Declarations (core_var_decl: 63), snake_case Names (design_snake_case: 56), State Mutation (state_mutation: 30)
- `esphome/components/serial_proxy/serial_proxy.cpp` (CPP) | Magnitude: 95.12 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 123), Pointers & Addressing (pointers: 75), Branches & Conditionals (branch: 31), Calls & Signatures With Arguments (args: 25)
- `esphome/components/touchscreen/touchscreen.cpp` (CPP) | Magnitude: 200.06 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Pointers & Addressing (pointers: 86), State Mutation (state_mutation: 44), Branches & Conditionals (branch: 34)
- `tests/integration/fixtures/external_components/scheduler_bulk_cleanup_component/scheduler_bulk_cleanup_component.cpp` (CPP) | Magnitude: 0.03 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Calls & Signatures With Arguments (args: 15), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 9)
- `tests/integration/test_automations.py` (PYTHON) | Magnitude: 176.2 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `esphome/components/api/api_connection.cpp` -> Churn: **97.73%** | Cog Load: 72.5495% | Debt: 99.9944%
- `esphome/core/helpers.h` -> Churn: **95.59%** | Cog Load: 30.3829% | Debt: 99.6599%
- `esphome/components/esp32/__init__.py` -> Churn: **93.64%** | Cog Load: 68.1888% | Debt: 9.2361%
- `esphome/components/wifi/wifi_component.cpp` -> Churn: **89.18%** | Cog Load: 35.1714% | Debt: 99.6754%
- `esphome/components/wifi/wifi_component_esp8266.cpp` -> Churn: **83.63%** | Cog Load: 83.5795% | Debt: 67.741%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `script/api_protobuf/api_protobuf.py` -> **J. Nick Koston** (93.1% isolated ownership) | Magnitude: 2826.98
- `esphome/dashboard/web_server.py` -> **J. Nick Koston** (85.7% isolated ownership) | Magnitude: 1497.92
- `esphome/components/web_server/web_server.cpp` -> **J. Nick Koston** (86.4% isolated ownership) | Magnitude: 1490.26
- `esphome/components/api/api_connection.cpp` -> **J. Nick Koston** (85.1% isolated ownership) | Magnitude: 1430.78
- `tests/dashboard/test_web_server.py` -> **J. Nick Koston** (100.0% isolated ownership) | Magnitude: 1334.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `esphome/core/application.h` -> **Severity: 0.167** (Bridge: 0.0035 * Flux: 48.1746%)
- `esphome/core/component.cpp` -> **Severity: 0.087** (Bridge: 0.0025 * Flux: 35.2298%)
- `esphome/core/application.cpp` -> **Severity: 0.051** (Bridge: 0.0005 * Flux: 99.9994%)
- `esphome/components/esp32/__init__.py` -> **Severity: 0.046** (Bridge: 0.0005 * Flux: 100.0%)
- `esphome/config_validation.py` -> **Severity: 0.042** (Bridge: 0.0004 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `esphome/const.py` -> **Severity: 12.266** (Embedded: 0.14 * Error Risk: 87.6188%)
- `esphome/core/helpers.h` -> **Severity: 11.084** (Embedded: 0.1885 * Error Risk: 58.7998%)
- `esphome/core/log.h` -> **Severity: 9.627** (Embedded: 0.1936 * Error Risk: 49.7297%)
- `esphome/core/component.h` -> **Severity: 9.479** (Embedded: 0.1834 * Error Risk: 51.6772%)
- `esphome/config_validation.py` -> **Severity: 9.224** (Embedded: 0.1356 * Error Risk: 68.0388%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `esphome/core/__init__.py` -> **Severity: 2542.722** (Blast Radius: 27.942 * Doc Risk: 91.0%)
- `esphome/cpp_generator.py` -> **Severity: 2058.583** (Blast Radius: 25.186 * Doc Risk: 81.7352%)
- `esphome/core/hal.h` -> **Severity: 1441.5** (Blast Radius: 14.415 * Doc Risk: 100.0%)
- `esphome/core/helpers.h` -> **Severity: 1352.838** (Blast Radius: 31.634 * Doc Risk: 42.7653%)
- `esphome/core/gpio.h` -> **Severity: 1173.38** (Blast Radius: 13.539 * Doc Risk: 86.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 670 literal sites + 1 sites through wrappers = 671
- **`memory_alloc`:** 273 literal sites + 2 sites through wrappers = 275
- **`panics_and_aborts`:** 1303 literal sites + 14 sites through wrappers = 1317

- `_extract_tz_string` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `esphome/components/time/__init__.py`
- `_validate_load_certificate` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `esphome/components/wifi/wpa2_eap.py`
- `load_image` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `esphome/components/ili9xxx/display.py`
- `RingBuffer` (function, memory_alloc, primitive): 1 call sites in 1 files -- `esphome/components/usb_uart/usb_uart.h`
- `_load_yaml_internal` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/yaml_util.py`
- `_read_file_content_from_json_on_stdin` (function, debug_prints, primitive): 1 call sites in 1 files -- `esphome/vscode.py`
- `angle_to_position` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/components/as5600/__init__.py`
- `assign_from_initializer_list_` (function, memory_alloc, primitive): 1 call sites in 1 files -- `esphome/core/helpers.h`
- `ipaddress` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/config_validation.py`
- `ipv4address` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/config_validation.py`
- `load_config` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/config.py`
- `smpmgr_upload` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `esphome/components/nrf52/ota.py`
*(+2 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 88166 call pairs -- scoped 45.1%, unique 0.1%, ambiguous 14.2%, external 40.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 47666 | 49.0% | 0.1% | 16.4% | 34.6% |
| python | 40223 | 40.7% | 0.0% | 11.8% | 47.5% |
| javascript | 171 | 17.0% | 0.0% | 0.0% | 83.0% |
| c | 69 | 11.6% | 0.0% | 0.0% | 88.4% |
| shell | 37 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2591 source files by call graph, 1351 headers by include count, 3301 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `esphome/config_validation.py` | 1014 (+4 possible) | 331 | 274 |
| `esphome/cpp_generator.py` | 958 (+6 possible) | 216 | 371 |
| `esphome/core/component.cpp` | 337 (+107 possible) | 663 | 402 |
| `esphome/components/sensor/__init__.py` | 273 | 278 | 287 |
| `esphome/components/sensor/sensor.cpp` | 253 (+45 possible) | 263 | 260 |

| Header | Files that include it |
|---|---|
| `esphome/core/log.h` | 1014 |
| `esphome/core/component.h` | 840 |
| `esphome/core/helpers.h` | 542 |
| `esphome/core/hal.h` | 363 |
| `esphome/core/defines.h` | 317 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| aioesphomeapi | 71 | 77 | 0 |
| voluptuous | 11 | 11 | 0 |
| mbedtls | 8 | 35 | 25 |
| requests | 7 | 7 | 0 |
| openssl | 5 | 107 | 53 |
| hypothesis | 4 | 7 | 0 |
| pytest_asyncio | 4 | 4 | 0 |
| colorama | 3 | 3 | 0 |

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
