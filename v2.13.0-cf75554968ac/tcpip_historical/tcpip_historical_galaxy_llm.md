# ARCHITECTURAL_BRIEF: tcpip_historical
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/weiss/original-bsd.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 133 analyzed artifact(s), 14876 LOC.
- **Load-bearing artifact:** `sys/sys/cdefs.h` -- 21 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sys/netinet/in_proto.c` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `games/phantasia/monsters.asc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 4893 |
| Analyzed Artifacts (Scanned) | 133 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4760 |
| Total LOC | 14876 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 2.7% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.337 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0749 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9731 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 130 | 14864 | 97.7% |
| MAKEFILE | 1 | 11 | 0.8% |
| MARKDOWN | 1 | 0 | 0.8% |
| PLAINTEXT | 1 | 1 | 0.8% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 132 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 77%, Data / Markup / Trivial 7%, Many-Argument Workhorses Files 6%, Large Core Modules (3) 5%, Compute Cores Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 131 | 98.5% |
| Unknown | 1 | 0.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4760*

**Composition by Extension & Reason:**
- `.c`: 2097x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (ignored directory: DIST)
- `.h`: 585x Excluded: Neighborhood Micro-Mass Limit Exceeded, 5x Excluded (ignored directory: DIST)
- `.s`: 331x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 191x Excluded: Neighborhood Micro-Mass Limit Exceeded, 13x Excluded (ignored directory: dist), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.3`: 213x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.2`: 98x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.f`: 90x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.p`: 69x Excluded (Unsupported Extension: '.p')
- `.4`: 57x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.ms`: 46x Excluded (Unsupported Extension: '.ms')
- `.n`: 46x Excluded (Unsupported Extension: '.n')
- `.out`: 40x Excluded (ignored directory: out), 6x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.me`: 43x Excluded (Unsupported Extension: '.me')
- `.afm`: 36x Excluded (Unsupported Extension: '.afm')
- `.mod`: 29x Excluded (Unsupported Extension: '.mod')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.2 | 10.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.8 | 14.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.7 | 13.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 12.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 25.1 | 8.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 93.4 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 16.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 154 | 24 | 5 | `sys/netinet/tcp_input.c` |
| cleanup | 13 | 5 | 0 | `sys/netinet/ip_mroute.c` |
| guards | 158 | 25 | 3 | `sys/sys/vnode_if.h` |
| danger | 27 | 9 | 0 | `sys/netinet/in_cksum.c` |
| concurrency | 1 | 1 | 0 | `sys/sys/proc.h` |
| connectivity | 1089 | 111 | 19 | `sys/sys/vnode_if.h` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 114 | 31 | 2 | `sys/sys/socketvar.h` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 7 | 5 | 0 | `sys/sys/syslog.h` |
| tests | 0 | 0 | 0 | - |
| docs | 2 | 2 | 0 | `sys/netinet/tcp_debug.c` |
| debt | 104 | 38 | 2 | `sys/netinet/tcp_debug.c` |
| mutation | 2801 | 27 | 85 | `sys/netinet/tcp_input.c` |
| dead_code | 80 | 21 | 2 | `sys/netinet/in_var.h` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 103 | 8 | 0 | `sys/netinet/in_pcb.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 0)
- `README` (Hits: 0)
- `sys/netinet/icmp_var.h` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **cdefs.h** (`sys/sys/cdefs.h`) — 21 inbound connections
2. **param.h** (`sys/sys/param.h`) — 18 inbound connections
3. **socket.h** (`sys/sys/socket.h`) — 18 inbound connections
4. **in.h** (`sys/netinet/in.h`) — 17 inbound connections
5. **in_systm.h** (`sys/netinet/in_systm.h`) — 17 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **in_proto.c** (`sys/netinet/in_proto.c`) — 26 outbound dependencies
2. **tcp_input.c** (`sys/netinet/tcp_input.c`) — 23 outbound dependencies
3. **tcp_subr.c** (`sys/netinet/tcp_subr.c`) — 23 outbound dependencies
4. **tcp_usrreq.c** (`sys/netinet/tcp_usrreq.c`) — 23 outbound dependencies
5. **tcp_timer.c** (`sys/netinet/tcp_timer.c`) — 22 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `tcp_input` **(Many-Argument Workhorses)** (@ `sys/netinet/tcp_input.c`) -> Impact: **463.0** | LOC: 1119
  * *Intent:* /* * TCP input routine, follows pages 65-76 of the * protocol specification dated September, 1981 very closely. */
- `tcp_output` **(Many-Argument Workhorses)** (@ `sys/netinet/tcp_output.c`) -> Impact: **168.6** | LOC: 515
  * *Intent:* /* * Tcp output routine: figure out what should be sent and send it. */
- `ip_output` **(Many-Argument Workhorses)** (@ `sys/netinet/ip_output.c`) -> Impact: **155.7** | LOC: 321
  * *Intent:* /* * IP output. The packet in mbuf chain m contains a skeletal IP * header (with len, off, ttl, proto, tos, src, dst). * The mbuf chain containing the...
- `tcp_usrreq` **(Many-Argument Workhorses)** (@ `sys/netinet/tcp_usrreq.c`) -> Impact: **153.3** | LOC: 274
  * *Intent:* /* * Process a TCP user request for TCP tb. If this is a send request * then m is the mbuf chain of send data. If this is a timer expiration * (called...
- `ip_ctloutput` **(Many-Argument Workhorses)** (@ `sys/netinet/ip_output.c`) -> Impact: **137.2** | LOC: 147
  * *Intent:* /* * IP socket option processing. */
- `icmp_input` **(Many-Argument Workhorses)** (@ `sys/netinet/ip_icmp.c`) -> Impact: **122.6** | LOC: 234
  * *Intent:* /* * Process a received ICMP message. */
- `ip_setmoptions` **(Many-Argument Workhorses)** (@ `sys/netinet/ip_output.c`) -> Impact: **111.8** | LOC: 235
  * *Intent:* /* * Set the IP multicast options in response to user setsockopt(). */
- `rip_usrreq` **(Many-Argument Workhorses)** (@ `sys/netinet/raw_ip.c`) -> Impact: **110.7** | LOC: 156
  * *Intent:* /*ARGSUSED*/
- `udp_usrreq` **(Many-Argument Workhorses)** (@ `sys/netinet/udp_usrreq.c`) -> Impact: **92.5** | LOC: 136
  * *Intent:* /* 40 1K datagrams */ /*ARGSUSED*/
- `rip_ctloutput` **(Many-Argument Workhorses)** (@ `sys/netinet/raw_ip.c`) -> Impact: **87.2** | LOC: 78
  * *Intent:* /* * Raw IP socket option processing. */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sys/netinet` | 41 | 9620.76 | 33.73% | 21.17% |
