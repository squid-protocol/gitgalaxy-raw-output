# ARCHITECTURAL_BRIEF: grpcio
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2503 analyzed artifact(s), 325258 LOC.
- **Load-bearing artifact:** `grpcio-1.80.0/include/grpc/support/port_platform.h` -- 1174 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/chttp2_transport.cc` -- pulls in 112 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `grpcio-1.80.0/src/core/tsi/test_creds/badclient.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 2604 |
| Analyzed Artifacts (Scanned) | 2503 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 101 |
| Total LOC | 325258 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.1% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4434 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1667 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.1876 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 306 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 1596 | 256890 | 63.8% |
| C | 669 | 51107 | 26.7% |
| PYTHON | 127 | 16327 | 5.1% |
| MARKDOWN | 80 | 0 | 3.2% |
| PLAINTEXT | 22 | 16 | 0.9% |
| PROTO | 4 | 156 | 0.2% |
| YAML | 3 | 707 | 0.1% |
| M4 | 1 | 28 | 0.0% |
| SHELL | 1 | 27 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2487 |
| unknown | unknown | 16 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 33%, Large Core Modules (3) 18%, Parameter Forwarders Files 13%, Type Conversions Files 9%, Data / Markup / Trivial 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2401 | 95.9% |
| Unknown | 16 | 0.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 86 | 3.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 101*

**Composition by Extension & Reason:**
- `.h`: 1x Excluded (Machine-Generated Source Code Signature: 4032 LOC), 1x Excluded (Machine-Generated Source Code Signature: 2331 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1876 LOC)
- `.pem`: 19x Excluded (Unsupported Extension: '.pem')
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 1959 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1450 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1112 LOC)
- `.cnf`: 7x Excluded (Unsupported Extension: '.cnf')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable), 1x Excluded (Lexical Monotony: High structural repetition detected in 2405 LOC)
- `.cc`: 1x Excluded (Embedded Hex Payload: 30369 hex tokens in 4372 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1054 LOC)
- `.modulemap`: 1x Excluded (Unsupported Extension: '.modulemap')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.cpp`: 1x Excluded (Monolithic Amalgamation: 180073 LOC exceeds the 150000 LOC backstop)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 1728 LOC)
- `.yaml`: 1x Zero-Density Threshold (LOC: 76, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.8 | 24.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 28.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 17.3 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.5 | 2.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 50.5 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 91.9 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 18502 | 1019 | 18 | `grpcio-1.80.0/src/core/ext/upb-gen/validate/validate.upb_minitable.c` |
| cleanup | 829 | 175 | 0 | `grpcio-1.80.0/src/python/grpcio/grpc/_channel.py` |
| guards | 40679 | 2065 | 44 | `grpcio-1.80.0/src/core/lib/experiments/experiments.cc` |
| danger | 2207 | 350 | 1 | `grpcio-1.80.0/src/core/call/call_filters.h` |
| concurrency | 1985 | 279 | 1 | `grpcio-1.80.0/src/python/grpcio/grpc/aio/_interceptor.py` |
| connectivity | 10912 | 1466 | 10 | `grpcio-1.80.0/src/core/ext/upb-gen/envoy/config/route/v3/route_components.upb_minitable.h` |
| io | 332 | 69 | 0 | `grpcio-1.80.0/src/core/lib/iomgr/tcp_windows.cc` |
| crypto | 0 | 0 | 0 | - |
| ipc | 22 | 12 | 0 | `grpcio-1.80.0/src/core/util/subprocess_posix.cc` |
| time | 42 | 16 | 0 | `grpcio-1.80.0/src/python/grpcio/grpc/_channel.py` |
| serialization | 3 | 1 | 0 | `grpcio-1.80.0/src/boringssl/gen_build_yaml.py` |
| regex | 0 | 0 | 0 | - |
| events | 213 | 55 | 0 | `grpcio-1.80.0/src/core/lib/iomgr/tcp_client_cfstream.cc` |
| tests | 129 | 47 | 0 | `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/http2_status.h` |
| docs | 4544 | 280 | 1 | `grpcio-1.80.0/include/grpc/event_engine/event_engine.h` |
| debt | 1843 | 445 | 2 | `grpcio-1.80.0/src/core/lib/experiments/experiments.h` |
| mutation | 46351 | 1549 | 52 | `grpcio-1.80.0/src/core/tsi/ssl_transport_security.cc` |
| dead_code | 8354 | 789 | 10 | `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/http2_server_transport.cc` |
| credential | 3 | 3 | 0 | `grpcio-1.80.0/src/core/credentials/transport/tls/spiffe_utils.cc` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **4.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `grpcio-1.80.0/src/core/lib/iomgr/tcp_windows.cc` (Hits: 31)
- `grpcio-1.80.0/src/core/lib/iomgr/tcp_client_windows.cc` (Hits: 30)
- `grpcio-1.80.0/src/core/lib/event_engine/windows/windows_endpoint.cc` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **port_platform.h** (`grpcio-1.80.0/include/grpc/support/port_platform.h`) — 1174 inbound connections
2. **ref_counted_ptr.h** (`grpcio-1.80.0/src/core/util/ref_counted_ptr.h`) — 324 inbound connections
3. **grpc_check.h** (`grpcio-1.80.0/src/core/util/grpc_check.h`) — 301 inbound connections
4. **grpc_check.cc** (`grpcio-1.80.0/src/core/util/grpc_check.cc`) — 296 inbound connections
5. **status.h** (`grpcio-1.80.0/src/core/lib/promise/detail/status.h`) — 285 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **chttp2_transport.cc** (`grpcio-1.80.0/src/core/ext/transport/chttp2/transport/chttp2_transport.cc`) — 112 outbound dependencies
2. **call.cc** (`grpcio-1.80.0/src/core/lib/surface/call.cc`) — 87 outbound dependencies
3. **client_channel_filter.cc** (`grpcio-1.80.0/src/core/client_channel/client_channel_filter.cc`) — 86 outbound dependencies
4. **grpclb.cc** (`grpcio-1.80.0/src/core/load_balancing/grpclb/grpclb.cc`) — 86 outbound dependencies
5. **rls.cc** (`grpcio-1.80.0/src/core/load_balancing/rls/rls.cc`) — 85 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ref_by` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/lib/iomgr/ev_poll_posix.cc`) -> Impact: **525.2** | LOC: 1146
- `unref_by` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/lib/iomgr/ev_poll_posix.cc`) -> Impact: **524.0** | LOC: 1122
- `JsonReader::Run` **(Compute Cores)** (@ `grpcio-1.80.0/src/core/util/json/json_reader.cc`) -> Impact: **383.8** | LOC: 575
  * *Intent:* // Call this function to start parsing the input. It will return the following: // . GRPC_JSON_DONE if the input got eof, and the parsing finished // ...
