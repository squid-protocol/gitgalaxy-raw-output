# ARCHITECTURAL_BRIEF: impacket
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/fortra/impacket.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 329 analyzed artifact(s), 120893 LOC.
- **Load-bearing artifact:** `impacket/__init__.py` -- 104 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ChangeLog.md` -- pulls in 66 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `impacket/smbserver.py` at magnitude 7350.18 (structural weight, not risk).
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
| Total Artifacts | 351 |
| Analyzed Artifacts (Scanned) | 329 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 120893 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 93.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.425 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2808 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3412 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 23 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 317 | 120772 | 96.4% |
| MARKDOWN | 5 | 0 | 1.5% |
| YAML | 3 | 109 | 0.9% |
| PLAINTEXT | 3 | 0 | 0.9% |
| DOCKERFILE | 1 | 12 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 329 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 38%, Large Core Modules (3) 27%, Data / Markup / Trivial 7%, Large Core Modules (2) 6%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 321 | 97.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 2.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.py`: 2x Excluded (Saturation: Line 23 exceeds 500 chars), 1x Excluded (Saturation: Line 92 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 80 LOC)
- `no_extension`: 6x Excluded (Binary Format Detected), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.template`: 1x Excluded (Unsupported Extension: '.template')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.9 | 50.4 | 61.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.0 | 65.4 | 71.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 27.8 | 11.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 31.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 36.2 | 1.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 86.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1866 | 204 | 17 | `impacket/dot11.py` |
| cleanup | 484 | 121 | 4 | `tests/SMB_RPC/test_smbserver.py` |
| guards | 4397 | 208 | 38 | `impacket/examples/secretsdump.py` |
| danger | 2664 | 205 | 25 | `impacket/examples/secretsdump.py` |
| concurrency | 86 | 43 | 1 | `examples/goldenPac.py` |
| connectivity | 10176 | 293 | 74 | `impacket/dcerpc/v5/tsts.py` |
| io | 589 | 124 | 5 | `impacket/smbserver.py` |
| crypto | 59 | 38 | 1 | `impacket/examples/ntlmrelayx/attacks/httpattacks/adcsattack.py` |
| ipc | 67 | 13 | 0 | `impacket/examples/ntlmrelayx/servers/socksserver.py` |
| time | 204 | 46 | 2 | `impacket/tds.py` |
| serialization | 12 | 8 | 0 | `examples/dacledit.py` |
| regex | 64 | 20 | 0 | `impacket/ldap/ldap.py` |
| events | 2110 | 144 | 19 | `impacket/examples/secretsdump.py` |
| tests | 2955 | 79 | 36 | `tests/dot11/test_RadioTap.py` |
| docs | 432 | 74 | 3 | `impacket/smbconnection.py` |
| debt | 1940 | 174 | 16 | `impacket/dpapi.py` |
| mutation | 76464 | 306 | 593 | `impacket/smbserver.py` |
| dead_code | 1566 | 173 | 13 | `tests/dcerpc/test_samr.py` |
| credential | 3 | 3 | 0 | `examples/GetADUsers.py` |
| threat | 893 | 61 | 2 | `impacket/dcerpc/v5/epm.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `impacket/smbserver.py` (Hits: 35)
- `examples/dpapi.py` (Hits: 26)
- `impacket/examples/smbclient.py` (Hits: 25)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`impacket/__init__.py`) — 104 inbound connections
2. **rpcrt.py** (`impacket/dcerpc/v5/rpcrt.py`) — 76 inbound connections
3. **structure.py** (`impacket/structure.py`) — 75 inbound connections
4. **dtypes.py** (`impacket/dcerpc/v5/dtypes.py`) — 70 inbound connections
5. **version.py** (`impacket/version.py`) — 67 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ChangeLog.md** (`ChangeLog.md`) — 66 outbound dependencies
2. **goldenPac.py** (`examples/goldenPac.py`) — 43 outbound dependencies
3. **secretsdump.py** (`impacket/examples/secretsdump.py`) — 43 outbound dependencies
4. **raiseChild.py** (`examples/raiseChild.py`) — 41 outbound dependencies
5. **smbserver.py** (`impacket/smbserver.py`) — 35 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__decryptHash` **(Many-Argument Workhorses)** (@ `impacket/examples/secretsdump.py`) -> Impact: **192.9** | LOC: 236
- `run` **(Compute Cores)** (@ `examples/dpapi.py`) -> Impact: **189.3** | LOC: 449
- `parseRow` **(Many-Argument Workhorses)** (@ `impacket/tds.py`) -> Impact: **184.0** | LOC: 320
  * *Intent:* # TODO: This REALLY needs to be improved. Right now we don't support correctly all the data types # help would be appreciated ;) if len(token) == 1: r...
- `getKerberosTGT` **(Many-Argument Workhorses)** (@ `impacket/krb5/kerberosv5.py`) -> Impact: **176.1** | LOC: 271
  * *Intent:* # Convert to binary form, just in case we're receiving strings if isinstance(lmhash, str): try: lmhash = unhexlify(lmhash) except TypeError: pass if i...
- `kerberosLogin` **(Many-Argument Workhorses)** (@ `impacket/tds.py`) -> Impact: **165.2** | LOC: 275
- `doS4U` **(Many-Argument Workhorses)** (@ `examples/getST.py`) -> Impact: **149.8** | LOC: 415
- `smbComNtCreateAndX` **(Many-Argument Workhorses)** (@ `impacket/smbserver.py`) -> Impact: **134.2** | LOC: 179
  * *Intent:* # TODO: Fully implement this connData = smbServer.getConnectionData(connId) respSMBCommand = smb.SMBCommand(smb.SMB.SMB_COM_NT_CREATE_ANDX) respParame...
- `dump` **(Many-Argument Workhorses)** (@ `impacket/examples/secretsdump.py`) -> Impact: **131.8** | LOC: 316
- `customizeTicket` **(Many-Argument Workhorses)** (@ `examples/ticketer.py`) -> Impact: **131.6** | LOC: 271
- `_parseValue` **(Many-Argument Workhorses)** (@ `impacket/tds.py`) -> Impact: **120.5** | LOC: 264
  * *Intent:* """ Parse the value based on the base type following MS-TDS 2.2.5.5.4. Args: baseType: The SQL Server base type identifier (VARIANT_BASETYPE) data: Th...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `impacket` | 40 | 34611.22 | 61.39% | 30.68% |
| `impacket/dcerpc/v5` | 36 | 23717.98 | 64.5% | 35.34% |
| `examples` | 68 | 23477.76 | 69.0% | 0.0% |
| `impacket/examples` | 11 | 9914.88 | 62.47% | 0.0% |
| `tests/dcerpc` | 22 | 8231.72 | 31.5% | 0.0% |
| `impacket/dcerpc/v5/dcom` | 6 | 5087.24 | 67.67% | 34.94% |
| `impacket/krb5` | 11 | 4523.72 | 53.81% | 8.81% |
| `impacket/examples/ntlmrelayx/servers` | 11 | 4397.96 | 72.66% | 0.0% |
| `impacket/examples/ntlmrelayx/clients` | 10 | 2173.76 | 72.05% | 0.0% |
| `tests/SMB_RPC` | 11 | 2004.74 | 28.42% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `impacket/IP6.py` -> **100.0%** Exposure
- `impacket/ImpactDecoder.py` -> **100.0%** Exposure
- `impacket/NDP.py` -> **99.9582%** Exposure
- `impacket/helper.py` -> **99.939%** Exposure
- `impacket/dot11.py` -> **99.688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `impacket/Dot11Crypto.py` -> **100.0%** Exposure
- `impacket/ICMP6.py` -> **100.0%** Exposure
- `impacket/IP6.py` -> **100.0%** Exposure
- `impacket/IP6_Address.py` -> **100.0%** Exposure
- `impacket/IP6_Extension_Headers.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/dcerpc/test_samr.py` -> **91** Orphaned Functions | **0** Duplicates
- `tests/dcerpc/test_srvs.py` -> **69** Orphaned Functions | **0** Duplicates
- `impacket/dcerpc/v5/dcom/comev.py` -> **64** Orphaned Functions | **0** Duplicates
- `tests/dcerpc/test_nrpc.py` -> **59** Orphaned Functions | **0** Duplicates
- `impacket/examples/os_ident.py` -> **8** Orphaned Functions | **46** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2811` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `impacket/smbserver.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.759)
- **Top Global Matches:** file_cluster_4: 6.759, file_cluster_6: 8.262, file_cluster_12: 13.22
- **Magnitude:** 7350.18 | **LOC:** 5408 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **35**; blast radius 3.808; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Complexity Load (formerly Cognitive Load) (89.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smbComNtCreateAndX` **(Many-Argument Workhorses)** (Impact: 134.2)
    * *Intent:* # TODO: Fully implement this connData = smbServer.getConnectionData(connId) respSMBCommand = smb.SMB...
  * `findFirst2` **(Many-Argument Workhorses)** (Impact: 117.6)
    * *Intent:* # TODO: Depending on the level, this could be done much simpler # Let's choose the right encoding de...
  * `smb2Create` **(Many-Argument Workhorses)** (Impact: 112.1)
  * `processRequest` **(Many-Argument Workhorses)** (Impact: 96.1)
    * *Intent:* # print "%s" % packet['Signature'].encode('hex') # TODO: Process batched commands. isSMB2 = False SM...
  * `smbComSessionSetupAndX` **(Many-Argument Workhorses)** (Impact: 88.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1294 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 4648
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 796`, Structural Keywords (return/def/void/export) `structural_boundaries: 449`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 2060`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 39`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 160`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.808
  * `Betweenness (structural):` 0.002518 | `Closeness (structural):` 0.041159
  * `Imports (Out-Degree: 17):` binascii, calendar, datetime, errno, fnmatch, hashlib, hmac, impacket...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `impacket/examples/secretsdump.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.791)
- **Top Global Matches:** file_cluster_4: 7.791, file_cluster_12: 8.402, file_cluster_16: 10.071
- **Magnitude:** 4014.84 | **LOC:** 3722 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **43**; blast radius 3.031; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.8%), Complexity Load (formerly Cognitive Load) (89.9%), Guard Balance (formerly Safety Score) (84.5%), Connectivity (formerly Api Exposure) (32.8%)
- **Documentation Coverage:** 98.5222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__decryptHash` **(Many-Argument Workhorses)** (Impact: 192.9)
  * `dump` **(Many-Argument Workhorses)** (Impact: 131.8)
  * `__decryptSupplementalInfo` **(Many-Argument Workhorses)** (Impact: 84.2)
    * *Intent:* # This is based on [MS-SAMR] 2.2.10 Supplemental Credentials Structures haveInfo = False LOG.debug('...
  * `__printSecret` **(Many-Argument Workhorses)** (Impact: 83.0)
    * *Intent:* # Based on [MS-LSAD] section 3.1.1.4 # First off, let's discard NULL secrets. if len(secretItem) == ...
  * `dump` **(Many-Argument Workhorses)** (Impact: 68.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 641 instances
* *State Mutation (weighted view):* 2435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 534`, Structural Keywords (return/def/void/export) `structural_boundaries: 457`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 1153`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 111`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.031
  * `Betweenness (structural):` 0.002372 | `Closeness (structural):` 0.028625
  * `Imports (Out-Degree: 28):` Cryptodome.Cipher, Cryptodome.Hash, __future__, binascii, codecs, collections, datetime, hashlib...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `impacket/smb.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.398)
- **Top Global Matches:** file_cluster_16: 6.398, file_cluster_15: 6.404, file_cluster_12: 8.102
- **Magnitude:** 3847.34 | **LOC:** 4666 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **20**; blast radius 5.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.3%)
- **Documentation Coverage:** 92.233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kerberos_login` **(Stateful Encapsulated Methods)** (Impact: 61.2)
    * *Intent:* # Importing down here so pyasn1 is not required if kerberos is not used. from impacket.krb5.asn1 imp...
  * `login_extended` **(Stateful Encapsulated Methods)** (Impact: 61.0)
    * *Intent:* # login feature does not support unicode # disable it if enabled flags2 = self.__flags2 if flags2 & ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 55.0)
  * `list_path` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `read_andx` **(Many-Argument Workhorses)** (Impact: 42.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 449 instances
* *State Mutation (weighted view):* 2339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 521`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 144`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1441`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 289`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.116
  * `Betweenness (structural):` 0.000964 | `Closeness (structural):` 0.19811
  * `Imports (Out-Degree: 10):` __future__, binascii, contextlib, ctypes, datetime, hashlib, impacket, impacket.krb5...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/dcom/wmi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.877)
- **Top Global Matches:** file_cluster_4: 5.877, file_cluster_15: 8.045, file_cluster_16: 8.407
- **Magnitude:** 3064.78 | **LOC:** 3491 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 2.185; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.1%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `marshalMe` **(Many-Argument Workhorses)** (Impact: 84.5)
  * `createMethods` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `printClass` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `innerMethod` **(Many-Argument Workhorses)** (Impact: 54.4)
  * `getValue` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* # Let's get the default Values pType = cimType & (~(CIM_ARRAY_FLAG|Inherited)) cimType = cimType & (...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1997
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 248`, Structural Keywords (return/def/void/export) `structural_boundaries: 421`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 193`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1221`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 257`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.185
  * `Betweenness (structural):` 0.000246 | `Closeness (structural):` 0.028223
  * `Imports (Out-Degree: 9):` __future__, collections, collections.abc, copy, functools, impacket, impacket.dcerpc.v5.dcom.oaut, impacket.dcerpc.v5.dcomrt...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `impacket/smb3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.177)