| `games/phantasia` | 1 | 5000.0 | 0.0% | 0.0% |
| `sys/sys` | 89 | 2521.72 | 0.0% | 8.91% |
| `__monolith__` | 2 | 15.0 | 3.49% | 18.88% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sys/sys/signalvar.h` -> **98.6851%** Exposure
- `sys/sys/ttydefaults.h` -> **97.0688%** Exposure
- `sys/netinet/tcp_timer.c` -> **95.6274%** Exposure
- `sys/netinet/igmp.c` -> **93.1164%** Exposure
- `sys/netinet/in_pcb.c` -> **84.7288%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sys/netinet/if_ether.c` -> **100.0%** Exposure
- `sys/netinet/igmp.c` -> **100.0%** Exposure
- `sys/netinet/in.c` -> **100.0%** Exposure
- `sys/netinet/in_cksum.c` -> **100.0%** Exposure
- `sys/netinet/in_pcb.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sys/netinet/in_pcb.c` -> **7** Orphaned Functions | **0** Duplicates
- `sys/netinet/ip_input.c` -> **7** Orphaned Functions | **0** Duplicates
- `sys/netinet/tcp_subr.c` -> **7** Orphaned Functions | **0** Duplicates
- `sys/netinet/igmp.c` -> **5** Orphaned Functions | **0** Duplicates
- `sys/netinet/if_ether.c` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `429` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `games/phantasia/monsters.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.999
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/netinet/tcp_input.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.309)
- **Top Global Matches:** file_cluster_3: 15.309, file_cluster_1: 33.453, file_cluster_8: 36.768
- **Magnitude:** 1535.22 | **LOC:** 1635 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 5.194; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Guard Balance (formerly Safety Score) (85.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_input` **(Many-Argument Workhorses)** (Impact: 463.0)
    * *Intent:* /* * TCP input routine, follows pages 65-76 of the * protocol specification dated September, 1981 ve...
  * `tcp_dooptions` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `tcp_mss` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* * Determine a reasonable value for maxseg size. * If the route is known, check route for mtu. * If n...
  * `tcp_reass` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `tcp_xmit_timer` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* /* * Collect new round-trip time estimate * and update averages and current timeout. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 875
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 305`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 23`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.194
  * `Betweenness (structural):` 0.000988 | `Closeness (structural):` 0.017316
  * `Imports (Out-Degree: 27):` cpu.h, if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_var.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/netinet/ip_output.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.492)
- **Top Global Matches:** file_cluster_3: 9.492, file_cluster_8: 15.252, file_cluster_6: 28.035
- **Magnitude:** 1179.34 | **LOC:** 1039 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 7.403; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.9%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ip_output` **(Many-Argument Workhorses)** (Impact: 155.7)
    * *Intent:* /* * IP output. The packet in mbuf chain m contains a skeletal IP * header (with len, off, ttl, prot...
  * `ip_ctloutput` **(Many-Argument Workhorses)** (Impact: 137.2)
    * *Intent:* /* * IP socket option processing. */
  * `ip_setmoptions` **(Many-Argument Workhorses)** (Impact: 111.8)
    * *Intent:* /* * Set the IP multicast options in response to user setsockopt(). */
  * `ip_pcbopts` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* /* * Set up IP options in pcb for insertion in output packets. * Store in mbuf with pointer in pcbop...
  * `ip_getmoptions` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* /* * Return the IP multicast options in response to user getsockopt(). */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* State Mutation `state_mutation: 223`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 16`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.403
  * `Betweenness (structural):` 0.004941 | `Closeness (structural):` 0.082492
  * `Imports (Out-Degree: 16):` mtpr.h, if.h, route.h, in.h, in_pcb.h, in_systm.h, in_var.h, ip.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `sys/netinet/ip_input.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.902)
