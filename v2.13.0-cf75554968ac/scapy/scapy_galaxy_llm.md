# ARCHITECTURAL_BRIEF: scapy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/secdev/scapy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 405 analyzed artifact(s), 162197 LOC.
- **Load-bearing artifact:** `scapy/packet.py` -- 247 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `scapy/utils.py` -- pulls in 51 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `doc/notebooks/tls/raw_data/pki/srv_key.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 867 |
| Analyzed Artifacts (Scanned) | 405 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 462 |
| Total LOC | 162197 |
| Volatility Index | 0.02 |
| % Scanned of codebase = | 46.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3577 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2628 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 30.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3758 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 380 | 161726 | 93.8% |
| YAML | 7 | 345 | 1.7% |
| PLAINTEXT | 7 | 5 | 1.7% |
| MARKDOWN | 6 | 0 | 1.5% |
| SHELL | 3 | 72 | 0.7% |
| BATCH | 2 | 49 | 0.5% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 400 |
| unknown | unknown | 5 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 27%, Large Core Modules (3) 25%, Data / Markup / Trivial 14%, Declarative / Non-Code 13%, Large Core Modules (2) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 392 | 96.8% |
| Unknown | 5 | 1.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 2.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 462*

**Composition by Extension & Reason:**
- `.uts`: 209x Excluded (Unsupported Extension: '.uts'), 3x Unsupported Format (.uts)
- `.png`: 45x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gz`: 24x Excluded (Explicitly Denied Extension: '.gz')
- `.raw`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.svg`: 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 3186 LOC), 1x Excluded (Machine-Generated Source Code Signature: 228 LOC)
- `.pcap`: 15x Excluded (Unsupported Extension: '.pcap'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ipynb`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.utsc`: 7x Excluded (Unsupported Extension: '.utsc')
- `.pem`: 4x Excluded (Unsupported Extension: '.pem'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ps1`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.0 | 33.9 | 34.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.0 | 62.2 | 64.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 25.8 | 8.7 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 35.9 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 31.9 | 18.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 83.3 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 81.5 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 82.1 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.0 | 91.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1478 | 172 | 10 | `scapy/modules/ldaphero.py` |
| cleanup | 500 | 108 | 4 | `scapy/utils.py` |
| guards | 5303 | 282 | 36 | `scapy/utils.py` |
| danger | 5635 | 287 | 35 | `scapy/utils.py` |
| concurrency | 157 | 48 | 1 | `scapy/utils.py` |
| connectivity | 12354 | 336 | 77 | `scapy/fields.py` |
| io | 438 | 81 | 4 | `scapy/utils.py` |
| crypto | 123 | 42 | 1 | `scapy/layers/ipsec.py` |
| ipc | 81 | 14 | 0 | `scapy/utils.py` |
| time | 175 | 48 | 1 | `scapy/layers/tls/cert.py` |
| serialization | 7 | 5 | 0 | `scapy/data.py` |
| regex | 78 | 30 | 0 | `scapy/asn1/mib.py` |
| events | 216 | 51 | 1 | `scapy/layers/smbserver.py` |
| tests | 19 | 8 | 0 | `scapy/contrib/automotive/gm/gmlan_scanner.py` |
| docs | 3381 | 333 | 24 | `scapy/contrib/scada/iec104/iec104_information_objects.py` |
| debt | 1523 | 184 | 12 | `scapy/layers/inet6.py` |
| mutation | 76894 | 352 | 450 | `scapy/contrib/automotive/bmw/definitions.py` |
| dead_code | 497 | 121 | 4 | `scapy/contrib/automotive/uds_logging.py` |
| credential | 0 | 0 | 0 | - |
| threat | 113 | 30 | 0 | `scapy/contrib/rtps/rtps.py` |
| ml_ai | 5 | 2 | 0 | `scapy/libs/matplot.py` |
| ui | 5 | 2 | 0 | `scapy/tools/UTscapy.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scapy/utils.py` (Hits: 67)
- `scapy/layers/tls/automaton_cli.py` (Hits: 26)
- `scapy/autorun.py` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **packet.py** (`scapy/packet.py`) — 247 inbound connections
2. **fields.py** (`scapy/fields.py`) — 211 inbound connections
3. **config.py** (`scapy/config.py`) — 183 inbound connections
4. **compat.py** (`scapy/compat.py`) — 140 inbound connections
5. **error.py** (`scapy/error.py`) — 135 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **utils.py** (`scapy/utils.py`) — 51 outbound dependencies
2. **config.py** (`scapy/config.py`) — 45 outbound dependencies
3. **kerberos.py** (`scapy/layers/kerberos.py`) — 37 outbound dependencies
4. **inet.py** (`scapy/layers/inet.py`) — 36 outbound dependencies
5. **all.py** (`scapy/all.py`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `scapy/layers/kerberos.py`) -> Impact: **272.8** | LOC: 208
- `_run` **(Many-Argument Workhorses)** (@ `scapy/sendrecv.py`) -> Impact: **270.7** | LOC: 219
- `p0f_impersonate` **(Many-Argument Workhorses)** (@ `scapy/modules/p0fv2.py`) -> Impact: **267.6** | LOC: 204
- `p0f_impersonate` **(Many-Argument Workhorses)** (@ `scapy/modules/p0f.py`) -> Impact: **264.8** | LOC: 204
- `tcpdump` **(Many-Argument Workhorses)** (@ `scapy/utils.py`) -> Impact: **174.3** | LOC: 269
- `bind` **(Many-Argument Workhorses)** (@ `scapy/layers/ldap.py`) -> Impact: **172.4** | LOC: 281
- `from_cli_arguments` **(Many-Argument Workhorses)** (@ `scapy/layers/spnego.py`) -> Impact: **164.0** | LOC: 182
- `__init__` **(Many-Argument Workhorses)** (@ `scapy/sendrecv.py`) -> Impact: **142.4** | LOC: 133
- `_bind` **(Many-Argument Workhorses)** (@ `scapy/layers/msrpce/rpcclient.py`) -> Impact: **132.8** | LOC: 207
- `interact` **(Many-Argument Workhorses)** (@ `scapy/main.py`) -> Impact: **132.6** | LOC: 301

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `scapy/layers` | 61 | 38402.34 | 37.43% | 28.9% |
| `scapy` | 34 | 25597.9 | 51.77% | 17.16% |
| `test/scapy/layers/tls/pki` | 5 | 20001.0 | 0.0% | 0.0% |
| `scapy/layers/tls` | 18 | 11403.88 | 47.71% | 47.94% |
| `scapy/modules` | 7 | 5870.82 | 47.26% | 39.64% |
| `doc/notebooks/tls/raw_data/pki` | 1 | 5000.0 | 0.0% | 0.0% |
| `scapy/layers/msrpce` | 10 | 3014.16 | 37.47% | 12.38% |
| `scapy/libs` | 7 | 1835.42 | 28.19% | 1.9% |
| `scapy/asn1` | 4 | 1752.5 | 49.63% | 17.72% |
| `scapy/arch/windows` | 3 | 1364.16 | 45.65% | 9.41% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `scapy/contrib/automotive/gm/gmlan_logging.py` -> **100.0%** Exposure
- `scapy/contrib/automotive/uds_logging.py` -> **100.0%** Exposure
- `scapy/contrib/carp.py` -> **100.0%** Exposure
- `scapy/layers/tls/basefields.py` -> **100.0%** Exposure
- `scapy/contrib/opc_da.py` -> **99.9992%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scapy/__init__.py` -> **100.0%** Exposure
- `scapy/ansmachine.py` -> **100.0%** Exposure
- `scapy/arch/bpf/consts.py` -> **100.0%** Exposure
- `scapy/arch/bpf/supersocket.py` -> **100.0%** Exposure
- `scapy/arch/libpcap.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `scapy/contrib/automotive/uds_logging.py` -> **43** Orphaned Functions | **0** Duplicates
- `scapy/contrib/dicom.py` -> **10** Orphaned Functions | **31** Duplicates
- `scapy/fields.py` -> **0** Orphaned Functions | **37** Duplicates
- `scapy/layers/inet6.py` -> **0** Orphaned Functions | **36** Duplicates
- `scapy/layers/smb2.py` -> **0** Orphaned Functions | **31** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3284` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `doc/notebooks/tls/raw_data/pki/srv_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/scapy/layers/tls/pki/ca_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/scapy/layers/tls/pki/cli_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/scapy/layers/tls/pki/srv_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/scapy/layers/tls/pki/srv_key_ed25519.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scapy/utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.698)
- **Top Global Matches:** file_cluster_12: 8.698, file_cluster_5: 9.067, file_cluster_7: 9.846
- **Magnitude:** 3908.48 | **LOC:** 4186 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **83** in-repo importer(s); it depends on **51**; blast radius 44.198; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.2%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.2356% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcpdump` **(Many-Argument Workhorses)** (Impact: 174.3)
  * `hexdiff` **(Many-Argument Workhorses)** (Impact: 112.1)
  * `AutoArgparse` **(Many-Argument Workhorses)** (Impact: 75.1)
  * `do_graph` **(Many-Argument Workhorses)** (Impact: 69.3)
  * `pretty_list` **(Many-Argument Workhorses)** (Impact: 57.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 13 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 589 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 1880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 502`, Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 235`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 173`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 702`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 67`, Public / Exported Surface `api: 158`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 106`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.198
  * `Betweenness (structural):` 0.073338 | `Closeness (structural):` 0.474308
  * `Imports (Out-Degree: 17):` argparse, array, collections, ctypes, decimal, difflib, enum, fcntl...
  * `Imported By (In-Degree: 83):` (Excluded from Brief to save tokens)

### `scapy/layers/kerberos.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.966)
- **Top Global Matches:** file_cluster_4: 4.966, file_cluster_6: 9.414, file_cluster_15: 11.601
- **Magnitude:** 3359.48 | **LOC:** 5679 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **37**; blast radius 1.104; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 272.8)
  * `GSS_Init_sec_context` **(Many-Argument Workhorses)** (Impact: 112.8)
  * `GSS_Accept_sec_context` **(Many-Argument Workhorses)** (Impact: 104.3)
  * `kpasswd` **(Many-Argument Workhorses)** (Impact: 101.8)
  * `GSS_WrapEx` **(Many-Argument Workhorses)** (Impact: 91.6)
    * *Intent:* """ [MS-KILE] sect 3.4.5.4 - AES: RFC4121 sect 4.2.6.2 and [MS-KILE] sect 3.4.5.4.1 - HMAC-RC4: RFC4...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 384 instances
* *State Mutation (weighted view):* 1580
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 408`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 114`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 812`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 190`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Documentation Blocks `doc: 34`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.104
  * `Betweenness (structural):` 0.002086 | `Closeness (structural):` 0.039277
  * `Imports (Out-Degree: 26):` collections, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.serialization, datetime, enum, os, prompt_toolkit, re...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `scapy/fields.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.875)
- **Top Global Matches:** file_cluster_12: 7.875, file_cluster_5: 8.686, file_cluster_7: 8.952
- **Magnitude:** 3357.58 | **LOC:** 4002 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **211** in-repo importer(s); it depends on **27**; blast radius 34.358; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getfield` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* # type: (Packet, bytes) -> Tuple[bytes, List[BasePacket]] c = len_pkt = cls = None if self.length_fr...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `_build_config_representation` **(Stateful Encapsulated Methods)** (Impact: 31.5)
    * *Intent:* # type: (Dict[str, Any]) -> None assoc_table = dict() for key in config: value_spec = config[key] va...
  * `getfield` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `any2i` **(Defensive Guards)** (Impact: 23.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 364 instances
* *State Mutation (weighted view):* 1258
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 373`, Structural Keywords (return/def/void/export) `structural_boundaries: 929`, Calls & Signatures With Arguments `args: 369`, Function Declarations `func_start: 359`, Class / Struct Declarations `class_start: 135`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 152`, State Mutation `state_mutation: 530`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 37`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 355`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.358
  * `Betweenness (structural):` 0.02838 | `Closeness (structural):` 0.537209
  * `Imports (Out-Degree: 13):` calendar, collections, copy, datetime, enum, inspect, math, scapy.base_classes...
  * `Imported By (In-Degree: 211):` (Excluded from Brief to save tokens)

### `scapy/layers/inet6.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.128)
- **Top Global Matches:** file_cluster_12: 7.128, file_cluster_4: 9.278, file_cluster_7: 9.608
- **Magnitude:** 3247.0 | **LOC:** 4249 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **25**; blast radius 4.266; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.1003% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `answers` **(Defensive Guards)** (Impact: 59.9)
  * `NDP_Attack_Kill_Default_Router` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `NDP_Attack_NA_Spoofing` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `in6_pseudoheader` **(Many-Argument Workhorses)** (Impact: 40.8)
    * *Intent:* # type: (int, IP, int) -> PseudoIPv6 """
  * `hashret` **(Defensive Guards)** (Impact: 39.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 410 instances
* *State Mutation (weighted view):* 1600
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 678`, Calls & Signatures With Arguments `args: 240`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 135`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 780`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 18`, Duplicated Logic `duplicate_logic: 36`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 284`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.266
  * `Betweenness (structural):` 0.003963 | `Closeness (structural):` 0.314216
  * `Imports (Out-Degree: 20):` hashlib, random, scapy.arch, scapy.as_resolvers, scapy.base_classes, scapy.compat, scapy.config, scapy.consts...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `scapy/packet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.64)