- `grpc_cq_internal_ref` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/lib/surface/completion_queue.cc`) -> Impact: **258.6** | LOC: 789
- `grpc_cq_internal_unref` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/lib/surface/completion_queue.cc`) -> Impact: **257.7** | LOC: 772
- `FilterStackCall::StartBatch` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/lib/surface/filter_stack_call.cc`) -> Impact: **172.3** | LOC: 405
- `gsec_aes_gcm_aead_crypter_decrypt_iovec` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/tsi/alts/crypt/aes_gcm.cc`) -> Impact: **142.3** | LOC: 193
- `grpc_chttp2_perform_read` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/parsing.cc`) -> Impact: **140.4** | LOC: 208
- `op_state_machine_locked` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/ext/transport/inproc/legacy_inproc_transport.cc`) -> Impact: **135.9** | LOC: 294
- `CdsResourceParse` **(Many-Argument Workhorses)** (@ `grpcio-1.80.0/src/core/xds/grpc/xds_cluster_parser.cc`) -> Impact: **121.9** | LOC: 291

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `grpcio-1.80.0/src/core/tsi/test_creds` | 18 | 80007.12 | 0.0% | 0.0% |
| `grpcio-1.80.0/src/core/lib/iomgr` | 127 | 11274.84 | 19.88% | 31.16% |
| `grpcio-1.80.0/src/core/ext/transport/chttp2/transport` | 91 | 10776.52 | 23.46% | 34.14% |
| `grpcio-1.80.0/src/core/xds/grpc` | 73 | 6207.12 | 19.78% | 38.46% |
| `grpcio-1.80.0/src/core/util` | 125 | 6116.12 | 18.74% | 28.39% |
| `grpcio-1.80.0/src/core/lib/promise` | 43 | 4849.12 | 17.42% | 29.64% |
| `grpcio-1.80.0/src/core/lib/event_engine/posix_engine` | 48 | 4841.96 | 23.17% | 30.78% |
| `grpcio-1.80.0/src/core/client_channel` | 50 | 4562.42 | 11.16% | 43.81% |
| `grpcio-1.80.0/src/core/lib/surface` | 40 | 4271.46 | 17.54% | 43.01% |
| `grpcio-1.80.0/src/python/grpcio/grpc` | 14 | 3993.54 | 42.66% | 55.11% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `grpcio-1.80.0/src/core/credentials/call/call_creds_registry_init.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/credentials/transport/alts/alts_credentials.h` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/credentials/transport/channel_creds_registry_init.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/credentials/transport/fake/fake_credentials.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/credentials/transport/tls/tls_credentials.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `grpcio-1.80.0/src/core/channelz/channel_trace.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/channelz/channelz_registry.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/config/core_configuration.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/ext/filters/channel_idle/idle_filter_state.cc` -> **100.0%** Exposure
- `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/bin_decoder.cc` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `grpcio-1.80.0/src/core/lib/experiments/experiments.h` -> **0** Orphaned Functions | **162** Duplicates
- `grpcio-1.80.0/src/core/client_channel/subchannel.cc` -> **82** Orphaned Functions | **36** Duplicates
- `grpcio-1.80.0/src/core/ext/upb-gen/envoy/admin/v3/clusters.upb.h` -> **106** Orphaned Functions | **0** Duplicates
- `grpcio-1.80.0/src/core/ext/upb-gen/envoy/admin/v3/certs.upb.h` -> **86** Orphaned Functions | **0** Duplicates
- `grpcio-1.80.0/src/core/server/server.cc` -> **76** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `grpcio-1.80.0/src/core/credentials/transport/tls/spiffe_utils.cc` -> **91.9441%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `22323` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `grpcio-1.80.0/src/core/tsi/test_creds/badclient.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/badserver.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/client-with-spiffe.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/client.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.194; role: Pure Producer (Foundation)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.194
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0004
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/tsi/test_creds/client1.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/client2.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/intermediate_ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/leaf_signed_by_intermediate.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/malformed-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/multi-domain.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/server0.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/server1.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/sni1.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/sni2.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/test_creds/sni3.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/tsi/ssl_transport_security.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.484)
- **Top Global Matches:** file_cluster_4: 5.484, file_cluster_6: 8.936, file_cluster_15: 12.412
- **Magnitude:** 2197.98 | **LOC:** 3334 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **53**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.8%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 69.8607% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tsi_create_ssl_server_handshaker_factory_with_options` **(Many-Argument Workhorses)** (Impact: 96.2)
  * `tsi_create_ssl_client_handshaker_factory_with_options` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `add_subject_alt_names_properties_to_peer` **(Many-Argument Workhorses)** (Impact: 64.4)
    * *Intent:* // Gets the subject SANs from an X509 cert as a tsi_peer_property.
  * `create_tsi_ssl_handshaker` **(Many-Argument Workhorses)** (Impact: 62.8)
  * `ssl_ctx_use_engine_private_key` **(Many-Argument Workhorses)** (Impact: 57.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 778
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 490`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 304`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 109`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 0.000843 | `Closeness (structural):` 0.004756
  * `Imports (Out-Degree: 42):` thread_annotations.h, bind_front.h, log.h, match.h, numbers.h, str_cat.h, string_view.h, inet.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/lib/iomgr/ev_poll_posix.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.511)
- **Top Global Matches:** file_cluster_4: 5.511, file_cluster_15: 9.457, file_cluster_16: 10.717
- **Magnitude:** 2154.2 | **LOC:** 1479 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.173; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ref_by` **(Many-Argument Workhorses)** (Impact: 525.2)
  * `unref_by` **(Many-Argument Workhorses)** (Impact: 524.0)
  * `pollset_work` **(Many-Argument Workhorses)** (Impact: 105.2)
  * `pollset_kick_ext` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `fd_end_poll` **(Many-Argument Workhorses)** (Impact: 36.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 173 instances
* *State Mutation (weighted view):* 573
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 227`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 32):` log.h, str_cat.h, str_format.h, assert.h, errno.h, alloc.h, port_platform.h, sync.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/chttp2_transport.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.075)
- **Top Global Matches:** file_cluster_4: 5.075, file_cluster_15: 9.313, file_cluster_12: 10.351
- **Magnitude:** 2117.02 | **LOC:** 3724 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **112**; blast radius 0.227; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.45% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `grpc_chttp2_mark_stream_closed` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `read_channel_args` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `close_transport_locked` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `grpc_chttp2_maybe_complete_recv_message` **(Compute Cores)** (Impact: 47.1)
  * `grpc_chttp2_transport::grpc_chttp2_transport` **(Many-Argument Workhorses)** (Impact: 43.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 727
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 431`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 367`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 112`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.227
  * `Betweenness (structural):` 0.004281 | `Closeness (structural):` 0.024043
  * `Imports (Out-Degree: 138):` attributes.h, flat_hash_map.h, hash.h, log.h, type_traits.h, random.h, status.h, cord.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/lib/channel/promise_based_filter.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.474)
- **Top Global Matches:** file_cluster_6: 5.474, file_cluster_4: 11.326, file_cluster_8: 13.539
- **Magnitude:** 1930.9 | **LOC:** 2576 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 0.181; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (90.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BaseCallData::ReceiveMessage::WakeInsideCombiner` **(Many-Argument Workhorses)** (Impact: 96.3)
  * `ServerCallData::StartBatch` **(Compute Cores)** (Impact: 87.4)
    * *Intent:* // Handle one grpc_transport_stream_op_batch
  * `Run` **(I/O & Config Routines)** (Impact: 85.0)
  * `ClientCallData::StartBatch` **(Compute Cores)** (Impact: 69.9)
    * *Intent:* // Handle one grpc_transport_stream_op_batch
  * `BaseCallData::SendMessage::WakeInsideCombiner` **(Compute Cores)** (Impact: 66.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 181 instances
* *State Mutation (weighted view):* 587
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 695`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 225`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Immutability (const/readonly/final) `immutability_locks: 39`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.181
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.018116
  * `Imports (Out-Degree: 47):` attributes.h, function_ref.h, log.h, status.h, str_cat.h, str_format.h, str_join.h, algorithm...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/python/grpcio/grpc/_channel.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_5: 6.551, file_cluster_12: 8.489, file_cluster_0: 10.52
- **Magnitude:** 1351.7 | **LOC:** 2230 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 0.644; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 80.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_consume_request_iterator` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* # TODO(xuanwn): Create a base class for IntegratedCall and SegregatedCall. # pylint: disable=too-man...
  * `_poll_connectivity` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* # NOTE(https://github.com/grpc/grpc/issues/3064): We'd rather not poll.
  * `_handle_event` **(Stateful Encapsulated Methods)** (Impact: 24.1)
  * `_next` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `create` **(Many-Argument Workhorses)** (Impact: 16.2)
    * *Intent:* # pylint: disable=too-many-arguments
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 128 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 559
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 303`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 19`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 40`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 60`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.644
  * `Betweenness (structural):` 2.7e-05 | `Closeness (structural):` 0.006094
  * `Imports (Out-Degree: 13):` copy, functools, grpc, grpc._cython, grpc._typing, grpc.experimental, logging, os...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/lib/surface/completion_queue.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.569)
- **Top Global Matches:** file_cluster_12: 9.569, file_cluster_7: 10.256, file_cluster_4: 10.633
- **Magnitude:** 1302.6 | **LOC:** 1447 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **32**; blast radius 0.224; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 98.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `grpc_cq_internal_ref` **(Many-Argument Workhorses)** (Impact: 258.6)
  * `grpc_cq_internal_unref` **(Many-Argument Workhorses)** (Impact: 257.7)
  * `cq_next` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `cq_pluck` **(Many-Argument Workhorses)** (Impact: 43.5)
  * `cq_end_op_for_next` **(Many-Argument Workhorses)** (Impact: 42.9)
    * *Intent:* // Queue a GRPC_OP_COMPLETED operation to a completion queue (with a // completion // type of GRPC_C...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 74`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.000196 | `Closeness (structural):` 0.021655
  * `Imports (Out-Degree: 36):` log.h, status.h, str_format.h, str_join.h, algorithm, atomic, event_engine.h, grpc.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/lib/iomgr/tcp_posix.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_4: 7.482, file_cluster_15: 7.651, file_cluster_12: 7.87
- **Magnitude:** 1242.04 | **LOC:** 2093 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **53**; blast radius 0.197; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 48.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_do_read` **(Many-Argument Workhorses)** (Impact: 76.1)
  * `tcp_flush` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `grpc_tcp_create` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `do_tcp_flush_zerocopy` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* // returns true if done, false if pending; if returning true, *error is set
  * `process_errors` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* /// For linux platforms, reads the socket's error queue and processes error /// messages from the qu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 167 instances
* *State Mutation (weighted view):* 570
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 236`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 17`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 33`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.197
  * `Betweenness (structural):` 0.000436 | `Closeness (structural):` 0.020433
  * `Imports (Out-Degree: 60):` thread_annotations.h, log.h, status.h, str_cat.h, string_view.h, algorithm, errno.h, endpoint_config.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/server/server.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_12: 6.389, file_cluster_15: 8.089, file_cluster_11: 9.618
- **Magnitude:** 1095.88 | **LOC:** 2280 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **68**; blast radius 0.188; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%)
- **Documentation Coverage:** 61.445% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RequestCallWithPossiblePublish` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `Server::SetupTransport` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `Server::ListenerState::AddLogicalConnection` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `Server::CallData::RecvInitialMetadataReady` **(Compute Cores)** (Impact: 20.9)
  * `MatchRequest` **(Defensive Guards)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 186`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 170`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 68`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Locks & Synchronization `sync_locks: 29`, Immutability (const/readonly/final) `immutability_locks: 59`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 0.005858 | `Closeness (structural):` 0.023794
  * `Imports (Out-Degree: 104):` cleanup.h, flat_hash_map.h, log.h, status.h, algorithm, atomic, byte_buffer.h, grpc.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `grpcio-1.80.0/src/core/load_balancing/rls/rls.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.295)
- **Top Global Matches:** file_cluster_15: 7.295, file_cluster_4: 7.958, file_cluster_11: 8.616
- **Magnitude:** 1054.38 | **LOC:** 2509 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **85**; blast radius 0.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Debt Markers (formerly Tech Debt) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RlsLb::UpdateLocked` **(Compute Cores)** (Impact: 50.5)
  * `RlsLbConfig::RouteLookupConfig::JsonPostLoad` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `BuildKeyMap` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* // // RlsLb::Picker // // Builds the key to be used for a request based on path and initial_metadata...
  * `RlsLb::Cache::Entry::OnRlsResponseLocked` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `RlsLbConfig::JsonPostLoad` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 173`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 85`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 148`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.176
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.0004
  * `Imports (Out-Degree: 83):` thread_annotations.h, hash.h, log.h, random.h, status.h, statusor.h, str_cat.h, str_format.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `grpcio-1.80.0/src/core/client_channel/client_channel_internal.h` (CPP) | Magnitude: 15.62 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 11), Public / Exported Surface (api: 5)
- `grpcio-1.80.0/src/core/lib/event_engine/event_engine_context.h` (CPP) | Magnitude: 2.74 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 3), Preprocessor Directives & Macros (macros: 2), Function Declarations (func_start: 1)
- `grpcio-1.80.0/src/core/lib/promise/loop.h` (CPP) | Magnitude: 68.74 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Calls & Signatures With Arguments (args: 23), Variable Declarations (core_var_decl: 23)
- `grpcio-1.80.0/src/core/call/interception_chain.h` (CPP) | Magnitude: 68.46 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Calls & Signatures With Arguments (args: 32), Function Declarations (func_start: 20)
- `grpcio-1.80.0/src/core/lib/experiments/config.h` (CPP) | Magnitude: 14.6 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Pointers & Addressing (pointers: 11), Calls & Signatures With Arguments (args: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `grpcio-1.80.0/src/core/ext/transport/chaotic_good_legacy/chaotic_good_transport.h` (CPP) | Magnitude: 55.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 36), Imports & Includes (import: 22)
- `grpcio-1.80.0/src/core/lib/event_engine/windows/native_windows_dns_resolver.cc` (CPP) | Magnitude: 35.2 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Imports & Includes (import: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Pointers & Addressing (pointers: 11)
- `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/ping_promise.cc` (CPP) | Magnitude: 41.74 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 21), Calls & Signatures With Arguments (args: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `grpcio-1.80.0/src/core/channelz/channelz.h` (CPP) | Magnitude: 241.6 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 488), Structural Keywords (return/def/void/export) (structural_boundaries: 223), Function Declarations (func_start: 85), Defensive Checks (assert/try/guards) (safety: 75)
- `grpcio-1.80.0/src/core/resolver/endpoint_addresses.h` (CPP) | Magnitude: 28.26 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Immutability (const/readonly/final) (immutability_locks: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 19)
- `grpcio-1.80.0/src/core/server/server_config_selector_filter.cc` (CPP) | Magnitude: 31.12 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 26), Calls & Signatures With Arguments (args: 15)
- `grpcio-1.80.0/src/core/transport/auth_context_comparator_registry.h` (CPP) | Magnitude: 18.66 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Public / Exported Surface (api: 5)
- `grpcio-1.80.0/src/core/xds/grpc/xds_http_filter.h` (CPP) | Magnitude: 28.34 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Immutability (const/readonly/final) (immutability_locks: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `grpcio-1.80.0/src/python/grpcio/grpc/_cython/_cygrpc/channel.pyx.pxi` (PYTHON) | Magnitude: 470.16 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), Structural Keywords (return/def/void/export) (structural_boundaries: 85), State Mutation (state_mutation: 68), Branches & Conditionals (branch: 63)
- `grpcio-1.80.0/src/python/grpcio/grpc/aio/_call.py` (PYTHON) | Magnitude: 648.58 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 491), Structural Keywords (return/def/void/export) (structural_boundaries: 189), Async & Concurrency (concurrency: 92), Private Scope (private/static/_name) (encapsulation: 64)
- `grpcio-1.80.0/src/core/credentials/transport/tls/grpc_tls_certificate_verifier.h` (CPP) | Magnitude: 33.58 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Immutability (const/readonly/final) (immutability_locks: 17), Defensive Checks (assert/try/guards) (safety: 14)
- `grpcio-1.80.0/setup.py` (PYTHON) | Magnitude: 317.28 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 271), State Mutation (state_mutation: 125), Variable Declarations (core_var_decl: 107), UPPER_CASE Names (design_upper_case: 59)
- `grpcio-1.80.0/src/python/grpcio/grpc/beta/_server_adaptations.py` (PYTHON) | Magnitude: 325.46 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 340), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Calls & Signatures With Arguments (args: 47), Function Declarations (func_start: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `grpcio-1.80.0/src/core/util/windows/string.cc` (CPP) | Magnitude: 29.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Pointers & Addressing (pointers: 8), Imports & Includes (import: 7), State Mutation (state_mutation: 6)
- `grpcio-1.80.0/src/core/lib/surface/call.cc` (CPP) | Magnitude: 265.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 352), Pointers & Addressing (pointers: 104), Imports & Includes (import: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 83)
- `grpcio-1.80.0/src/core/lib/iomgr/error.h` (CPP) | Magnitude: 26.66 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Documentation Blocks (doc: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 13)
- `grpcio-1.80.0/src/core/ext/transport/chaotic_good_legacy/message_chunker.h` (CPP) | Magnitude: 55.46 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 17), State Mutation (state_mutation: 11)
- `grpcio-1.80.0/src/core/lib/promise/promise_mutex.h` (CPP) | Magnitude: 28.52 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Locks & Synchronization (sync_locks: 16), Pointers & Addressing (pointers: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `grpcio-1.80.0/src/python/grpcio/grpc/_cython/_cygrpc/aio/common.pyx.pxi` (PYTHON) | Magnitude: 183.54 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 29), Defensive Checks (assert/try/guards) (safety: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `grpcio-1.80.0/src/core/lib/security/authorization/mock_cel/activation.h` (CPP) | Magnitude: 5.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Immutability (const/readonly/final) (immutability_locks: 5), Calls & Signatures With Arguments (args: 4)
- `grpcio-1.80.0/src/core/lib/iomgr/dualstack_socket_posix.cc` (CPP) | Magnitude: 5.18 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `grpcio-1.80.0/src/core/ext/upbdefs-gen/envoy/config/endpoint/v3/load_report.upbdefs.h` (C) | Magnitude: 18.36 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 18), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `grpcio-1.80.0/src/core/ext/upbdefs-gen/envoy/config/listener/v3/listener_components.upbdefs.h` (C) | Magnitude: 18.36 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 18), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `grpcio-1.80.0/src/core/ext/upbdefs-gen/xds/type/matcher/v3/range.upbdefs.h` (C) | Magnitude: 18.36 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 18), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/stream_lists.h` (CPP) | Magnitude: 15.74 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 2), Preprocessor Directives & Macros (macros: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `grpcio-1.80.0/src/core/util/unique_type_name.h` (CPP) | Magnitude: 26.82 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Immutability (const/readonly/final) (immutability_locks: 16), Function Declarations (func_start: 11)
- `grpcio-1.80.0/src/core/lib/promise/exec_ctx_wakeup_scheduler.h` (CPP) | Magnitude: 5.54 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `grpcio-1.80.0/include/grpc/slice_buffer.h` (CPP) | Magnitude: 15.72 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 9), Pointers & Addressing (pointers: 7)
- `grpcio-1.80.0/src/core/lib/security/authorization/authorization_policy_provider_vtable.cc` (CPP) | Magnitude: 6.9 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 10), Imports & Includes (import: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5)
- `grpcio-1.80.0/src/core/server/xds_channel_stack_modifier.cc` (CPP) | Magnitude: 33.26 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Pointers & Addressing (pointers: 14), Imports & Includes (import: 11)
- `grpcio-1.80.0/src/core/ext/transport/chttp2/transport/frame_rst_stream.h` (CPP) | Magnitude: 15.58 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Imports & Includes (import: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2)
- `grpcio-1.80.0/src/python/grpcio/grpc/_auth.py` (PYTHON) | Magnitude: 30.44 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7), State Mutation (state_mutation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `grpcio-1.80.0/src/core/call/request_buffer.cc` (CPP) | Magnitude: 116.52 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Pointers & Addressing (pointers: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 37)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `grpcio-1.80.0/src/core/ext/transport/chttp2/server/chttp2_server.cc` -> **Severity: 1.319** (Bridge: 0.0158 * Flux: 83.5946%)
- `grpcio-1.80.0/src/core/channelz/channelz.cc` -> **Severity: 0.667** (Bridge: 0.0067 * Flux: 99.2728%)
- `grpcio-1.80.0/src/core/server/server.cc` -> **Severity: 0.583** (Bridge: 0.0059 * Flux: 99.5222%)
- `grpcio-1.80.0/src/core/lib/event_engine/default_event_engine.cc` -> **Severity: 0.493** (Bridge: 0.0051 * Flux: 97.1821%)
- `grpcio-1.80.0/src/core/resolver/resolver.h` -> **Severity: 0.455** (Bridge: 0.0147 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `grpcio-1.80.0/include/grpc/slice.h` -> **Severity: 13.736** (Embedded: 0.1717 * Error Risk: 80.0%)
- `grpcio-1.80.0/include/grpc/grpc.h` -> **Severity: 13.443** (Embedded: 0.168 * Error Risk: 80.0%)
- `grpcio-1.80.0/src/core/util/alloc.cc` -> **Severity: 12.998** (Embedded: 0.1448 * Error Risk: 89.7654%)
- `grpcio-1.80.0/include/grpc/support/alloc.h` -> **Severity: 12.326** (Embedded: 0.1541 * Error Risk: 80.0%)
- `grpcio-1.80.0/src/core/util/string.cc` -> **Severity: 10.61** (Embedded: 0.1326 * Error Risk: 80.006%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `grpcio-1.80.0/src/core/lib/promise/detail/status.h` -> **Severity: 708.9** (Blast Radius: 7.089 * Doc Risk: 100.0%)
- `grpcio-1.80.0/include/grpc/event_engine/event_engine.h` -> **Severity: 410.264** (Blast Radius: 6.623 * Doc Risk: 61.9453%)
- `grpcio-1.80.0/src/core/util/time.h` -> **Severity: 402.959** (Blast Radius: 7.719 * Doc Risk: 52.2035%)
- `grpcio-1.80.0/src/core/channelz/zviz/environment.h` -> **Severity: 395.2** (Blast Radius: 3.952 * Doc Risk: 100.0%)
- `grpcio-1.80.0/src/core/util/debug_location.h` -> **Severity: 387.872** (Blast Radius: 7.43 * Doc Risk: 52.2035%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 333 literal sites + 455 sites through wrappers = 788
- **`panics_and_aborts`:** 439 literal sites + 52 sites through wrappers = 491

- `gpr_malloc` (function, memory_alloc, primitive): 102 call sites in 55 files -- `grpcio-1.80.0/src/core/util/alloc.cc`
- `Crash` (function, panics_and_aborts, primitive): 45 call sites in 23 files -- `grpcio-1.80.0/src/core/util/crash.cc`
- `gpr_zalloc` (function, memory_alloc, primitive): 41 call sites in 26 files -- `grpcio-1.80.0/src/core/util/alloc.cc`
- `GRPC_SLICE_MALLOC` (macro, memory_alloc, via grpc_slice_malloc): 37 call sites in 24 files -- `grpcio-1.80.0/include/grpc/slice.h`
- `maybe_copy_error_msg` (function, memory_alloc, via gpr_malloc): 31 call sites in 1 files -- `grpcio-1.80.0/src/core/tsi/alts/zero_copy_frame_protector/alts_iovec_record_protocol.cc`
- `gpr_realloc` (function, memory_alloc, primitive): 21 call sites in 14 files -- `grpcio-1.80.0/src/core/util/alloc.cc`
- `grpc_slice_from_copied_buffer` (function, memory_alloc, via grpc_slice_malloc): 16 call sites in 10 files -- `grpcio-1.80.0/src/core/lib/slice/slice.cc`
- `tsi_construct_string_peer_property_from_cstring` (function, memory_alloc, via tsi_construct_string_peer_property): 13 call sites in 4 files -- `grpcio-1.80.0/src/core/tsi/transport_security.cc`
- `tsi_construct_string_peer_property` (function, memory_alloc, via tsi_construct_allocated_string_peer_property): 11 call sites in 3 files -- `grpcio-1.80.0/src/core/tsi/transport_security.cc`
- `grpc_event_engine_endpoint_create` (function, memory_alloc, primitive): 10 call sites in 7 files -- `grpcio-1.80.0/src/core/lib/iomgr/event_engine_shims/endpoint.cc`
- `maybe_copy_error_msg` (function, memory_alloc, via gpr_malloc): 9 call sites in 1 files -- `grpcio-1.80.0/src/core/tsi/alts/crypt/gsec.cc`
- `CopyCoreString` (function, memory_alloc, via gpr_malloc): 8 call sites in 1 files -- `grpcio-1.80.0/src/core/credentials/transport/tls/tls_security_connector.cc`
*(+66 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 77677 call pairs -- scoped 33.9%, unique 0.7%, ambiguous 14.4%, external 51.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 72692 | 34.7% | 0.7% | 14.6% | 49.9% |
| python | 3313 | 32.9% | 0.1% | 16.7% | 50.3% |
| c | 1670 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 729 source files by call graph, 1304 headers by include count, 470 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `grpcio-1.80.0/src/core/util/grpc_check.cc` | 296 | 1139 | 718 |
| `grpcio-1.80.0/src/core/util/alloc.cc` | 120 | 324 | 417 |
| `grpcio-1.80.0/src/core/util/status_helper.cc` | 99 | 304 | 552 |
| `grpcio-1.80.0/src/core/util/validation_errors.cc` | 83 (+6 possible) | 241 | 384 |
| `grpcio-1.80.0/src/core/util/crash.cc` | 76 | 225 | 70 |

| Header | Files that include it |
|---|---|
| `grpcio-1.80.0/include/grpc/support/port_platform.h` | 1174 |
| `grpcio-1.80.0/src/core/util/grpc_check.h` | 301 |
| `grpcio-1.80.0/include/grpc/impl/codegen/log.h` | 283 |
| `grpcio-1.80.0/src/core/lib/promise/detail/status.h` | 283 |
| `grpcio-1.80.0/src/core/util/ref_counted_ptr.h` | 249 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| upb | 856 | 2354 | 0 |
| openssl | 21 | 413 | 185 |
| c-ares | 11 | 67 | 18 |
| glib | 8 | 14 | 11 |
| setuptools | 3 | 5 | 0 |
| Cython | 2 | 2 | 0 |
| grpc_tools | 2 | 3 | 0 |
| typing_extensions | 2 | 2 | 0 |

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