- **Top Global Matches:** file_cluster_8: 6.902, file_cluster_6: 10.994, file_cluster_4: 19.479
- **Magnitude:** 935.72 | **LOC:** 1141 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 5.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.3%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ip_forward` **(Many-Argument Workhorses)** (Impact: 67.8)
    * *Intent:* /* * Forward a packet. If some error occurs return the sender * an icmp packet. Note we can't always...
  * `ip_dooptions` **(Compute Cores)** (Impact: 63.1)
    * *Intent:* /* * Do option processing on a datagram, * possibly discarding it if bad options are encountered, * ...
  * `ipintr` **(I/O & Config Routines)** (Impact: 62.9)
    * *Intent:* /* * Ip input routine. Checksum and byte swap header. If fragmented * try to reassemble. Process opt...
  * `ip_reass` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* /* * Take incoming datagram fragment and try to * reassemble it into whole datagram. If a chain for ...
  * `ip_sysctl` **(Many-Argument Workhorses)** (Impact: 22.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 595
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 209`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 19`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.633
  * `Betweenness (structural):` 0.001634 | `Closeness (structural):` 0.030303
  * `Imports (Out-Degree: 21):` if.h, route.h, in.h, in_pcb.h, in_systm.h, in_var.h, ip.h, ip_icmp.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sys/netinet/ip_mroute.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.912)
- **Top Global Matches:** file_cluster_6: 6.912, file_cluster_4: 8.132, file_cluster_16: 15.191
- **Magnitude:** 623.16 | **LOC:** 809 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 5.901; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (71.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ip_mrouter_cmd` **(Many-Argument Workhorses)** (Impact: 67.4)
    * *Intent:* /* * Handle DVMRP setsockopt commands to modify the multicast routing tables. */
  * `ip_mforward` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `add_lgrp` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* /* * Add the multicast group in the lgrpctl to the list of local multicast * group memberships assoc...
  * `add_vif` **(C Struct Operations)** (Impact: 15.6)
    * *Intent:* /* * Add a vif to the vif table */
  * `del_vif` **(C Struct Operations)** (Impact: 11.7)
    * *Intent:* /* * Delete a vif from the vif table */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 115 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 141`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 21`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.901
  * `Betweenness (structural):` 0.004278 | `Closeness (structural):` 0.05303
  * `Imports (Out-Degree: 20):` if.h, raw_cb.h, route.h, igmp.h, igmp_var.h, in.h, in_pcb.h, in_systm.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sys/netinet/ip_icmp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.168)