- **Top Global Matches:** file_cluster_4: 9.64, file_cluster_12: 9.794, file_cluster_7: 10.925
- **Magnitude:** 3173.72 | **LOC:** 2687 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **247** in-repo importer(s); it depends on **24**; blast radius 100.532; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.3569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `explore` **(Compute Cores)** (Impact: 80.0)
    * *Intent:* # type: (Optional[str]) -> None """Function used to discover the Scapy layers and protocols. It help...
  * `canvas_dump` **(Many-Argument Workhorses)** (Impact: 74.7)
    * *Intent:* # type: (int, int) -> pyx.canvas.canvas if PYX == 0: raise ImportError("PyX and its dependencies mus...
  * `getlayer` **(Many-Argument Workhorses)** (Impact: 69.1)
  * `_show_or_dump` **(Many-Argument Workhorses)** (Impact: 67.9)
  * `sprintf` **(Many-Argument Workhorses)** (Impact: 60.0)
    * *Intent:* # type: (str, int) -> str """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 492 instances
* *State Mutation (weighted view):* 1570
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 449`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 108`, State Mutation `state_mutation: 586`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 138`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 64`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 100.532
  * `Betweenness (structural):` 0.034077 | `Closeness (structural):` 0.640518
  * `Imports (Out-Degree: 11):` collections, copy, itertools, json, prompt_toolkit, prompt_toolkit.formatted_text, prompt_toolkit.shortcuts.dialogs, pyx...
  * `Imported By (In-Degree: 247):` (Excluded from Brief to save tokens)

