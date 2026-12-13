# ARCHITECTURAL_BRIEF: @node-red_nodes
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
- **Scope:** 584 analyzed artifact(s), 38483 LOC.
- **Load-bearing artifact:** `package/core/network/lib/proxyHelper.js` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/core/network/21-httprequest.js` -- pulls in 14 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/core/network/10-mqtt.js` at magnitude 2750.98 (structural weight, not risk).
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
| Total Artifacts | 598 |
| Analyzed Artifacts (Scanned) | 584 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 14 |
| Total LOC | 38483 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 97.7% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.375 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HTML | 383 | 20099 | 65.6% |
| JSON | 111 | 8496 | 19.0% |
| XML | 48 | 4 | 8.2% |
| JAVASCRIPT | 40 | 9884 | 6.8% |
| MARKDOWN | 1 | 0 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 584 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 94%, Compute Cores Files 3%, Large Core Modules (3) 2%, Large Core Modules (2) 1%, Callbacks & Closures Files 0%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 520 | 89.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 62 | 10.6% |
| Static: Literature & Documentation | 2 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 14*

**Composition by Extension & Reason:**
- `.json`: 3x Excluded (Static Asset Blob without Intent: 1163 LOC), 1x Excluded (Static Asset Blob without Intent: 1039 LOC), 1x Excluded (Static Asset Blob without Intent: 1161 LOC)
- `.html`: 1x Excluded (Machine-Generated Source Code Signature: 51 LOC), 1x Excluded (Saturation: Line 62 exceeds 500 chars), 1x Excluded (Saturation: Line 71 exceeds 500 chars)
- `.demo`: 2x Excluded (Unsupported Extension: '.demo')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unresolved Ambiguity (No Retainable Structure)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.6 | 6.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.4 | 7.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 80.6 | 1.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 16.4 | 2.8 | 3.5 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 46.2 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 44.7 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 56 | 17 | 0 | `package/core/network/31-tcpin.js` |
| cleanup | 89 | 20 | 0 | `package/core/network/31-tcpin.js` |
| guards | 293 | 34 | 0 | `package/core/network/10-mqtt.js` |
| danger | 39 | 17 | 0 | `package/core/network/10-mqtt.js` |
| concurrency | 172 | 28 | 0 | `package/core/function/89-trigger.js` |
| connectivity | 562 | 421 | 2 | `package/core/parsers/lib/csv/index.js` |
| io | 21 | 7 | 0 | `package/core/storage/10-file.js` |
| crypto | 3 | 3 | 0 | `package/core/common/60-link.js` |
| ipc | 5 | 1 | 0 | `package/core/common/21-debug.html` |
| time | 14 | 7 | 0 | `package/core/common/21-debug.js` |
| serialization | 48 | 15 | 0 | `package/core/network/10-mqtt.js` |
| regex | 143 | 27 | 0 | `package/core/parsers/70-CSV.js` |
| events | 276 | 63 | 1 | `package/core/network/31-tcpin.js` |
| tests | 0 | 0 | 0 | - |
| docs | 98 | 34 | 0 | `package/core/network/10-mqtt.js` |
| debt | 31 | 21 | 0 | `package/core/common/21-debug.html` |
| mutation | 8229 | 426 | 29 | `package/core/network/10-mqtt.js` |
| dead_code | 114 | 39 | 0 | `package/core/network/31-tcpin.js` |
| credential | 4 | 1 | 0 | `package/locales/zh-TW/messages.json` |
| threat | 14 | 3 | 0 | `package/locales/pt-BR/sequence/17-split.html` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 14 | 5 | 0 | `package/core/common/20-inject.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/core/storage/10-file.js` (Hits: 8)
- `package/core/network/05-tls.js` (Hits: 4)
- `package/core/common/21-debug.js` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **proxyHelper.js** (`package/core/network/lib/proxyHelper.js`) — 3 inbound connections
2. **index.js** (`package/core/parsers/lib/csv/index.js`) — 1 inbound connections
3. **README.md** (`package/README.md`) — 0 inbound connections
4. **05-junction.html** (`package/core/common/05-junction.html`) — 0 inbound connections
5. **20-inject.html** (`package/core/common/20-inject.html`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **21-httprequest.js** (`package/core/network/21-httprequest.js`) — 14 outbound dependencies
2. **21-httpin.js** (`package/core/network/21-httpin.js`) — 10 outbound dependencies
3. **10-mqtt.js** (`package/core/network/10-mqtt.js`) — 5 outbound dependencies
4. **22-websocket.js** (`package/core/network/22-websocket.js`) — 5 outbound dependencies
5. **21-debug.js** (`package/core/common/21-debug.js`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `exports` **(Many-Argument Workhorses)** (@ `package/core/network/10-mqtt.js`) -> Impact: **706.9** | LOC: 1495
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `exports` **(Compute Cores)** (@ `package/core/parsers/70-CSV.js`) -> Impact: **459.4** | LOC: 674
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `CSVNode` **(Compute Cores)** (@ `package/core/parsers/70-CSV.js`) -> Impact: **459.0** | LOC: 667
- `exports` **(Compute Cores)** (@ `package/core/network/21-httprequest.js`) -> Impact: **384.1** | LOC: 838
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `MQTTBrokerNode` **(Compute Cores)** (@ `package/core/network/10-mqtt.js`) -> Impact: **380.1** | LOC: 786
  * *Intent:* //#endregion "Supporting functions" //#region "Broker node"
- `exports` **(Compute Cores)** (@ `package/core/network/31-tcpin.js`) -> Impact: **375.3** | LOC: 887
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `exports` **(Compute Cores)** (@ `package/core/sequence/17-split.js`) -> Impact: **370.9** | LOC: 799
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `HTTPRequest` **(Compute Cores)** (@ `package/core/network/21-httprequest.js`) -> Impact: **338.4** | LOC: 687
- `exports` **(Compute Cores)** (@ `package/core/function/10-switch.js`) -> Impact: **227.7** | LOC: 510
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...
- `exports` **(Compute Cores)** (@ `package/core/function/15-change.js`) -> Impact: **220.9** | LOC: 346
  * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except in compliance with the License. * You may obtai...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/core/network` | 16 | 7854.62 | 43.25% | 9.81% |
| `package/core/function` | 18 | 6300.64 | 57.99% | 8.44% |
| `package/core/common` | 20 | 2774.88 | 32.34% | 16.53% |
| `package/core/sequence` | 6 | 2266.2 | 51.47% | 5.26% |
| `package/core/parsers` | 10 | 1955.28 | 39.5% | 12.49% |
| `package/core/storage` | 4 | 1045.86 | 42.61% | 22.52% |
| `package/icons` | 48 | 476.4 | 0.0% | 0.0% |
| `package/core/parsers/lib/csv` | 1 | 368.02 | 53.29% | 0.0% |
| `package/examples/parser/csv` | 10 | 173.38 | 0.0% | 0.0% |
| `package/core/network/lib` | 1 | 158.58 | 42.93% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/core/storage/23-watch.js` -> **80.5584%** Exposure
- `package/core/network/05-tls.js` -> **40.7976%** Exposure
- `package/core/common/05-junction.js` -> **37.7541%** Exposure
- `package/core/common/24-complete.js` -> **37.7541%** Exposure
- `package/core/common/25-catch.js` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/core/common/20-inject.html` -> **100.0%** Exposure
- `package/core/common/21-debug.html` -> **100.0%** Exposure
- `package/core/common/24-complete.html` -> **100.0%** Exposure
- `package/core/common/25-catch.html` -> **100.0%** Exposure
- `package/core/common/25-status.html` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/core/function/10-function.js` -> **4** Orphaned Functions | **0** Duplicates
- `package/core/common/20-inject.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/core/common/60-link.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/core/function/80-template.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/core/network/05-tls.js` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `66` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/core/network/10-mqtt.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.66)
- **Top Global Matches:** file_cluster_8: 8.66, file_cluster_6: 9.509, file_cluster_4: 17.587
- **Magnitude:** 2750.98 | **LOC:** 1512 | **CtrlFlow:** 38.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.7; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%), Guard Balance (formerly Safety Score) (72.3%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Many-Argument Workhorses)** (Impact: 706.9)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `MQTTBrokerNode` **(Compute Cores)** (Impact: 380.1)
    * *Intent:* //#endregion "Supporting functions" //#region "Broker node"
  * `setOptions` **(Many-Argument Workhorses)** (Impact: 168.0)
  * `MQTTInNode` **(Compute Cores)** (Impact: 100.5)
    * *Intent:* //#endregion "Broker node" //#region "MQTTIn node"
  * `subscriptionHandler` **(Many-Argument Workhorses)** (Impact: 95.1)
    * *Intent:* /** * Handle the payload / packet recieved in MQTT In and MQTT Sub nodes */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 184 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 314`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 239`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` proxyHelper, https-proxy-agent, is-utf8, mqtt, url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/parsers/70-CSV.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.407)
- **Top Global Matches:** file_cluster_8: 7.407, file_cluster_6: 13.685, file_cluster_4: 22.062
- **Magnitude:** 1442.3 | **LOC:** 691 | **CtrlFlow:** 50.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.7; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.6%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 459.4)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `CSVNode` **(Compute Cores)** (Impact: 459.0)
  * `addQuotes` **(Compute Cores)** (Impact: 12.5)
  * `clean` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* // pass in an array of column names to be trimmed, de-quoted and retrimmed
  * `columnStringToTemplateArray` **(Defensive Guards)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 142 instances
* *State Mutation (weighted view):* 469
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 185`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` csv
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/sequence/17-split.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.917)
- **Top Global Matches:** file_cluster_8: 5.917, file_cluster_6: 14.915, file_cluster_3: 22.332
- **Magnitude:** 1390.76 | **LOC:** 816 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 370.9)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `JoinNode` **(Compute Cores)** (Impact: 205.6)
  * `SplitNode` **(Compute Cores)** (Impact: 112.4)
  * `completeSend` **(Compute Cores)** (Impact: 35.5)
  * `reduceMessage` **(Many-Argument Workhorses)** (Impact: 28.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 164 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 532
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 204`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/31-tcpin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.631)
- **Top Global Matches:** file_cluster_3: 7.631, file_cluster_8: 21.001, file_cluster_6: 33.746
- **Magnitude:** 1246.56 | **LOC:** 904 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (90.1%), Complexity Load (formerly Cognitive Load) (82.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 375.3)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `TcpGet` **(Compute Cores)** (Impact: 172.6)
  * `TcpIn` **(Compute Cores)** (Impact: 94.0)
  * `TcpOut` **(Compute Cores)** (Impact: 92.3)
  * `setupTcpClient` **(I/O & Config Routines)** (Impact: 29.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 118 instances
* *Async & Concurrency (weighted view):* 43
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 158`, Commented-Out Code `dead_code: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` denque, net, tls
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/21-httprequest.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.005)
- **Top Global Matches:** file_cluster_6: 7.005, file_cluster_8: 12.338, file_cluster_4: 13.509
- **Magnitude:** 1159.04 | **LOC:** 855 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.7; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 384.1)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `HTTPRequest` **(Compute Cores)** (Impact: 338.4)
  * `buildDigestHeader` **(Many-Argument Workhorses)** (Impact: 46.7)
  * `ha1Compute` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `digestCompute` **(Compute Cores)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 113`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` proxyHelper, cookie, crypto, form-data, got, hash-sum, hpagent, http...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/15-change.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.882)
- **Top Global Matches:** file_cluster_3: 9.882, file_cluster_8: 15.534, file_cluster_6: 28.214
- **Magnitude:** 835.44 | **LOC:** 363 | **CtrlFlow:** 43.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 220.9)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `ChangeNode` **(Compute Cores)** (Impact: 220.7)
  * `applyRule` **(Many-Argument Workhorses)** (Impact: 119.8)
  * `getToValue` **(Compute Cores)** (Impact: 33.6)
  * `getFromValue` **(Compute Cores)** (Impact: 27.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/storage/10-file.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.438)
- **Top Global Matches:** file_cluster_3: 6.438, file_cluster_8: 20.448, file_cluster_6: 33.338
- **Magnitude:** 797.2 | **LOC:** 457 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.2%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 180.4)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `FileNode` **(Compute Cores)** (Impact: 102.7)
  * `processMsg2` **(Many-Argument Workhorses)** (Impact: 96.2)
  * `FileInNode` **(Compute Cores)** (Impact: 75.0)
  * `processMsg2` **(Many-Argument Workhorses)** (Impact: 73.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` fs-extra, iconv-lite, os, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/89-trigger.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.728)