- **Top Global Matches:** file_cluster_3: 6.168, file_cluster_8: 20.314, file_cluster_6: 33.242
- **Magnitude:** 555.16 | **LOC:** 566 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 5.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `icmp_input` **(Many-Argument Workhorses)** (Impact: 122.6)
    * *Intent:* /* * Process a received ICMP message. */
  * `icmp_error` **(Many-Argument Workhorses)** (Impact: 51.1)
    * *Intent:* /* * Generate an error packet of type error * in response to bad packet ip. */
  * `icmp_reflect` **(Compute Cores)** (Impact: 45.5)
    * *Intent:* /* * Reflect the ip packet back to the source */
  * `icmp_sysctl` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `icmp_send` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* /* * Send an icmp packet back to the ip level, * after supplying a checksum. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 107`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 16`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.665
  * `Betweenness (structural):` 0.002937 | `Closeness (structural):` 0.032323
  * `Imports (Out-Degree: 18):` if.h, route.h, icmp_var.h, in.h, in_systm.h, in_var.h, ip.h, ip_icmp.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sys/netinet/udp_usrreq.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_8: 8.103, file_cluster_6: 9.904, file_cluster_4: 18.09
- **Magnitude:** 515.08 | **LOC:** 615 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 4.999; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (80.0%), Complexity Load (formerly Cognitive Load) (78.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `udp_usrreq` **(Many-Argument Workhorses)** (Impact: 92.5)
    * *Intent:* /* 40 1K datagrams */ /*ARGSUSED*/
  * `udp_input` **(Many-Argument Workhorses)** (Impact: 81.0)
  * `udp_output` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `udp_ctlinput` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `udp_saveopt` **(Many-Argument Workhorses)** (Impact: 5.0)
    * *Intent:* /* * Create a "control" mbuf containing the specified data * with the specified type for presentatio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 97`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 18`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.999
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_icmp.h, ip_var.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/netinet/tcp_usrreq.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.235)
- **Top Global Matches:** file_cluster_8: 12.235, file_cluster_3: 13.842, file_cluster_6: 24.375
- **Magnitude:** 477.84 | **LOC:** 504 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 5.196; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_usrreq` **(Many-Argument Workhorses)** (Impact: 153.3)
    * *Intent:* /* * Process a TCP user request for TCP tb. If this is a send request * then m is the mbuf chain of ...
  * `tcp_ctloutput` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `tcp_usrclosed` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* /* * User issued close, and wish to trail through shutdown states: * if never received SYN, just for...
  * `tcp_disconnect` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* /* * Initiate (or continue) disconnect. * If embryonic state, just send reset (once). * If in ``let ...
  * `tcp_attach` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* /* * Attach TCP protocol to socket, allocating * internet protocol control block, tcp control block,...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 23`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.196
  * `Betweenness (structural):` 0.000511 | `Closeness (structural):` 0.012121
  * `Imports (Out-Degree: 27):` if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_var.h, tcp.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/netinet/in_pcb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.613)
- **Top Global Matches:** file_cluster_8: 8.613, file_cluster_3: 17.383, file_cluster_6: 20.068
- **Magnitude:** 474.02 | **LOC:** 472 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **19**; blast radius 6.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `in_pcbconnect` **(Many-Argument Workhorses)** (Impact: 61.3)
    * *Intent:* /* * Connect from a socket to a specified address. * Both address and port must be specified in argu...
  * `in_pcblookup` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `in_pcbnotify` **(Many-Argument Workhorses)** (Impact: 50.6)
    * *Intent:* /* * Pass some notification to all connections of a protocol * associated with address dst. The loca...
  * `in_pcbbind` **(Compute Cores)** (Impact: 47.0)
  * `in_losing` **(Compute Cores)** (Impact: 7.0)
    * *Intent:* /* * Check for alternatives when higher level complains * about service problems. For now, invalidat...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* State Mutation `state_mutation: 80`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 19`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.2
  * `Betweenness (structural):` 0.005165 | `Closeness (structural):` 0.051202
  * `Imports (Out-Degree: 18):` if.h, route.h, in.h, in_pcb.h, in_systm.h, in_var.h, ip.h, ip_var.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `sys/netinet/tcp_output.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.519)
- **Top Global Matches:** file_cluster_3: 6.519, file_cluster_8: 20.483, file_cluster_6: 33.39
- **Magnitude:** 470.26 | **LOC:** 578 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 5.718; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_output` **(Many-Argument Workhorses)** (Impact: 168.6)
    * *Intent:* /* * Tcp output routine: figure out what should be sent and send it. */
  * `tcp_setpersist` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 95 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 97`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 21`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.718
  * `Betweenness (structural):` 0.00135 | `Closeness (structural):` 0.030303
  * `Imports (Out-Degree: 25):` route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_var.h, tcp.h, tcp_debug.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `sys/sys/vnode_if.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_16: 7.028, file_cluster_2: 7.083, file_cluster_17: 7.41
- **Magnitude:** 410.8 | **LOC:** 832 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.416; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.8%), Guard Balance (formerly Safety Score) (60.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VOP_IOCTL` **(C Struct Operations)** (Impact: 3.6)
  * `VOP_RENAME` **(C Struct Operations)** (Impact: 3.6)
  * `VOP_SELECT` **(C Struct Operations)** (Impact: 3.3)
  * `VOP_SYMLINK` **(C Struct Operations)** (Impact: 3.3)
  * `VOP_ADVLOCK` **(C Struct Operations)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 402`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 323`