### `scapy/layers/inet.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.38)
- **Top Global Matches:** file_cluster_12: 8.38, file_cluster_7: 9.946, file_cluster_5: 10.183
- **Magnitude:** 2666.82 | **LOC:** 2559 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **36**; blast radius 10.891; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.3175% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_graph` **(Many-Argument Workhorses)** (Impact: 115.1)
  * `trace3D_notebook` **(Compute Cores)** (Impact: 53.9)
    * *Intent:* """Same than trace3D, used when ran from Jupyter notebooks"""
  * `fragleak` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `i2m` **(Defensive Guards)** (Impact: 36.0)
  * `answers` **(Defensive Guards)** (Impact: 36.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 402 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 1336
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 349`, Structural Keywords (return/def/void/export) `structural_boundaries: 462`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 98`, State Mutation `state_mutation: 532`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 155`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.891
  * `Betweenness (structural):` 0.012756 | `Closeness (structural):` 0.348967
  * `Imports (Out-Degree: 21):` cartopy.crs, collections, geoip2.database, geoip2.errors, hashlib, matplotlib, matplotlib.collections, multiprocessing...
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `scapy/layers/dcerpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.6)
- **Top Global Matches:** file_cluster_12: 7.6, file_cluster_15: 7.911, file_cluster_16: 8.511
- **Magnitude:** 2157.12 | **LOC:** 3407 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **23**; blast radius 1.715; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.3%), Connectivity (formerly Api Exposure) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.2129% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `in_pkt` **(Many-Argument Workhorses)** (Impact: 80.6)
    * *Intent:* # The PDU header, PDU body, and sec_trailer MUST be passed in the input message, in # this order, to...
  * `out_pkt` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `_up_pkt` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* """ Common function to handle the DCE/RPC session: what interfaces are bind, opnums, etc. """
  * `addfield` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `register_dcerpc_interface` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* """ Register a DCE/RPC interface """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 248 instances
* *State Mutation (weighted view):* 1042
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 222`, Structural Keywords (return/def/void/export) `structural_boundaries: 480`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 546`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* Public / Exported Surface `api: 196`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.715
  * `Betweenness (structural):` 0.002197 | `Closeness (structural):` 0.041634
  * `Imports (Out-Degree: 14):` collections, enum, functools, importlib, inspect, scapy.base_classes, scapy.compat, scapy.config...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `scapy/layers/tls/handshake.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.196)