- **Top Global Matches:** file_cluster_3: 10.728, file_cluster_8: 30.544, file_cluster_1: 40.651
- **Magnitude:** 780.88 | **LOC:** 306 | **CtrlFlow:** 46.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 184.2)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `TriggerNode` **(Compute Cores)** (Impact: 183.9)
  * `processMessage` **(Compute Cores)** (Impact: 108.4)
  * `processMessageQueue` **(Defensive Guards)** (Impact: 7.0)
  * `stat` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 66`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` mustache
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/89-delay.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.64)
- **Top Global Matches:** file_cluster_6: 8.64, file_cluster_8: 13.46, file_cluster_4: 14.23
- **Magnitude:** 759.1 | **LOC:** 425 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 214.1)
    * *Intent:* * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file except...
  * `DelayNode` **(Compute Cores)** (Impact: 208.8)
  * `maxKeptMsgsCount` **(Compute Cores)** (Impact: 6.3)
  * `clearDelayList` **(Compute Cores)** (Impact: 6.0)
  * `sendMsgFromBuffer` **(I/O & Config Routines)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 78 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 100`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/10-switch.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.57)
- **Top Global Matches:** file_cluster_6: 8.57, file_cluster_4: 8.944, file_cluster_9: 14.459
- **Magnitude:** 740.58 | **LOC:** 527 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%), Guard Balance (formerly Safety Score) (65.4%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 227.7)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `SwitchNode` **(Compute Cores)** (Impact: 100.0)
  * `getV1` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `processMessage` **(Compute Cores)** (Impact: 29.4)
  * `getV2` **(Many-Argument Workhorses)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/10-function.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.828)
- **Top Global Matches:** file_cluster_4: 7.828, file_cluster_6: 10.449, file_cluster_15: 13.062
- **Magnitude:** 656.84 | **LOC:** 545 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (97.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 143.8)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `FunctionNode` **(Compute Cores)** (Impact: 105.6)
  * `sendResults` **(Many-Argument Workhorses)** (Impact: 50.8)
  * `processMessage` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `updateErrorInfo` **(Compute Cores)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 54 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` acorn, acorn-walk, util, vm
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/common/21-debug.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.004)
- **Top Global Matches:** file_cluster_6: 8.004, file_cluster_4: 9.002, file_cluster_10: 16.162
- **Magnitude:** 592.2 | **LOC:** 695 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onpaletteadd` **(I/O & Config Routines)** (Impact: 106.5)
  * `handleDebugMessage` **(Compute Cores)** (Impact: 47.1)
  * `requestDebugNodeList` **(Compute Cores)** (Impact: 39.6)
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 34.0)
  * `activateAjaxCall` **(Many-Argument Workhorses)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 86`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` debug-utils.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/10-switch.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.008)
- **Top Global Matches:** file_cluster_6: 7.008, file_cluster_4: 9.353, file_cluster_15: 16.59
- **Magnitude:** 556.0 | **LOC:** 480 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addItem` **(Many-Argument Workhorses)** (Impact: 159.1)
  * `oneditprepare` **(Compute Cores)** (Impact: 95.3)
  * `exportRule` **(Compute Cores)** (Impact: 28.3)
  * `outputLabels` **(Compute Cores)** (Impact: 22.1)
  * `validate` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/22-websocket.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.71)