* *Risk/State:* State Mutation `state_mutation: 170`
* *Architecture:* Public / Exported Surface `api: 118`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.416
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.007576
  * `Imports (Out-Degree: 1):` buf.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/netinet/raw_ip.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.567)
- **Top Global Matches:** file_cluster_3: 9.567, file_cluster_8: 30.126, file_cluster_1: 40.372
- **Magnitude:** 400.78 | **LOC:** 386 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 5.597; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rip_usrreq` **(Many-Argument Workhorses)** (Impact: 110.7)
    * *Intent:* /*ARGSUSED*/
  * `rip_ctloutput` **(Many-Argument Workhorses)** (Impact: 87.2)
    * *Intent:* /* * Raw IP socket option processing. */
  * `rip_input` **(Compute Cores)** (Impact: 24.8)
    * *Intent:* /* * Setup generic address and protocol structures * for raw_input routine, then pass them along wit...
  * `rip_output` **(Many-Argument Workhorses)** (Impact: 9.8)
    * *Intent:* /* * Generate IP header and pass packet to ip_output. * Tack on options user may have setup with con...
  * `rip_init` **(Interface Declarations)** (Impact: 1.3)
    * *Intent:* /* * Raw interface to IP protocol. */ /* * Initialize raw connection block q. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 53`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 16`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.597
  * `Betweenness (structural):` 0.002812 | `Closeness (structural):` 0.040131
  * `Imports (Out-Degree: 17):` if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_mroute.h, ip_var.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sys/netinet/in.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.487)
- **Top Global Matches:** file_cluster_9: 7.487, file_cluster_15: 7.5, file_cluster_16: 8.146
- **Magnitude:** 389.74 | **LOC:** 597 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 5.644; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `in_netof` **(Compute Cores)** (Impact: 17.0)
    * *Intent:* /* * Return the network number from an internet address. */
  * `in_addmulti` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* /* * Add an address to the list of IP multicast addresses for a given interface. */
  * `in_ifscrub` **(Type Conversions)** (Impact: 7.6)
    * *Intent:* /* * Delete any existing route for an interface. */
  * `in_delmulti` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* /* * Delete a multicast address record. */
  * `in_socktrim` **(Type Conversions)** (Impact: 4.9)
    * *Intent:* /* * Trim a mask in a sockaddr */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 108 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 108`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.644
  * `Betweenness (structural):` 0.002955 | `Closeness (structural):` 0.051202
  * `Imports (Out-Degree: 11):` if.h, route.h, if_ether.h, in.h, in_systm.h, in_var.h, errno.h, ioctl.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sys/netinet/if_ether.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.699)