- **Top Global Matches:** file_cluster_12: 6.196, file_cluster_7: 8.923, file_cluster_15: 9.267
- **Magnitude:** 1779.34 | **LOC:** 1771 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **22**; blast radius 0.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.2%), Guard Balance (formerly Safety Score) (84.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.8049% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `tls_session_update` **(Many-Argument Workhorses)** (Impact: 30.7)
    * *Intent:* """ Either for parsing or building, we store the server_random along with the raw string representin...
  * `post_dissection` **(Compute Cores)** (Impact: 25.6)
  * `tls_session_update` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* """ Either for parsing or building, we store the server_random along with the raw string representin...
  * `post_build` **(Many-Argument Workhorses)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 292 instances
* *State Mutation (weighted view):* 967
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 222`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 383`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 109`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.827
  * `Betweenness (structural):` 0.015088 | `Closeness (structural):` 0.183791
  * `Imports (Out-Degree: 17):` cryptography.hazmat.backends, cryptography.hazmat.primitives, math, os, scapy.compat, scapy.config, scapy.error, scapy.fields...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `scapy/sendrecv.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.243)
- **Top Global Matches:** file_cluster_4: 9.243, file_cluster_6: 11.12, file_cluster_12: 12.663
- **Magnitude:** 1651.96 | **LOC:** 1568 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **23**; blast radius 7.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Complexity Load (formerly Cognitive Load) (66.2%)
- **Documentation Coverage:** 97.4026% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_run` **(Many-Argument Workhorses)** (Impact: 270.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 142.4)
  * `__sr_loop` **(Many-Argument Workhorses)** (Impact: 90.1)
    * *Intent:* # SEND/RECV LOOP METHODS
  * `__gen_send` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `bridge_and_sniff` **(Many-Argument Workhorses)** (Impact: 58.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 186 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 258`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.222
  * `Betweenness (structural):` 0.001589 | `Closeness (structural):` 0.364674
  * `Imports (Out-Degree: 14):` itertools, os, re, scapy.automaton, scapy.base_classes, scapy.compat, scapy.config, scapy.data...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `scapy/automaton.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.105)
- **Top Global Matches:** file_cluster_12: 9.105, file_cluster_7: 9.216, file_cluster_5: 9.746
- **Magnitude:** 1632.72 | **LOC:** 1630 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **26**; blast radius 3.994; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Guard Balance (formerly Safety Score) (82.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 58.1)
    * *Intent:* # type: (str, Tuple[Any], Dict[str, Any]) -> Type[Automaton] cls = super(Automaton_metaclass, cls)._...
  * `spawn` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `_do_iter` **(Compute Cores)** (Impact: 49.2)
    * *Intent:* # type: () -> Iterator[Union[Automaton.AutomatonException, Automaton.AutomatonStopped, ATMT.NewState...
  * `_do_control` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* # type: (threading.Event, Any, Any) -> None with self.started: self.threadid = threading.current_thr...
  * `build_graph` **(Compute Cores)** (Impact: 43.0)
    * *Intent:* # type: () -> str s = 'digraph "%s" {\n' % self.__class__.__name__ se = "" # Keep initial nodes at t...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 186 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, State Mutation `state_mutation: 373`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 101`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.994
  * `Betweenness (structural):` 0.001157 | `Closeness (structural):` 0.325122
  * `Imports (Out-Degree: 11):` collections, ctypes, inspect, itertools, logging, os, random, scapy.arch...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `scapy/layers/dns.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.695)
- **Top Global Matches:** file_cluster_4: 6.695, file_cluster_12: 10.039, file_cluster_6: 11.692
- **Magnitude:** 1602.94 | **LOC:** 2029 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **28**; blast radius 0.986; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.5%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 71.7742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_options` **(Many-Argument Workhorses)** (Impact: 122.9)
  * `make_reply` **(Many-Argument Workhorses)** (Impact: 114.9)
    * *Intent:* # Build reply from the request resp = req.copy() if Ether in req: if self.mDNS: resp[Ether].src, res...
  * `dns_resolve` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* """ Perform a simple DNS resolution using conf.nameservers with caching :param qname: the name to qu...
  * `dns_get_str` **(Many-Argument Workhorses)** (Impact: 35.8)
    * *Intent:* """This function decompresses a string s, starting from the given pointer. :param s: the string to d...
  * `dns_compress` **(Defensive Guards)** (Impact: 31.0)
    * *Intent:* """This function compresses a DNS packet according to compression rules. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 210 instances
* *State Mutation (weighted view):* 731
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 311`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 95`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.986
  * `Betweenness (structural):` 0.000636 | `Closeness (structural):` 0.037434
  * `Imports (Out-Degree: 20):` abc, collections, itertools, math, operator, scapy.ansmachine, scapy.arch, scapy.base_classes...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `scapy/modules/ticketer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.384)
- **Top Global Matches:** file_cluster_4: 5.384, file_cluster_16: 8.398, file_cluster_15: 8.457
- **Magnitude:** 1575.6 | **LOC:** 2773 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.602; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.7%)
- **Documentation Coverage:** 65.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_cred` **(Many-Argument Workhorses)** (Impact: 62.3)
  * `_build_ticket` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `edit_ticket` **(Many-Argument Workhorses)** (Impact: 51.7)
    * *Intent:* """ Edit a Kerberos ticket using the GUI """
  * `import_krb` **(Many-Argument Workhorses)** (Impact: 50.4)
    * *Intent:* """ Import the result of krb_[tgs/as]_req or a Ticket into the CCache. :param obj: a KRB_Ticket obje...
  * `show` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* """ Show the content of a CCache """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 166 instances