- **Top Global Matches:** file_cluster_6: 8.71, file_cluster_8: 11.775, file_cluster_4: 15.458
- **Magnitude:** 553.4 | **LOC:** 457 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.7; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (84.6%), Complexity Load (formerly Cognitive Load) (82.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 65.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 135.1)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `WebSocketListenerNode` **(Compute Cores)** (Impact: 72.1)
    * *Intent:* // A node red node that sets up a local websocket server
  * `WebSocketOutNode` **(Compute Cores)** (Impact: 29.0)
  * `handleConnection` **(Callbacks & Closures)** (Impact: 18.6)
  * `handleEvent` **(Defensive Guards)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 73`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` proxyHelper, https-proxy-agent, url, util, ws
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/common/20-inject.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.109)
- **Top Global Matches:** file_cluster_6: 7.109, file_cluster_8: 10.69, file_cluster_4: 14.554
- **Magnitude:** 531.46 | **LOC:** 733 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.0%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 65.7)
  * `label` **(Compute Cores)** (Impact: 55.1)
  * `oneditsave` **(Compute Cores)** (Impact: 43.1)
  * `doInject` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /** Perform inject, optionally sending a custom msg (refactored for re-use in the form inject button...
  * `outputLabels` **(Defensive Guards)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 94`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/21-httpin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.685)
- **Top Global Matches:** file_cluster_6: 7.685, file_cluster_8: 11.814, file_cluster_4: 14.305
- **Magnitude:** 517.0 | **LOC:** 450 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.3%)
- **Documentation Coverage:** 72.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 165.9)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `HTTPOut` **(Compute Cores)** (Impact: 53.2)
  * `HTTPIn` **(Compute Cores)** (Impact: 50.0)
  * `rawBodyParser` **(Compute Cores)** (Impact: 46.1)
  * `createRequestWrapper` **(Compute Cores)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` body-parser, content-type, cookie-parser, cors, hash-sum, is-utf8, media-typer, multer...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/common/21-debug.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.663)
- **Top Global Matches:** file_cluster_8: 7.663, file_cluster_6: 17.783, file_cluster_3: 20.137
- **Magnitude:** 436.46 | **LOC:** 330 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.2%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 155.0)
  * `DebugNode` **(Compute Cores)** (Impact: 113.3)
  * `prepareStatus` **(Defensive Guards)** (Impact: 18.8)
  * `prepareValue` **(Defensive Guards)** (Impact: 13.1)
  * `setNodeState` **(State Mutators)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` events, fs-extra, path, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/sequence/19-batch.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.094)
- **Top Global Matches:** file_cluster_6: 7.094, file_cluster_4: 10.863, file_cluster_8: 15.64
- **Magnitude:** 396.72 | **LOC:** 318 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.3%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (74.8%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 99.9)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `BatchNode` **(Callbacks & Closures)** (Impact: 52.0)
  * `concat_msg` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `add_to_topic_group` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `try_concat` **(Compute Cores)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/10-mqtt.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.444)
- **Top Global Matches:** file_cluster_4: 7.444, file_cluster_6: 9.544, file_cluster_15: 13.331
- **Magnitude:** 389.24 | **LOC:** 1010 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 58.5)
  * `setUpSection` **(Compute Cores)** (Impact: 41.9)
  * `oneditsave` **(I/O & Config Routines)** (Impact: 20.1)
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 17.5)
  * `saveV5Message` **(Compute Cores)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/network/32-udp.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.593)
- **Top Global Matches:** file_cluster_1: 6.593, file_cluster_3: 48.281, file_cluster_8: 70.073
- **Magnitude:** 370.12 | **LOC:** 285 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 129.4)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `UDPout` **(Compute Cores)** (Impact: 80.4)
    * *Intent:* // The Output Node
  * `UDPin` **(Defensive Guards)** (Impact: 49.5)
    * *Intent:* // The Input Node
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dgram, os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/parsers/lib/csv/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.459)
- **Top Global Matches:** file_cluster_6: 7.459, file_cluster_4: 8.868, file_cluster_15: 15.625
- **Magnitude:** 368.02 | **LOC:** 325 | **CtrlFlow:** 39.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 3.144; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (53.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 160.0)
    * *Intent:* * * parse `\r`, `\n` or `\r\n` as line endings (RRFC4180 2.1 states lines are separated by CRLF) * *...
  * `quoteCell` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* /** * Quotes a cell in a CSV string if necessary. Addiionally, any double quotes inside the cell wil...
  * `finaliseRow` **(Callbacks & Closures)** (Impact: 3.5)
  * `finaliseCell` **(Callbacks & Closures)** (Impact: 3.4)
    * *Intent:* /* inline helper functions */
  * `constructor` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001712
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/core/function/10-function.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.021)
- **Top Global Matches:** file_cluster_4: 7.021, file_cluster_6: 10.364, file_cluster_15: 12.184
- **Magnitude:** 366.64 | **LOC:** 706 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addItem` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `prepareLibraryConfig` **(Compute Cores)** (Impact: 39.5)
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 36.7)
  * `buildEditor` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `onchange` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/90-exec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.076)
- **Top Global Matches:** file_cluster_3: 16.076, file_cluster_1: 34.016, file_cluster_8: 37.011
- **Magnitude:** 357.24 | **LOC:** 220 | **CtrlFlow:** 37.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.7; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (93.3%), Complexity Load (formerly Cognitive Load) (85.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 107.7)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `ExecNode` **(Compute Cores)** (Impact: 107.2)
  * `cleanup` **(State Mutators)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 46`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` child_process, fs, is-utf8
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/function/15-change.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.608)
- **Top Global Matches:** file_cluster_8: 6.608, file_cluster_6: 17.16, file_cluster_3: 19.987
- **Magnitude:** 340.44 | **LOC:** 367 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.2%), Guard Balance (formerly Safety Score) (64.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addItem` **(Many-Argument Workhorses)** (Impact: 67.1)
  * `oneditprepare` **(I/O & Config Routines)** (Impact: 58.9)
  * `validate` **(Compute Cores)** (Impact: 29.1)
  * `label` **(Compute Cores)** (Impact: 23.7)
  * `createPropertyValue` **(Compute Cores)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/sequence/18-sort.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.903)