- **Top Global Matches:** file_cluster_8: 5.699, file_cluster_6: 13.857, file_cluster_4: 22.575
- **Magnitude:** 378.58 | **LOC:** 530 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 4.999; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.0%), Guard Balance (formerly Safety Score) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `arpresolve` **(Many-Argument Workhorses)** (Impact: 47.3)
    * *Intent:* /* * Resolve an IP address into an ethernet address. If success, * desten is filled in. If there is ...
  * `arp_rtrequest` **(Many-Argument Workhorses)** (Impact: 43.2)
    * *Intent:* /* * Parallel to llc_rtrequest. */
  * `in_arpinput` **(Compute Cores)** (Impact: 34.7)
    * *Intent:* /* * ARP for Internet protocols on 10 Mb/s Ethernet. * Algorithm is that given in RFC 826. * In addi...
  * `arplookup` **(Stateful Encapsulated Methods)** (Impact: 15.2)
    * *Intent:* /* * Lookup or enter a new address in arptab. */
  * `arpintr` **(I/O & Config Routines)** (Impact: 12.4)
    * *Intent:* /* * Common length and type checks are done here, * then the protocol-specific routine is called. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 74`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 18`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.999
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` if.h, if_dl.h, route.h, if_ether.h, in.h, in_systm.h, in_var.h, ip.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/netinet/tcp_subr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.714)
- **Top Global Matches:** file_cluster_4: 6.714, file_cluster_6: 9.522, file_cluster_15: 12.614
- **Magnitude:** 374.36 | **LOC:** 420 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 5.718; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_close` **(Compute Cores)** (Impact: 36.0)
    * *Intent:* /* * Close a TCP control block: * discard all space held by the tcp * discard internet protocol bloc...
  * `tcp_respond` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* /* * Send a single message to the TCP at address specified by * the given TCP/IP header. If m == 0, ...
  * `tcp_notify` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /* * Notify a tcp user of an asynchronous error; * store error as soft error, but wake up user * (fo...
  * `tcp_ctlinput` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `tcp_drop` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /* * Drop a TCP connection, reporting * the specified error. If connection is synchronized, * then s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 96`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 23`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.718
  * `Betweenness (structural):` 0.000864 | `Closeness (structural):` 0.030303
  * `Imports (Out-Degree: 25):` if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_icmp.h, ip_var.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `sys/netinet/tcp_timer.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.225)
- **Top Global Matches:** file_cluster_8: 9.225, file_cluster_6: 10.978, file_cluster_4: 18.758
- **Magnitude:** 221.96 | **LOC:** 311 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 5.327; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.6%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_timers` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* int tcp_totbackoff = 511; /* sum of tcp_backoff[] */ /* * TCP timer processing. */
  * `tcp_slowtimo` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* /* * Tcp protocol timeout routine called every 500 ms. * Updates the timers in all active tcb's and ...
  * `tcp_fasttimo` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* /* * Fast timeout routine for processing delayed acks */
  * `tcp_canceltimers` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* /* * Cancel all timers for TCP tp. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 50`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 22`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.327
  * `Betweenness (structural):` 0.000347 | `Closeness (structural):` 0.017316
  * `Imports (Out-Degree: 23):` cpu.h, if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_var.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sys/netinet/in_cksum.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 10.071)
- **Top Global Matches:** file_cluster_1: 10.071, file_cluster_3: 48.928, file_cluster_8: 70.523
- **Magnitude:** 205.1 | **LOC:** 124 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 6.973; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.8%), Complexity Load (formerly Cognitive Load) (76.4%), Debt Markers (formerly Tech Debt) (21.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `in_cksum` **(Many-Argument Workhorses)** (Impact: 41.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.973
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.077479
  * `Imports (Out-Degree: 2):` mbuf.h, param.h
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `sys/netinet/igmp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.738)
- **Top Global Matches:** file_cluster_6: 6.738, file_cluster_4: 10.649, file_cluster_8: 15.489
- **Magnitude:** 199.42 | **LOC:** 292 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 5.436; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (93.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `igmp_input` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `igmp_fasttimo` **(I/O & Config Routines)** (Impact: 8.4)
  * `igmp_joingroup` **(Compute Cores)** (Impact: 6.5)
  * `igmp_sendreport` **(C Struct Operations)** (Impact: 5.7)
  * `igmp_leavegroup` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 56`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.436
  * `Betweenness (structural):` 0.00159 | `Closeness (structural):` 0.036216
  * `Imports (Out-Degree: 14):` if.h, route.h, igmp.h, igmp_var.h, in.h, in_systm.h, in_var.h, ip.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sys/netinet/tcp_debug.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.735)
- **Top Global Matches:** file_cluster_1: 8.735, file_cluster_3: 48.686, file_cluster_8: 70.372
- **Magnitude:** 117.84 | **LOC:** 134 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 5.521; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Complexity Load (formerly Cognitive Load) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tcp_trace` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* /* * Tcp debug routines */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.521
  * `Betweenness (structural):` 0.000964 | `Closeness (structural):` 0.027056
  * `Imports (Out-Degree: 20):` if.h, route.h, in.h, in_pcb.h, in_systm.h, ip.h, ip_var.h, tcp.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sys/sys/systm.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.762)