* *State Mutation (weighted view):* 602
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 270`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 76`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.602
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.021912
  * `Imports (Out-Degree: 12):` collections, datetime, enum, platform, prompt_toolkit, random, re, scapy.asn1.asn1...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scapy/volatile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.882)
- **Top Global Matches:** file_cluster_12: 6.882, file_cluster_5: 9.119, file_cluster_7: 9.266
- **Magnitude:** 1565.7 | **LOC:** 1425 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **12**; blast radius 18.68; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.7%), Complexity Load (formerly Cognitive Load) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 100.2)
  * `_fix` **(Compute Cores)** (Impact: 48.1)
    * *Intent:* # type: () -> str stack = [None] index = [] # Give up on typing this current = stack # type: Any i =...
  * `stack_fix` **(Compute Cores)** (Impact: 27.8)
    * *Intent:* # type: (List[Any], List[Any]) -> str r = "" mul = 1 for e in lst: if isinstance(e, list): if mul !=...
  * `__init__` **(Type Conversions)** (Impact: 20.4)
    * *Intent:* # type: (str) -> None super(RandIP6, self).__init__() self.tmpl = ip6template self.sp = [] # type: L...
  * `_fix` **(Stateful Encapsulated Methods)** (Impact: 19.7)
    * *Intent:* # type: () -> str nbm = self.multi ip = [] # type: List[str] for i, n in enumerate(self.sp): if n ==...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 814
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 302`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.68
  * `Betweenness (structural):` 0.001354 | `Closeness (structural):` 0.424593
  * `Imports (Out-Degree: 3):` copy, math, random, re, scapy.base_classes, scapy.compat, scapy.utils, string...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `scapy/modules/p0f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.405)