- **Top Global Matches:** file_cluster_6: 9.903, file_cluster_8: 11.604, file_cluster_4: 16.694
- **Magnitude:** 321.8 | **LOC:** 267 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 76.1)
    * *Intent:* * * Licensed under the Apache License, Version 2.0 (the "License"); * you may not use this file exce...
  * `SortNode` **(Callbacks & Closures)** (Impact: 70.3)
    * *Intent:* // function get_context_val(node, name, dval) { // var context = node.context(); // var val = contex...
  * `processMessage` **(Defensive Guards)** (Impact: 20.9)
  * `sortMessageGroup` **(Callbacks & Closures)** (Impact: 10.7)
  * `sortMessageProperty` **(Callbacks & Closures)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `package/core/common/98-unknown.html` (HTML) | Magnitude: 9.74 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Calls & Signatures With Arguments (args: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/core/network/lib/proxyHelper.js` -> **Severity: 0.327** (Embedded: 0.0051 * Error Risk: 63.6701%)
- `package/core/parsers/lib/csv/index.js` -> **Severity: 0.133** (Embedded: 0.0017 * Error Risk: 77.8494%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/core/common/05-junction.js` -> **Severity: 170.0** (Blast Radius: 1.7 * Doc Risk: 100.0%)
- `package/core/common/21-debug.js` -> **Severity: 170.0** (Blast Radius: 1.7 * Doc Risk: 100.0%)
- `package/core/common/91-global-config.js` -> **Severity: 170.0** (Blast Radius: 1.7 * Doc Risk: 100.0%)
- `package/core/function/rbe.js` -> **Severity: 170.0** (Blast Radius: 1.7 * Doc Risk: 100.0%)
- `package/core/parsers/70-XML.js` -> **Severity: 170.0** (Blast Radius: 1.7 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3573 call pairs -- scoped 8.4%, unique 0.0%, ambiguous 1.8%, external 89.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 1791 | 11.6% | 0.0% | 3.5% | 84.9% |
| html | 1782 | 5.2% | 0.0% | 0.0% | 94.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 75 source files by call graph, 0 headers by include count, 509 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/core/network/22-websocket.js` | 24 | 59 | 20 |
| `package/core/network/lib/proxyHelper.js` | 3 | 4 | 8 |
| `package/core/parsers/lib/csv/index.js` | 1 | 4 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| is-utf8 | 3 | 3 | 0 |
| mustache | 3 | 3 | 0 |
| fs-extra | 2 | 2 | 0 |
| hash-sum | 2 | 2 | 0 |
| https-proxy-agent | 2 | 2 | 0 |
| js-yaml | 2 | 2 | 0 |
| acorn | 1 | 1 | 0 |
| acorn-walk | 1 | 1 | 0 |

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