- **Top Global Matches:** file_cluster_17: 6.762, file_cluster_12: 8.095, file_cluster_2: 8.306
- **Magnitude:** 81.58 | **LOC:** 145 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **1**; blast radius 7.498; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (51.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.498
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.074592
  * `Imports (Out-Degree: 0):` libkern.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `sys/sys/socketvar.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.177)
- **Top Global Matches:** file_cluster_17: 5.177, file_cluster_2: 6.715, file_cluster_11: 7.705
- **Magnitude:** 68.14 | **LOC:** 236 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **1**; blast radius 8.002; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (17.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.002
  * `Betweenness (structural):` 0.00081 | `Closeness (structural):` 0.094697
  * `Imports (Out-Degree: 1):` select.h
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `sys/sys/vnode.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.386)
- **Top Global Matches:** file_cluster_17: 6.386, file_cluster_16: 7.638, file_cluster_2: 7.902
- **Magnitude:** 63.3 | **LOC:** 412 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.999; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (12.9%), Connectivity (formerly Api Exposure) (12.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `holdrele` **(C Struct Operations)** (Impact: 1.8)
  * `vhold` **(C Struct Operations)** (Impact: 1.8)
  * `vref` **(C Struct Operations)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.999
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` lock.h, queue.h, vnode_if.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/sys/tty.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.391)
- **Top Global Matches:** file_cluster_17: 3.391, file_cluster_2: 5.56, file_cluster_11: 6.799
- **Magnitude:** 59.74 | **LOC:** 192 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.999; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (19.7%), Connectivity (formerly Api Exposure) (14.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.999
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` select.h, termios.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sys/sys/mbuf.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.502)
- **Top Global Matches:** file_cluster_17: 3.502, file_cluster_2: 5.43, file_cluster_15: 6.813
- **Magnitude:** 55.96 | **LOC:** 379 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **1**; blast radius 11.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.5%), Guard Balance (formerly Safety Score) (52.2%), Mutation Surface (formerly State Flux) (38.6%), Debt Markers (formerly Tech Debt) (33.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 5`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 12`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.841
  * `Betweenness (structural):` 0.000164 | `Closeness (structural):` 0.129187
  * `Imports (Out-Degree: 1):` malloc.h
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `sys/netinet/ip_var.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.233)
- **Top Global Matches:** file_cluster_17: 4.233, file_cluster_2: 4.981, file_cluster_13: 6.462
- **Magnitude:** 51.32 | **LOC:** 163 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 8.326; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (23.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 34`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.107744
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `sys/netinet/if_ether.h` (C) | Magnitude: 30.32 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Class / Struct Declarations (class_start: 23), Preprocessor Directives & Macros (macros: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sys/sys/vnode_if.h` (C) | Magnitude: 410.8 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 549), Structural Keywords (return/def/void/export) (structural_boundaries: 402), Class / Struct Declarations (class_start: 323), Pointers & Addressing (pointers: 274)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `sys/netinet/in.c` (C) | Magnitude: 389.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 358), Pointers & Addressing (pointers: 245), Branches & Conditionals (branch: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 119)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sys/netinet/in_pcb.c` -> **Severity: 0.517** (Bridge: 0.0052 * Flux: 100.0%)
- `sys/netinet/ip_output.c` -> **Severity: 0.494** (Bridge: 0.0049 * Flux: 100.0%)
- `sys/netinet/ip_mroute.c` -> **Severity: 0.428** (Bridge: 0.0043 * Flux: 100.0%)
- `sys/netinet/in.c` -> **Severity: 0.296** (Bridge: 0.003 * Flux: 100.0%)
- `sys/netinet/ip_icmp.c` -> **Severity: 0.294** (Bridge: 0.0029 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sys/netinet/in_cksum.c` -> **Severity: 7.5** (Embedded: 0.0775 * Error Risk: 96.8001%)
- `sys/netinet/ip_output.c` -> **Severity: 6.944** (Embedded: 0.0825 * Error Risk: 84.1769%)
- `sys/sys/mbuf.h` -> **Severity: 6.748** (Embedded: 0.1292 * Error Risk: 52.2373%)
- `sys/sys/malloc.h` -> **Severity: 6.035** (Embedded: 0.1189 * Error Risk: 50.7518%)
- `sys/sys/ucred.h` -> **Severity: 4.839** (Embedded: 0.0954 * Error Risk: 50.7142%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sys/netinet/ip_output.c` -> **Severity: 740.3** (Blast Radius: 7.403 * Doc Risk: 100.0%)
- `sys/netinet/in_cksum.c` -> **Severity: 697.3** (Blast Radius: 6.973 * Doc Risk: 100.0%)
- `sys/sys/vnode_if.h` -> **Severity: 641.6** (Blast Radius: 6.416 * Doc Risk: 100.0%)
- `sys/netinet/in_pcb.c` -> **Severity: 620.0** (Blast Radius: 6.2 * Doc Risk: 100.0%)
- `sys/netinet/ip_mroute.c` -> **Severity: 590.1** (Blast Radius: 5.901 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 9 literal sites + 7 sites through wrappers = 16

- `MGETHDR` (macro, memory_alloc, via MALLOC): 6 call sites in 4 files -- `sys/sys/mbuf.h`
- `MALLOC` (macro, memory_alloc, primitive): 1 call sites in 1 files -- `sys/sys/malloc.h`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 898 call pairs -- scoped 12.0%, unique 6.6%, ambiguous 0.0%, external 81.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 898 | 12.0% | 6.6% | 0.0% | 81.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 19 source files by call graph, 111 headers by include count, 3 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sys/netinet/ip_output.c` | 10 | 12 | 29 |
| `sys/netinet/in_cksum.c` | 8 | 12 | 20 |
| `sys/netinet/in_pcb.c` | 6 | 12 | 10 |
| `sys/netinet/tcp_output.c` | 4 | 6 | 7 |
| `sys/netinet/tcp_subr.c` | 4 | 7 | 7 |

| Header | Files that include it |
|---|---|
| `sys/sys/cdefs.h` | 21 |
| `sys/sys/param.h` | 18 |
| `sys/sys/socket.h` | 18 |
| `sys/netinet/in.h` | 17 |
| `sys/netinet/in_systm.h` | 17 |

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