- **Top Global Matches:** file_cluster_6: 7.405, file_cluster_4: 11.577, file_cluster_8: 15.773
- **Magnitude:** 1515.6 | **LOC:** 961 | **CtrlFlow:** 40.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.551; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%)
- **Documentation Coverage:** 44.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `p0f_impersonate` **(Many-Argument Workhorses)** (Impact: 264.8)
  * `from_packet` **(Many-Argument Workhorses)** (Impact: 83.9)
    * *Intent:* """ Receives a TCP packet (assuming it's valid), and returns a TCP_Signature object """
  * `tcp_find_match` **(Many-Argument Workhorses)** (Impact: 77.8)
    * *Intent:* """ Finds the best match for the given signature and direction. If a match is found, returns a tuple...
  * `http_find_match` **(Many-Argument Workhorses)** (Impact: 43.2)
    * *Intent:* """ Finds the best match for the given signature and direction. If a match is found, returns a tuple...
  * `_parse_file` **(Stateful Encapsulated Methods)** (Impact: 31.8)
    * *Intent:* """ Parses p0f.fp file and stores the data with described structures. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 243 instances
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 251`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 288`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` random, re, scapy.compat, scapy.config, scapy.data, scapy.error, scapy.layers.http, scapy.layers.inet...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scapy/layers/ldap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_6: 5.885, file_cluster_4: 8.031, file_cluster_12: 15.87
- **Magnitude:** 1514.76 | **LOC:** 2506 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **31**; blast radius 0.705; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.9%)
- **Documentation Coverage:** 87.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bind` **(Many-Argument Workhorses)** (Impact: 172.4)
  * `search` **(Many-Argument Workhorses)** (Impact: 82.8)
  * `dclocator` **(Many-Argument Workhorses)** (Impact: 78.9)
  * `from_rfc2254_string` **(Compute Cores)** (Impact: 70.5)
    * *Intent:* """ Convert a RFC-2254 filter to LDAP_Filter """
  * `connect` **(Many-Argument Workhorses)** (Impact: 49.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 631
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 353`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 102`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.705
  * `Betweenness (structural):` 0.000478 | `Closeness (structural):` 0.028912
  * `Imports (Out-Degree: 23):` collections, re, scapy.ansmachine, scapy.arch, scapy.asn1.asn1, scapy.asn1.ber, scapy.asn1fields, scapy.asn1packet...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `scapy/layers/smbserver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.953)
- **Top Global Matches:** file_cluster_4: 5.953, file_cluster_15: 10.019, file_cluster_12: 10.281
- **Magnitude:** 1507.38 | **LOC:** 1893 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.613; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 74.8148% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_negotiate` **(Many-Argument Workhorses)** (Impact: 88.1)
  * `on_setup_andx_request` **(Many-Argument Workhorses)** (Impact: 56.9)
  * `send_query_info_response` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `lookup_file` **(Many-Argument Workhorses)** (Impact: 49.8)
    * *Intent:* """ Lookup the file and build it's SMB2_FILEID """
  * `send_create_file_response` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* """ Handle CreateFile request See [MS-SMB2] 3.3.5.9 () """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 741
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 217`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 311`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 69`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.613
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.002475
  * `Imports (Out-Degree: 16):` hashlib, pathlib, scapy.arch, scapy.automaton, scapy.config, scapy.consts, scapy.error, scapy.layers.dcerpc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scapy/layers/tls/cert.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.411)
- **Top Global Matches:** file_cluster_12: 6.411, file_cluster_15: 8.753, file_cluster_5: 9.08
- **Magnitude:** 1506.94 | **LOC:** 1923 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **20**; blast radius 1.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 69.0141% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `fill_and_store` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `sign` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `fill_and_store` **(Stateful Encapsulated Methods)** (Impact: 23.9)
  * `import_from_asn1pkt` **(Many-Argument Workhorses)** (Impact: 23.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 187 instances
* *State Mutation (weighted view):* 707
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 333`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 102`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 58`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.169
  * `Betweenness (structural):` 0.000608 | `Closeness (structural):` 0.162034
  * `Imports (Out-Degree: 9):` base64, cryptography.exceptions, cryptography.hazmat.backends, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.asymmetric.rsa, enum, os...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `scapy/layers/smb2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.521)
- **Top Global Matches:** file_cluster_4: 6.521, file_cluster_15: 7.461, file_cluster_16: 8.82
- **Magnitude:** 1489.16 | **LOC:** 4129 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 0.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.0%), Debt Markers (formerly Tech Debt) (75.1%)
- **Documentation Coverage:** 91.8129% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `guess_payload_class` **(Compute Cores)** (Impact: 64.0)
  * `out_pkt` **(Many-Argument Workhorses)** (Impact: 50.3)
    * *Intent:* """ Outgoing SMB packet :param pkt: the packet to send :param Compound: if True, will be stack to be...
  * `_calc_signature` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `recv` **(Compute Cores)** (Impact: 32.1)
    * *Intent:* # note: normal StreamSocket takes care of NBTSession / DirectTCP fragments. # this takes care of spl...
  * `computeSMBSessionKeys` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* # SMB crypto functions """ Compute the SigningKey and EncryptionKey (for SMB 3+) """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 374`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 114`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 424`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 31`
* *Architecture:* Public / Exported Surface `api: 188`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.802
  * `Betweenness (structural):` 0.000202 | `Closeness (structural):` 0.02313
  * `Imports (Out-Degree: 13):` collections, cryptography.hazmat.primitives, cryptography.hazmat.primitives.ciphers, cryptography.hazmat.primitives.ciphers.aead, functools, hashlib, os, scapy.automaton...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `scapy/layers/ntlm.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.971)