- **Top Global Matches:** file_cluster_4: 5.177, file_cluster_12: 9.176, file_cluster_15: 9.46
- **Magnitude:** 2705.0 | **LOC:** 2104 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **28**; blast radius 4.644; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.9%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kerberosLogin` **(Many-Argument Workhorses)** (Impact: 113.0)
    * *Intent:* # If TGT or TGS are specified, they are in the form of: # TGS['KDC_REP'] = the response from the ser...
  * `login` **(Many-Argument Workhorses)** (Impact: 97.5)
    * *Intent:* # If we have hashes, normalize them if lmhash != '' or nthash != '': if len(lmhash) % 2: lmhash = '0...
  * `create` **(Many-Argument Workhorses)** (Impact: 77.1)
  * `negotiateSession` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* # Let's store some data for later use self._Connection['ClientSecurityMode'] = SMB2_NEGOTIATE_SIGNIN...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 52.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 446 instances
* *State Mutation (weighted view):* 1644
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 752`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 34`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 76`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.644
  * `Betweenness (structural):` 0.001251 | `Closeness (structural):` 0.166634
  * `Imports (Out-Degree: 14):` Cryptodome.Cipher, Cryptodome.Hash, __future__, binascii, contextlib, copy, datetime, hashlib...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `impacket/tds.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.333)
- **Top Global Matches:** file_cluster_4: 6.333, file_cluster_6: 7.583, file_cluster_12: 13.651
- **Magnitude:** 2455.58 | **LOC:** 2318 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **25**; blast radius 2.642; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.9%), Guard Balance (formerly Safety Score) (86.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseRow` **(Many-Argument Workhorses)** (Impact: 184.0)
    * *Intent:* # TODO: This REALLY needs to be improved. Right now we don't support correctly all the data types # ...
  * `kerberosLogin` **(Many-Argument Workhorses)** (Impact: 165.2)
  * `_parseValue` **(Many-Argument Workhorses)** (Impact: 120.5)
    * *Intent:* """ Parse the value based on the base type following MS-TDS 2.2.5.5.4. Args: baseType: The SQL Serve...
  * `login` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `parseReply` **(Many-Argument Workhorses)** (Impact: 37.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 409 instances
* *State Mutation (weighted view):* 1520
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 702`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 57`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.642
  * `Betweenness (structural):` 0.001122 | `Closeness (structural):` 0.018996
  * `Imports (Out-Degree: 12):` __future__, binascii, datetime, decimal, hashlib, impacket, impacket.krb5, impacket.krb5.asn1...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `impacket/ImpactPacket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.077)
- **Top Global Matches:** file_cluster_15: 6.077, file_cluster_16: 7.248, file_cluster_12: 7.323
- **Magnitude:** 2323.0 | **LOC:** 2151 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **8**; blast radius 33.958; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 95.3642% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 30.0)
  * `fragment_by_list` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `list_as_hex` **(Compute Cores)** (Impact: 18.7)
  * `get_packet` **(Compute Cores)** (Impact: 17.4)
    * *Intent:* # set protocol if self.get_ip_p() == 0 and self.child(): self.set_ip_p(self.child().protocol) # set ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 274 instances
* *State Mutation (weighted view):* 981
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 576`, Calls & Signatures With Arguments `args: 326`, Function Declarations `func_start: 321`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 433`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 300`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.958
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.125215
  * `Imports (Out-Degree: 0):` __future__, array, binascii, functools, socket, string, struct, sys
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/rpcrt.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.894)
- **Top Global Matches:** file_cluster_4: 6.894, file_cluster_16: 7.307, file_cluster_15: 7.586
- **Magnitude:** 2148.28 | **LOC:** 2268 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **76** in-repo importer(s); it depends on **13**; blast radius 21.065; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.6%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bind` **(Stateful Encapsulated Methods)** (Impact: 107.5)
  * `recv` **(Compute Cores)** (Impact: 44.0)
  * `_transport_send` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `send` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `request` **(Many-Argument Workhorses)** (Impact: 21.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 290 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 1500
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 920`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.065
  * `Betweenness (structural):` 0.014363 | `Closeness (structural):` 0.290389
  * `Imports (Out-Degree: 9):` Cryptodome.Cipher, binascii, impacket, impacket.dcerpc.v5, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.ndr, impacket.krb5, impacket.structure...
  * `Imported By (In-Degree: 76):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/ndr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_4: 6.906, file_cluster_12: 9.823, file_cluster_15: 11.518
- **Magnitude:** 2122.38 | **LOC:** 1721 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **8**; blast radius 24.669; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Complexity Load (formerly Cognitive Load) (76.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pack` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* # array specifier two = fieldTypeOrClass.split('*') if len(two) == 2: answer = b'' if self.isNDR(sel...
  * `unpack` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* # array specifier two = fieldTypeOrClass.split('*') answer = [] soFarItems = 0 offset0 = offset if l...
  * `fromString` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 33.0)
    * *Intent:* #ret = NDR.__init__(self,None, isNDR64=isNDR64) self.topLevel = topLevel self._isNDR64 = isNDR64 sel...
  * `getData` **(Many-Argument Workhorses)** (Impact: 32.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 352 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 326`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 445`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.669
  * `Betweenness (structural):` 0.000634 | `Closeness (structural):` 0.251837
  * `Imports (Out-Degree: 3):` __future__, impacket, impacket.dcerpc.v5.enum, impacket.uuid, inspect, random, six, struct
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `impacket/dot11.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.016)
- **Top Global Matches:** file_cluster_15: 6.016, file_cluster_12: 7.36, file_cluster_16: 7.415
- **Magnitude:** 2078.78 | **LOC:** 3093 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **4**; blast radius 13.869; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (77.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set_field_values` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `_set_element` **(Stateful Encapsulated Methods)** (Impact: 17.0)
  * `delete_element` **(Compute Cores)** (Impact: 11.0)
  * `_find_element` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `__get_field_position` **(Stateful Encapsulated Methods)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 611`, Calls & Signatures With Arguments `args: 333`, Function Declarations `func_start: 332`, Class / Struct Declarations `class_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 628`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 49`
* *Architecture:* Public / Exported Surface `api: 346`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.869
  * `Betweenness (structural):` 0.000382 | `Closeness (structural):` 0.079024
  * `Imports (Out-Degree: 2):` binascii, impacket.Dot11Crypto, impacket.ImpactPacket, struct
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/tsts.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.542)
- **Top Global Matches:** file_cluster_15: 5.542, file_cluster_16: 7.465, file_cluster_12: 8.079
- **Magnitude:** 1988.06 | **LOC:** 3847 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hRpcWinStationGetAllProcesses` **(Compute Cores)** (Impact: 21.5)
    * *Intent:* # 3.7.4.1.22 RpcWinStationGetAllProcesses (Opnum 43) # i'm giving up constructing legitimate structu...
  * `__getitem__` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `known_sid` **(Type Conversions)** (Impact: 11.4)
  * `hRpcShowMessageBox` **(Many-Argument Workhorses)** (Impact: 9.1)
    * *Intent:* # 3.3.4.1.10 RpcShowMessageBox (Opnum 9)
  * `__getitem__` **(Compute Cores)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 1169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 604`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 353`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 993`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 430`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.004065
  * `Imports (Out-Degree: 7):` datetime, impacket, impacket.dcerpc.v5, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.enum, impacket.dcerpc.v5.ndr, impacket.dcerpc.v5.rpcrt, impacket.uuid...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/dcerpc/test_samr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.959)
- **Top Global Matches:** file_cluster_15: 5.959, file_cluster_12: 7.481, file_cluster_2: 7.648
- **Magnitude:** 1820.0 | **LOC:** 2393 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.251; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (26.8%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_SamrQueryInformationUser2_SamrSetInformationUser2` **(I/O & Config Routines)** (Impact: 9.2)
  * `test_hSamrQueryInformationUser2_hSamrSetInformationUser2` **(I/O & Config Routines)** (Impact: 9.2)
  * `test_SamrUnicodeChangePasswordUser2` **(I/O & Config Routines)** (Impact: 7.9)
  * `test_SamrAddMemberToGroup_SamrRemoveMemberFromGroup` **(Defensive Guards)** (Impact: 7.5)
  * `test_SamrQueryInformationAlias_SamrSetInformationAlias` **(I/O & Config Routines)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 1369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 1167`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Test Assertions `test: 119`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.251
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Cryptodome.Cipher, impacket, impacket.dcerpc.v5, impacket.dcerpc.v5.ndr, pytest, random, six, string...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `impacket/examples/os_ident.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.889)
- **Top Global Matches:** file_cluster_15: 6.889, file_cluster_4: 6.986, file_cluster_12: 7.532
- **Magnitude:** 1788.18 | **LOC:** 2185 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.251; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (92.2%), Guard Balance (formerly Safety Score) (73.0%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process` **(Compute Cores)** (Impact: 41.6)
    * *Intent:* # R, DFI, T*, TG*, TOSI, CD, SI, DLI* if self.icmp_num_responses != 2: self.add_result("R","N") retu...
  * `calc_ti` **(Compute Cores)** (Impact: 40.2)
  * `process` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `process` **(Compute Cores)** (Impact: 37.5)
  * `process` **(Compute Cores)** (Impact: 30.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 195 instances
* *State Mutation (weighted view):* 719
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 400`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 169`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 329`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 46`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 167`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.251
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` array, impacket, impacket.ImpactDecoder, impacket.ImpactPacket, math, pcapy, six.moves, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `impacket/dcerpc/v5/dcomrt.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.682)
- **Top Global Matches:** file_cluster_4: 6.682, file_cluster_12: 7.584, file_cluster_16: 8.425
- **Magnitude:** 1661.98 | **LOC:** 1959 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **10**; blast radius 3.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.3%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `RemoteCreateInstance` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* # Only supports one interface at a time self.__portmap.bind(IID_IRemoteSCMActivator) ORPCthis = ORPC...
  * `RemoteGetClassObject` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* # iid should be IID_IClassFactory self.__portmap.bind(IID_IRemoteSCMActivator) ORPCthis = ORPCTHIS()...
  * `RemoteActivation` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* # 3.1.2.5.2.3.1 IActivation:: RemoteActivation (Opnum 0) # Only supports one interface at a time sel...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 202 instances
* *State Mutation (weighted view):* 1046
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 107`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 642`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 157`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.314
  * `Betweenness (structural):` 0.000688 | `Closeness (structural):` 0.049797
  * `Imports (Out-Degree: 6):` __future__, impacket, impacket.dcerpc.v5, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.ndr, impacket.dcerpc.v5.rpcrt, impacket.uuid, socket...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `examples/ntfs-read.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.347)
- **Top Global Matches:** file_cluster_12: 6.347, file_cluster_15: 7.319, file_cluster_16: 7.839
- **Magnitude:** 1618.74 | **LOC:** 1458 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.331; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (84.0%), Complexity Load (formerly Cognitive Load) (83.5%), Connectivity (formerly Api Exposure) (64.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.0%)
- **Documentation Coverage:** 94.4134% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `searchAttribute` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `findFirst` **(Compute Cores)** (Impact: 31.1)
    * *Intent:* # Searches for a file and returns an Index Entry. None if not found def getFileName(entry): if len(e...
  * `findFirstSubNode` **(Compute Cores)** (Impact: 29.4)
  * `complete_get` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* # include means # 1 just files # 2 just directories items = [] if include == 1: mask = 0 else: mask ...
  * `do_cat` **(Many-Argument Workhorses)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 240 instances
* *State Mutation (weighted view):* 899
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 419`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 109`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.331
  * `Betweenness (structural):` 3.8e-05 | `Closeness (structural):` 0.006098
  * `Imports (Out-Degree: 3):` __future__, argparse, cmd, datetime, impacket, impacket.examples, impacket.structure, logging...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/samr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.047)
- **Top Global Matches:** file_cluster_15: 5.047, file_cluster_2: 7.439, file_cluster_16: 7.513
- **Magnitude:** 1601.84 | **LOC:** 3004 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **14**; blast radius 4.41; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.4%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hSamrChangePasswordUser` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `hSamrUnicodeChangePasswordUser2` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `hSamrCreateUser2InDomain` **(Defensive Guards)** (Impact: 13.1)
  * `hSamrSetNTInternal1` **(Many-Argument Workhorses)** (Impact: 8.0)
  * `dump` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 978
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 468`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 283`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 890`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 353`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.41
  * `Betweenness (structural):` 0.000969 | `Closeness (structural):` 0.163577
  * `Imports (Out-Degree: 9):` Cryptodome.Cipher, __future__, binascii, hashlib, impacket, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.enum, impacket.dcerpc.v5.ndr...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/nrpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.371)
- **Top Global Matches:** file_cluster_15: 5.371, file_cluster_16: 7.758, file_cluster_2: 7.807
- **Magnitude:** 1464.24 | **LOC:** 2918 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **15**; blast radius 4.24; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (94.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSSPType1` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `SIGN` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `hNetrLogonGetDomainInfo` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `SEAL` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `UNSEAL` **(Many-Argument Workhorses)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 255`
* *Risk/State:* State Mutation `state_mutation: 664`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 304`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.24
  * `Betweenness (structural):` 0.003629 | `Closeness (structural):` 0.195933
  * `Imports (Out-Degree: 11):` Cryptodome.Cipher, hashlib, hmac, impacket, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.enum, impacket.dcerpc.v5.lsad, impacket.dcerpc.v5.ndr...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/srvs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.707)
- **Top Global Matches:** file_cluster_15: 4.707, file_cluster_2: 6.982, file_cluster_11: 7.394
- **Magnitude:** 1435.36 | **LOC:** 3305 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 2.917; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.7%), Complexity Load (formerly Cognitive Load) (69.1%), Guard Balance (formerly Safety Score) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__setitem__` **(Defensive Guards)** (Impact: 6.5)
  * `dump` **(Compute Cores)** (Impact: 6.3)
  * `hNetrShareEnum` **(Many-Argument Workhorses)** (Impact: 5.5)
    * *Intent:* # serverName example: "\\\\1.2.3.4\x00" if serverName[-1] != '\x00': serverName += '\x00' # final NU...
  * `__getitem__` **(Compute Cores)** (Impact: 5.4)
  * `__str__` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 857
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 468`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 373`
* *Risk/State:* State Mutation `state_mutation: 831`
* *Architecture:* Public / Exported Surface `api: 413`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.917
  * `Betweenness (structural):` 0.000837 | `Closeness (structural):` 0.166946
  * `Imports (Out-Degree: 5):` __future__, impacket, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.ndr, impacket.dcerpc.v5.rpcrt, impacket.uuid, sys
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `impacket/examples/regsecrets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.376)
- **Top Global Matches:** file_cluster_12: 8.376, file_cluster_4: 9.027, file_cluster_7: 10.54
- **Magnitude:** 1387.38 | **LOC:** 1111 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **21**; blast radius 2.016; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (87.8%), Complexity Load (formerly Cognitive Load) (70.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.8%), Connectivity (formerly Api Exposure) (14.5%)
- **Documentation Coverage:** 97.0149% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__printSecret` **(Many-Argument Workhorses)** (Impact: 84.0)
    * *Intent:* # Based on [MS-LSAD] section 3.1.1.4 # First off, let's discard NULL secrets. if len(secretItem) == ...
  * `dump` **(Compute Cores)** (Impact: 39.9)
  * `__extract_local_history` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `__parse_lp_data` **(Stateful Encapsulated Methods)** (Impact: 23.2)
  * `dumpCachedHashes` **(Compute Cores)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 859
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 183`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 367`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 26`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.016
  * `Betweenness (structural):` 0.000399 | `Closeness (structural):` 0.01626
  * `Imports (Out-Degree: 12):` binascii, codecs, datetime, hashlib, impacket, impacket.crypto, impacket.dcerpc.v5, impacket.ese...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `examples/ticketer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.019)
- **Top Global Matches:** file_cluster_6: 6.019, file_cluster_4: 12.149, file_cluster_8: 13.191
- **Magnitude:** 1384.48 | **LOC:** 1238 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 1.268; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (90.7%), Complexity Load (formerly Cognitive Load) (90.1%), Connectivity (formerly Api Exposure) (28.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `customizeTicket` **(Many-Argument Workhorses)** (Impact: 131.6)
  * `signEncryptTicket` **(Many-Argument Workhorses)** (Impact: 81.8)
  * `createBasicTicket` **(Compute Cores)** (Impact: 60.4)
  * `createBasicPac` **(Compute Cores)** (Impact: 14.0)
  * `getKerberosS4U2SelfU2U` **(I/O & Config Routines)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 995
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 503`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 17`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.268
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.003049
  * `Imports (Out-Degree: 15):` __future__, argparse, binascii, calendar, datetime, getpass, impacket, impacket.dcerpc.v5.dtypes...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `impacket/examples/ntlmrelayx/attacks/ldapattack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.671)
- **Top Global Matches:** file_cluster_8: 8.671, file_cluster_6: 8.898, file_cluster_4: 17.021
- **Magnitude:** 1267.86 | **LOC:** 1202 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 1.251; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (69.3%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 89.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkSecurityDescriptors` **(Many-Argument Workhorses)** (Impact: 104.9)
  * `run` **(Compute Cores)** (Impact: 90.7)
    * *Intent:* #self.client.search('dc=vulnerable,dc=contoso,dc=com', '(objectclass=person)') #print self.client.en...
  * `dumpADCS` **(Compute Cores)** (Impact: 44.6)
  * `addDnsRecord` **(Many-Argument Workhorses)** (Impact: 44.4)
    * *Intent:* # https://github.com/Kevin-Robertson/Powermad/blob/master/Powermad.ps1 def new_dns_namearray(data): ...
  * `delegateAttack` **(Many-Argument Workhorses)** (Impact: 42.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 173 instances
* *State Mutation (weighted view):* 655
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 309`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 29`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.251
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` Cryptodome.Hash, _thread, binascii, codecs, datetime, dns.resolver, functools, impacket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/raiseChild.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.392)
- **Top Global Matches:** file_cluster_12: 7.392, file_cluster_4: 8.908, file_cluster_15: 10.027
- **Magnitude:** 1209.6 | **LOC:** 1319 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **41**; blast radius 1.268; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.0%), Complexity Load (formerly Cognitive Load) (64.7%), Connectivity (formerly Api Exposure) (29.5%), Dead Code Surface (formerly Dead Code) (1.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeGolden` **(Many-Argument Workhorses)** (Impact: 90.6)
  * `raiseUp` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `__connectDrds` **(Stateful Encapsulated Methods)** (Impact: 29.6)
  * `__decryptHash` **(Stateful Encapsulated Methods)** (Impact: 27.9)
  * `__decryptSupplementalInfo` **(Many-Argument Workhorses)** (Impact: 24.3)
    * *Intent:* # This is based on [MS-SAMR] 2.2.10 Supplemental Credentials Structures plainText = None for attr in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Cascading Flux:* 175 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 395`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.268
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.003049
  * `Imports (Out-Degree: 25):` __future__, argparse, binascii, cmd, datetime, impacket, impacket.dcerpc.v5, impacket.dcerpc.v5.dtypes...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `impacket/ldap/ldap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.493)
- **Top Global Matches:** file_cluster_4: 6.493, file_cluster_6: 9.425, file_cluster_12: 12.045
- **Magnitude:** 1195.38 | **LOC:** 937 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **22**; blast radius 4.676; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 78.4314% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `login` **(Many-Argument Workhorses)** (Impact: 77.5)
    * *Intent:* """ logins into the target system :param string user: username :param string password: password for ...
  * `kerberosLogin` **(Many-Argument Workhorses)** (Impact: 69.8)
  * `search` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* # searchFilter expects a string (not bytes), otherwise it will raise an exception
  * `_compileSimpleFilter` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 26.7)
    * *Intent:* """ LDAPConnection class :param string url: :param string baseDN: :param string dstIp: :return: a LD...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 694
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 300`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 26`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.676
  * `Betweenness (structural):` 0.002115 | `Closeness (structural):` 0.122496
  * `Imports (Out-Degree: 11):` OpenSSL, binascii, datetime, hashlib, impacket, impacket.krb5, impacket.krb5.asn1, impacket.krb5.ccache...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `impacket/ImpactDecoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.661)
- **Top Global Matches:** file_cluster_15: 5.661, file_cluster_16: 7.29, file_cluster_12: 7.994
- **Magnitude:** 1124.46 | **LOC:** 983 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **3**; blast radius 13.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Compute Cores)** (Impact: 35.0)
  * `decode` **(Compute Cores)** (Impact: 22.8)
  * `decode` **(Compute Cores)** (Impact: 15.3)
  * `decode` **(Compute Cores)** (Impact: 15.1)
  * `decode` **(Compute Cores)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 621
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 45`
* *Architecture:* Public / Exported Surface `api: 117`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.064
  * `Betweenness (structural):` 0.002671 | `Closeness (structural):` 0.0672
  * `Imports (Out-Degree: 11):` array, impacket, impacket.cdp
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `impacket/dcerpc/v5/dcom/comev.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.568)
- **Top Global Matches:** file_cluster_15: 6.568, file_cluster_16: 7.571, file_cluster_11: 8.184
- **Magnitude:** 1084.22 | **LOC:** 1869 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.369; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.0%), Complexity Load (formerly Cognitive Load) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__str__` **(Compute Cores)** (Impact: 4.6)
  * `Next` **(Type Conversions)** (Impact: 3.9)
  * `PutPublisherProperty` **(Parameter Forwarders)** (Impact: 2.4)
  * `PutSubscriberProperty` **(Parameter Forwarders)** (Impact: 2.4)
  * `Query` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 576
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 194`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 564`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* Public / Exported Surface `api: 283`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.369
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.003049
  * `Imports (Out-Degree: 8):` __future__, impacket, impacket.dcerpc.v5.dcom.oaut, impacket.dcerpc.v5.dcomrt, impacket.dcerpc.v5.dtypes, impacket.dcerpc.v5.enum, impacket.dcerpc.v5.ndr, impacket.dcerpc.v5.rpcrt...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `impacket/dcerpc/v5/transport.py` (PYTHON) | Magnitude: 672.5 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 429), Structural Keywords (return/def/void/export) (structural_boundaries: 163), State Mutation (state_mutation: 144), Private Scope (private/static/_name) (encapsulation: 92)
- `impacket/dns.py` (PYTHON) | Magnitude: 659.08 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 427), State Mutation (state_mutation: 267), Variable Declarations (core_var_decl: 209), UPPER_CASE Names (design_upper_case: 103)
- `impacket/crypto.py` (PYTHON) | Magnitude: 311.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), State Mutation (state_mutation: 100), Variable Declarations (core_var_decl: 86), Bitwise Operations (bitwise_ops: 45)
- `examples/mssqlclient.py` (PYTHON) | Magnitude: 54.56 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 15)
- `impacket/examples/ntlmrelayx/servers/winrmrelayserver.py` (PYTHON) | Magnitude: 513.82 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 405), State Mutation (state_mutation: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Branches & Conditionals (branch: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/dcerpc/test_dcomrt.py` (PYTHON) | Magnitude: 168.72 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), State Mutation (state_mutation: 79), Variable Declarations (core_var_decl: 79), snake_case Names (design_snake_case: 43)
- `tests/dot11/test_WEPDecoder.py` (PYTHON) | Magnitude: 56.92 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Test Assertions (test: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `impacket/krb5/crypto.py` (PYTHON) | Magnitude: 898.36 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 458), State Mutation (state_mutation: 210), Variable Declarations (core_var_decl: 184), snake_case Names (design_snake_case: 167)
- `impacket/mqtt.py` (PYTHON) | Magnitude: 414.86 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), State Mutation (state_mutation: 125), Variable Declarations (core_var_decl: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 63)
- `tests/SMB_RPC/test_nmb.py` (PYTHON) | Magnitude: 104.86 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), State Mutation (state_mutation: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 36)
- `tests/ImpactPacket/test_LinuxSLL.py` (PYTHON) | Magnitude: 8.6 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 3)
- `impacket/examples/rpcdatabase.py` (PYTHON) | Magnitude: 17.0 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 6), Space Indentation (indent_spaces: 6), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `impacket/smb.py` (PYTHON) | Magnitude: 3847.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3207), State Mutation (state_mutation: 1441), Variable Declarations (core_var_decl: 1002), Structural Keywords (return/def/void/export) (structural_boundaries: 521)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `impacket/examples/ntlmrelayx/servers/__init__.py` (PYTHON) | Magnitude: 14.68 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/dcerpc/test_drsuapi.py` (PYTHON) | Magnitude: 291.54 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), State Mutation (state_mutation: 224), Variable Declarations (core_var_decl: 91), snake_case Names (design_snake_case: 73)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `impacket/examples/ntlmrelayx/servers/winrmsrelayserver.py` (PYTHON) | Magnitude: 515.22 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 412), State Mutation (state_mutation: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Branches & Conditionals (branch: 82)
- `examples/GetNPUsers.py` (PYTHON) | Magnitude: 315.06 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 276), State Mutation (state_mutation: 93), Variable Declarations (core_var_decl: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 64)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `examples/ntlmrelayx.py` -> Churn: **100.0%** | Cog Load: 65.2635% | Debt: 0.0%
- `impacket/examples/secretsdump.py` -> Churn: **98.76%** | Cog Load: 89.8746% | Debt: 0.0%
- `examples/secretsdump.py` -> Churn: **91.61%** | Cog Load: 75.896% | Debt: 0.0%
- `impacket/examples/ntlmrelayx/clients/ldaprelayclient.py` -> Churn: **77.63%** | Cog Load: 90.7468% | Debt: 0.0%
- `impacket/examples/ntlmrelayx/utils/config.py` -> Churn: **77.63%** | Cog Load: 59.3422% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `impacket/smbserver.py` -> **Roman Karwacik** (100.0% isolated ownership) | Magnitude: 7350.18
- `impacket/dcerpc/v5/dcom/wmi.py` -> **Packet Phantom** (100.0% isolated ownership) | Magnitude: 3064.78
- `impacket/smb3.py` -> **ctjf** (100.0% isolated ownership) | Magnitude: 2705.0
- `impacket/tds.py` -> **Deft_** (100.0% isolated ownership) | Magnitude: 2455.58
- `examples/ntfs-read.py` -> **alexisbalbachan** (100.0% isolated ownership) | Magnitude: 1618.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `impacket/dcerpc/v5/rpcrt.py` -> **Severity: 1.436** (Bridge: 0.0144 * Flux: 100.0%)
- `impacket/smbconnection.py` -> **Severity: 0.974** (Bridge: 0.0097 * Flux: 100.0%)
- `impacket/krb5/kerberosv5.py` -> **Severity: 0.896** (Bridge: 0.009 * Flux: 100.0%)
- `impacket/dcerpc/v5/transport.py` -> **Severity: 0.597** (Bridge: 0.006 * Flux: 100.0%)
- `impacket/dcerpc/v5/nrpc.py` -> **Severity: 0.363** (Bridge: 0.0036 * Flux: 99.9997%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `impacket/structure.py` -> **Severity: 33.351** (Embedded: 0.4147 * Error Risk: 80.4228%)
- `impacket/ntlm.py` -> **Severity: 24.86** (Embedded: 0.2966 * Error Risk: 83.8046%)
- `impacket/dcerpc/v5/rpcrt.py` -> **Severity: 23.918** (Embedded: 0.2904 * Error Risk: 82.3644%)
- `impacket/__init__.py` -> **Severity: 22.048** (Embedded: 0.4607 * Error Risk: 47.8585%)
- `impacket/dcerpc/v5/ndr.py` -> **Severity: 21.303** (Embedded: 0.2518 * Error Risk: 84.5888%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `impacket/__init__.py` -> **Severity: 8680.6** (Blast Radius: 86.806 * Doc Risk: 100.0%)
- `impacket/structure.py` -> **Severity: 5679.6** (Blast Radius: 56.796 * Doc Risk: 100.0%)
- `impacket/ImpactPacket.py` -> **Severity: 3238.378** (Blast Radius: 33.958 * Doc Risk: 95.3642%)
- `impacket/krb5/constants.py` -> **Severity: 2602.0** (Blast Radius: 26.02 * Doc Risk: 100.0%)
- `impacket/dcerpc/v5/ndr.py` -> **Severity: 2466.9** (Blast Radius: 24.669 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1392 literal sites + 3 sites through wrappers = 1395

- `_print_helper` (function, debug_prints, primitive): 3 call sites in 1 files -- `impacket/examples/secretsdump.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 27867 call pairs -- scoped 51.0%, unique 0.0%, ambiguous 14.8%, external 34.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 27867 | 51.0% | 0.0% | 14.8% | 34.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 293 source files by call graph, 0 headers by include count, 36 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `impacket/ImpactDecoder.py` | 125 | 295 | 468 |
| `impacket/wps.py` | 115 | 331 | 570 |
| `impacket/acl.py` | 110 | 240 | 178 |
| `impacket/krb5/types.py` | 72 (+1 possible) | 164 | 194 |
| `impacket/uuid.py` | 56 | 66 | 68 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| six | 76 | 77 | 0 |
| pytest | 31 | 31 | 0 |
| Cryptodome | 27 | 45 | 0 |
| pyasn1 | 26 | 54 | 0 |
| OpenSSL | 15 | 15 | 0 |
| ldap3 | 10 | 27 | 0 |
| cryptography | 4 | 14 | 0 |
| ldapdomaindump | 4 | 4 | 0 |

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