- **Top Global Matches:** file_cluster_4: 6.971, file_cluster_12: 7.11, file_cluster_15: 7.16
- **Magnitude:** 1485.46 | **LOC:** 2314 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **26**; blast radius 1.512; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%), Connectivity (formerly Api Exposure) (71.0%)
- **Documentation Coverage:** 74.8031% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GSS_Init_sec_context` **(Many-Argument Workhorses)** (Impact: 98.0)
  * `GSS_Accept_sec_context` **(Many-Argument Workhorses)** (Impact: 90.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 63.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `GSS_Passive` **(Many-Argument Workhorses)** (Impact: 30.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 666
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 302`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.512
  * `Betweenness (structural):` 0.001979 | `Closeness (structural):` 0.043368
  * `Imports (Out-Degree: 18):` copy, cryptography.hazmat.decrepit.ciphers, cryptography.hazmat.primitives.ciphers, enum, os, scapy.asn1.asn1, scapy.asn1.mib, scapy.asn1fields...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `scapy/layers/smbclient.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.194)
- **Top Global Matches:** file_cluster_4: 7.194, file_cluster_12: 7.958, file_cluster_15: 8.645
- **Magnitude:** 1484.06 | **LOC:** 1886 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.66; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%)
- **Documentation Coverage:** 44.7674% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 78.2)
  * `create_request` **(Many-Argument Workhorses)** (Impact: 63.9)
  * `receive_session_setup_response` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `receive_negotiate_response` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `send` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* """ Internal ObjectPipe function. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 196 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 649
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 257`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 56`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.66
  * `Betweenness (structural):` 0.000221 | `Closeness (structural):` 0.021684
  * `Imports (Out-Degree: 15):` io, os, pathlib, scapy.automaton, scapy.config, scapy.error, scapy.fields, scapy.layers.dcerpc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `scapy/contrib/automotive/uds.py` (PYTHON) | Magnitude: 4.13 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1051), Variable Declarations (core_var_decl: 272), snake_case Names (design_snake_case: 248), Structural Keywords (return/def/void/export) (structural_boundaries: 166)
- `scapy/contrib/rpl.py` (PYTHON) | Magnitude: 0.67 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 48), State Mutation (state_mutation: 34)
- `scapy/layers/tpm.py` (PYTHON) | Magnitude: 94.86 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 562), Variable Declarations (core_var_decl: 85), snake_case Names (design_snake_case: 77), Calls & Signatures With Arguments (args: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/unittests.yml` (YAML) | Magnitude: 34.68 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Function Declarations (func_start: 17), Imports & Includes (import: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `scapy/modules/nmap.py` (PYTHON) | Magnitude: 306.04 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), State Mutation (state_mutation: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 49)
- `scapy/layers/netflow.py` (PYTHON) | Magnitude: 571.76 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1444), Variable Declarations (core_var_decl: 410), snake_case Names (design_snake_case: 403), State Mutation (state_mutation: 126)
- `scapy/automaton.py` (PYTHON) | Magnitude: 1632.72 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1161), State Mutation (state_mutation: 373), Structural Keywords (return/def/void/export) (structural_boundaries: 351), Branches & Conditionals (branch: 224)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `scapy/contrib/automotive/xcp/utils.py` (PYTHON) | Magnitude: 0.98 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 42), State Mutation (state_mutation: 17), Public / Exported Surface (api: 15)
- `scapy/contrib/nrf_sniffer.py` (PYTHON) | Magnitude: 0.39 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `scapy/contrib/nlm.py` (PYTHON) | Magnitude: 0.82 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 64), State Mutation (state_mutation: 40)
- `scapy/layers/tls/crypto/md4.py` (PYTHON) | Magnitude: 0.99 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 22), Bitwise Operations (bitwise_ops: 19)
- `scapy/layers/smb.py` (PYTHON) | Magnitude: 365.08 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 896), Variable Declarations (core_var_decl: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 142), snake_case Names (design_snake_case: 121)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `scapy/layers/tls/crypto/prf.py` (PYTHON) | Magnitude: 3.91 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), State Mutation (state_mutation: 79), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `scapy/layers/radius.py` (PYTHON) | Magnitude: 646.34 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1132), Variable Declarations (core_var_decl: 222), State Mutation (state_mutation: 206), snake_case Names (design_snake_case: 177)
- `scapy/layers/ntlm.py` (PYTHON) | Magnitude: 1485.46 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1646), Variable Declarations (core_var_decl: 313), State Mutation (state_mutation: 302), Structural Keywords (return/def/void/export) (structural_boundaries: 255)
- `scapy/packet.py` (PYTHON) | Magnitude: 3173.72 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1826), State Mutation (state_mutation: 586), Variable Declarations (core_var_decl: 464), snake_case Names (design_snake_case: 451)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `scapy/contrib/automotive/autosar/secoc_pdu.py` (PYTHON) | Magnitude: 0.47 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16)
- `scapy/contrib/automotive/scanner/staged_test_case.py` (PYTHON) | Magnitude: 1.65 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 62), State Mutation (state_mutation: 32), Calls & Signatures With Arguments (args: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `scapy/contrib/automotive/xcp/scanner.py` (PYTHON) | Magnitude: 1.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 24)
- `scapy/contrib/automotive/scanner/graph.py` (PYTHON) | Magnitude: 1.28 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 23)
- `scapy/libs/test_pyx.py` (PYTHON) | Magnitude: 13.0 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 6), State Mutation (state_mutation: 5)
- `scapy/cbor/cbor.py` (PYTHON) | Magnitude: 381.96 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), Structural Keywords (return/def/void/export) (structural_boundaries: 112), State Mutation (state_mutation: 78), Variable Declarations (core_var_decl: 70)
- `scapy/route6.py` (PYTHON) | Magnitude: 368.1 | Delta: **0.2** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 183), State Mutation (state_mutation: 74), Variable Declarations (core_var_decl: 59), snake_case Names (design_snake_case: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `scapy/layers/quic.py` (PYTHON) | Magnitude: 150.5 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 38), State Mutation (state_mutation: 31)
- `scapy/contrib/mpls.py` (PYTHON) | Magnitude: 0.43 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `scapy/layers/msrpce/rpcclient.py` -> Churn: **100.0%** | Cog Load: 65.1817% | Debt: 0.0%
- `scapy/layers/dcerpc.py` -> Churn: **95.27%** | Cog Load: 69.3988% | Debt: 79.4435%
- `scapy/layers/windows/registry.py` -> Churn: **90.28%** | Cog Load: 31.536% | Debt: 67.0461%
- `scapy/layers/smbclient.py` -> Churn: **87.86%** | Cog Load: 52.3177% | Debt: 9.5855%
- `scapy/layers/kerberos.py` -> Churn: **84.38%** | Cog Load: 77.3788% | Debt: 20.356%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `scapy/utils.py` -> **Gabriel** (100.0% isolated ownership) | Magnitude: 3908.48
- `scapy/sendrecv.py` -> **schaap** (100.0% isolated ownership) | Magnitude: 1651.96
- `scapy/layers/tls/cert.py` -> **Gabriel** (100.0% isolated ownership) | Magnitude: 1506.94
- `scapy/layers/ipsec.py` -> **Gabriel** (100.0% isolated ownership) | Magnitude: 1183.18
- `scapy/layers/http.py` -> **Gabriel** (100.0% isolated ownership) | Magnitude: 1177.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `scapy/utils.py` -> **Severity: 7.334** (Bridge: 0.0733 * Flux: 100.0%)
- `scapy/layers/tls/session.py` -> **Severity: 5.86** (Bridge: 0.0586 * Flux: 100.0%)
- `scapy/config.py` -> **Severity: 5.31** (Bridge: 0.0531 * Flux: 100.0%)
- `scapy/packet.py` -> **Severity: 3.408** (Bridge: 0.0341 * Flux: 100.0%)
- `scapy/layers/tls/record.py` -> **Severity: 2.863** (Bridge: 0.0286 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `scapy/packet.py` -> **Severity: 54.364** (Embedded: 0.6405 * Error Risk: 84.8758%)
- `scapy/config.py` -> **Severity: 42.387** (Embedded: 0.5677 * Error Risk: 74.6604%)
- `scapy/fields.py` -> **Severity: 41.278** (Embedded: 0.5372 * Error Risk: 76.8379%)
- `scapy/utils.py` -> **Severity: 39.125** (Embedded: 0.4743 * Error Risk: 82.4895%)
- `scapy/error.py` -> **Severity: 38.963** (Embedded: 0.5241 * Error Risk: 74.3483%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `scapy/packet.py` -> **Severity: 9988.548** (Blast Radius: 100.532 * Doc Risk: 99.3569%)
- `scapy/config.py` -> **Severity: 8104.021** (Blast Radius: 84.348 * Doc Risk: 96.0784%)
- `scapy/compat.py` -> **Severity: 6591.0** (Blast Radius: 65.91 * Doc Risk: 100.0%)
- `scapy/error.py` -> **Severity: 5873.3** (Blast Radius: 58.733 * Doc Risk: 100.0%)
- `scapy/utils.py` -> **Severity: 4165.025** (Blast Radius: 44.198 * Doc Risk: 94.2356%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 401 literal sites + 2 sites through wrappers = 403
- **`panics_and_aborts`:** 1408 literal sites + 25 sites through wrappers = 1433

- `atol` (function, panics_and_aborts, primitive): 13 call sites in 7 files -- `scapy/utils.py`
- `_get_hash` (function, panics_and_aborts, primitive): 12 call sites in 3 files -- `scapy/layers/tls/crypto/pkcs1.py`
- `run_scan` (function, debug_prints, primitive): 1 call sites in 1 files -- `scapy/tools/automotive/obdscanner.py`
- `usage` (function, debug_prints, primitive): 1 call sites in 1 files -- `scapy/tools/check_asdis.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 24624 call pairs -- scoped 48.3%, unique 0.0%, ambiguous 13.2%, external 38.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 24614 | 48.3% | 0.0% | 13.2% | 38.4% |
| shell | 10 | 10.0% | 0.0% | 0.0% | 90.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 303 source files by call graph, 0 headers by include count, 102 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `scapy/fields.py` | 202 (+4 possible) | 44 | 30 |
| `scapy/packet.py` | 196 (+12 possible) | 348 | 92 |
| `scapy/compat.py` | 132 | 458 | 417 |
| `scapy/sendrecv.py` | 93 (+5 possible) | 271 | 261 |
| `scapy/utils.py` | 72 (+12 possible) | 143 | 126 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| cryptography | 27 | 83 | 0 |
| prompt_toolkit | 5 | 8 | 0 |
| pyx | 4 | 4 | 0 |
| IPython | 3 | 3 | 0 |
| intelhex | 2 | 2 | 0 |
| matplotlib | 2 | 4 | 0 |
| pyannotate_runtime | 2 | 2 | 0 |
| __builtin__ | 1 | 1 | 0 |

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
