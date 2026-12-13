# ARCHITECTURAL_BRIEF: cics-event-consumer
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cicsdev/cics-event-consumer` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 76 analyzed artifact(s), 5416 LOC.
- **Load-bearing artifact:** `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` -- pulls in 48 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` at magnitude 2101.0 (structural weight, not risk).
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
| Total Artifacts | 85 |
| Analyzed Artifacts (Scanned) | 76 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 5416 |
| Volatility Index | 0.053 |
| % Scanned of codebase = | 89.4% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.563 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5191 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7143 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 28 | 0 | 36.8% |
| JAVA | 25 | 5096 | 32.9% |
| XML | 10 | 0 | 13.2% |
| PLAINTEXT | 5 | 0 | 6.6% |
| COBOL | 4 | 228 | 5.3% |
| YAML | 1 | 1 | 1.3% |
| JSON | 1 | 18 | 1.3% |
| SHELL | 1 | 22 | 1.3% |
| HTML | 1 | 51 | 1.3% |

## 4.1 SOURCE ENCODINGS
All 76 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 63%, Large Core Modules (3) 16%, Interface Declarations Files 7%, Large Core Modules (2) 4%, Generic / Templated Code Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 43 | 56.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 33 | 43.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.java`: 1x Excluded (Machine-Generated Source Code Signature: 1042 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1170 LOC)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.mf`: 1x Excluded (Unsupported Extension: '.MF')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 78.7 | 14.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.2 | 41.1 | 52.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 27.8 | 15.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 44.7 | 4.5 | 2.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 56.0 | 2.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 23.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 98 | 15 | 3 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| cleanup | 33 | 9 | 1 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| guards | 614 | 21 | 24 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| danger | 522 | 20 | 15 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| concurrency | 6 | 6 | 0 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSHTTP.java` |
| connectivity | 330 | 29 | 12 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` |
| io | 14 | 4 | 0 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| crypto | 0 | 0 | 0 | - |
| ipc | 18 | 4 | 0 | `examples/CA1YCOB3.cbl` |
| time | 10 | 4 | 0 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| serialization | 10 | 4 | 0 | `examples/CA1YCOB3.cbl` |
| regex | 30 | 8 | 1 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| events | 59 | 11 | 2 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| tests | 0 | 0 | 0 | - |
| docs | 423 | 23 | 15 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` |
| debt | 54 | 12 | 1 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| mutation | 1650 | 28 | 47 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` |
| dead_code | 187 | 26 | 3 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` |
| credential | 5 | 2 | 0 | `examples/ca1y.sh` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 9 | 4 | 0 | `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` (Hits: 9)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/ConvertFOP.java` (Hits: 3)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Email.java` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **EmitProperties.java** (`cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java`) — 9 inbound connections
2. **Util.java** (`cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java`) — 6 inbound connections
3. **cics-http.md** (`docs/cics-http.md`) — 2 inbound connections
4. **cics-queue.md** (`docs/cics-queue.md`) — 2 inbound connections
5. **from-an-event-in-the-catalog-manager-application.md** (`docs/from-an-event-in-the-catalog-manager-application.md`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Emit.java** (`cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) — 48 outbound dependencies
2. **Event.java** (`cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web/Event.java`) — 22 outbound dependencies
3. **SUMMARY.md** (`SUMMARY.md`) — 20 outbound dependencies
4. **SUMMARY.md** (`docs/SUMMARY.md`) — 19 outbound dependencies
5. **ConvertFOP.java** (`cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/ConvertFOP.java`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `resolveTokensInKey` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **446.4** | LOC: 727
  * *Intent:* * - The string to search for tokens * - The pattern to use to find tokens * - The properties to use as the lookup table * - The channel to get contain...
- `addPropertiesFromDFHEP_DESCRIPTOR` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **207.1** | LOC: 367
  * *Intent:* /** * Add name / value properties from contents of container DFHEP.DESCRIPTOR and business information items from * containers DFHEP.DATA.nnnnn * * - ...
- `getFileUsingFTP` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **167.3** | LOC: 170
  * *Intent:* * - * - * - * - * - * - */
- `emit` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **63.7** | LOC: 154
  * *Intent:* /** * Emit a message using configuration from a set of properties, and data from the CICS channel. * * - properties to use * - CICS channel * - true i...
- `evaluateFormula` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPAPv1.java`) -> Impact: **62.0** | LOC: 96
  * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more arguments, and the first argument refers to a level...
- `evaluateFormula` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java`) -> Impact: **62.0** | LOC: 96
  * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more arguments, and the first argument refers to a level...
- `evaluateFormula` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java`) -> Impact: **62.0** | LOC: 96
  * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more arguments, and the first argument refers to a level...
- `callAdapters` **(Compute Cores)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **61.1** | LOC: 147
  * *Intent:* /** * Call a set of adapters in a pre-defined sequence providing the properties required by the adapter are present. * * - properties to use */...
- `getHtmlTable` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **59.3** | LOC: 108
  * *Intent:* /** * Return an HTML document containing a table of properties and containers that match the provided regular * expressions. * * - properties to use *...
- `getTextTable` **(Many-Argument Workhorses)** (@ `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java`) -> Impact: **51.8** | LOC: 97
  * *Intent:* /** * Return an text document containing a table of properties and containers that match the provided regular * expressions. * * - properties to use *...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y` | 15 | 3449.04 | 27.03% | 33.83% |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface` | 3 | 1021.62 | 41.96% | 98.82% |
| `examples` | 10 | 106.52 | 5.4% | 0.0% |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe` | 5 | 93.92 | 1.06% | 66.88% |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web` | 3 | 76.44 | 10.08% | 18.93% |
| `docs` | 23 | 51.28 | 0.0% | 0.0% |
| `examples/schemas` | 4 | 42.08 | 0.0% | 0.0% |
| `cics-event-consumer-ca1y/WebContent/WEB-INF` | 2 | 21.04 | 0.0% | 0.0% |
| `__monolith__` | 5 | 15.96 | 0.0% | 0.0% |
| `cics-event-consumer-bundle` | 1 | 10.52 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/ContextInfoType.java` -> **100.0%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` -> **99.9981%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPAPv1.java` -> **99.9257%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/Event.java` -> **99.593%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/ObjectFactory.java` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSHTTP.java` -> **99.9999%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java` -> **99.9994%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSFile.java` -> **99.9992%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web/Event.java` -> **99.9873%** Exposure
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java` -> **99.9801%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` -> **62** Orphaned Functions | **0** Duplicates
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPAPv1.java` -> **36** Orphaned Functions | **0** Duplicates
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java` -> **24** Orphaned Functions | **0** Duplicates
- `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/ContextInfoType.java` -> **14** Orphaned Functions | **0** Duplicates
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `272` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.454)
- **Top Global Matches:** file_cluster_8: 13.454, file_cluster_6: 14.89, file_cluster_4: 21.64
- **Magnitude:** 2101.0 | **LOC:** 3009 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **48**; blast radius 11.995; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 5.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveTokensInKey` **(Many-Argument Workhorses)** (Impact: 446.4)
    * *Intent:* * - The string to search for tokens * - The pattern to use to find tokens * - The properties to use ...
  * `addPropertiesFromDFHEP_DESCRIPTOR` **(Many-Argument Workhorses)** (Impact: 207.1)
    * *Intent:* /** * Add name / value properties from contents of container DFHEP.DESCRIPTOR and business informati...
  * `getFileUsingFTP` **(Many-Argument Workhorses)** (Impact: 167.3)
    * *Intent:* * - * - * - * - * - * - */
  * `emit` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* /** * Emit a message using configuration from a set of properties, and data from the CICS channel. *...
  * `callAdapters` **(Compute Cores)** (Impact: 61.1)
    * *Intent:* /** * Call a set of adapters in a pre-defined sequence providing the properties required by the adap...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 249 instances
* *State Mutation (weighted view):* 795
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 443`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 207`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 297`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 11`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Documentation Blocks `doc: 42`, Immutability (const/readonly/final) `immutability_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.995
  * `Betweenness (structural):` 0.002252 | `Closeness (structural):` 0.013333
  * `Imports (Out-Degree: 14):` com.fasterxml.jackson.databind.ObjectMapper, com.ibm.cics.ca1y.epadapterinterface.*, com.ibm.cics.server.*, com.ibm.cics.server.invocation.CICSProgram, com.ibm.etools.marshall.util.MarshallExternalDecimalUtils, com.ibm.etools.marshall.util.MarshallFloatUtils, com.ibm.etools.marshall.util.MarshallIntegerUtils, com.ibm.etools.marshall.util.MarshallPackedDecimalUtils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.786)
- **Top Global Matches:** file_cluster_12: 7.786, file_cluster_7: 8.084, file_cluster_5: 9.677
- **Magnitude:** 380.16 | **LOC:** 885 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 20.314; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluateFormula` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more a...
  * `wrappedGetNumber` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* /** * wrappedGetNumber */
  * `match` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /** */
  * `evaluateMap` **(Type Conversions)** (Impact: 6.6)
    * *Intent:* /** * evaluateMap */
  * `setEpde__dataname` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 41`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 76`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.314
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.03
  * `Imports (Out-Degree: 0):` com.ibm.etools.marshall.util.*, java.beans.BeanInfo, java.beans.IntrospectionException, java.beans.Introspector, java.beans.PropertyDescriptor, java.lang.reflect.Method
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_12: 8.021, file_cluster_7: 8.091, file_cluster_5: 9.74
- **Magnitude:** 336.24 | **LOC:** 694 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluateFormula` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more a...
  * `setEpde__item` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* /** */
  * `wrappedGetNumber` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* /** * wrappedGetNumber */
  * `match` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /** */
  * `evaluateMap` **(Type Conversions)** (Impact: 6.6)
    * *Intent:* /** * evaluateMap */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 46`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 1):` com.ibm.etools.marshall.util.*, java.beans.BeanInfo, java.beans.IntrospectionException, java.beans.Introspector, java.beans.PropertyDescriptor, java.lang.reflect.Method
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPAPv1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.992)
- **Top Global Matches:** file_cluster_7: 7.992, file_cluster_12: 8.368, file_cluster_5: 9.817
- **Magnitude:** 305.22 | **LOC:** 673 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.981; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluateFormula` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* * The val function returns the value of a field in the model. The val function takes one * or more a...
  * `wrappedGetNumber` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* /** * wrappedGetNumber */
  * `match` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /** */
  * `evaluateMap` **(Type Conversions)** (Impact: 6.6)
    * *Intent:* /** * evaluateMap */
  * `setEpap__strucid` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 50`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 0):` com.ibm.etools.marshall.util.*, java.beans.BeanInfo, java.beans.IntrospectionException, java.beans.Introspector, java.beans.PropertyDescriptor, java.lang.reflect.Method
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.857)
- **Top Global Matches:** file_cluster_5: 9.857, file_cluster_14: 9.891, file_cluster_7: 10.938
- **Magnitude:** 283.12 | **LOC:** 725 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 63.44; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (44.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPropertySummary` **(Compute Cores)** (Impact: 19.3)
    * *Intent:* /** * Summary of property. * */
  * `setPropertyMimeDefault` **(Compute Cores)** (Impact: 11.5)
    * *Intent:* /** * Associate the property with a MIME associated with the provided file name. * * - property key ...
  * `getBusinessInformationItemsValues` **(Generic / Templated Code)** (Impact: 9.7)
    * *Intent:* /** * Get the event business information items and values where the item name matches the provided r...
  * `setPropertyAttachment` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* /** * Associate the property key with an attachment. * * - property key * - attachment to associate ...
  * `setPropertyAlternateName` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /** * Associate the property key with an alternate name. * * - property key * - name */...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 46`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 63.44
  * `Betweenness (structural):` 0.000811 | `Closeness (structural):` 0.12
  * `Imports (Out-Degree: 1):` java.net.FileNameMap, java.net.URLConnection, java.util.Collections, java.util.Enumeration, java.util.Hashtable, java.util.LinkedHashMap, java.util.Map, java.util.Properties...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSHTTP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.334)
- **Top Global Matches:** file_cluster_8: 13.334, file_cluster_6: 14.265, file_cluster_4: 20.858
- **Magnitude:** 166.78 | **LOC:** 380 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (38.6%), Debt Markers (formerly Tech Debt) (17.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 51.5)
  * `getMessageSummary` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* /** * Return a short summary of the contents to be written to the queue. * */
  * `CICSHTTP` **(State Mutators)** (Impact: 1.6)
  * `validForEmission` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Return true if we should attempt to emit * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.HttpClientRequest, com.ibm.cics.server.HttpClientResponse, com.ibm.cics.server.HttpSession, com.ibm.cics.server.IOErrorException, com.ibm.cics.server.TimedOutException, java.net.URI, java.util.logging.Level, java.util.logging.Logger...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.633)
- **Top Global Matches:** file_cluster_7: 7.633, file_cluster_12: 8.255, file_cluster_5: 9.751
- **Magnitude:** 163.28 | **LOC:** 357 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 87.618; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (92.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 9.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHexDump` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /** * Return a string of hexadecimal of byteArray with line separators suitable for trace. * * - byt...
  * `getChunks` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* /** * Return an 2 dimensional array. The first ordinal is the number of chunks * the supplied string...
  * `getChunks` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* /** * Return an 2 dimensional array. The first ordinal is the number of chunks * the supplied byte a...
  * `loadProperties` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* /* * Add name / value properties from the byte array. * * * "<" the string is assumed to be a valid ...
  * `getOptions` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* /** * Extract the command options from a string into an array. * * - String in the form of * "comman...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 87.618
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.100833
  * `Imports (Out-Degree: 0):` com.ibm.cics.server.IsCICS, com.ibm.jzos.RcException, java.io.StringReader, java.util.Arrays, java.util.Date, java.util.Properties, javax.xml.bind.DatatypeConverter, org.apache.commons.io.IOUtils
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/MVSWriteToOperator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.79)
- **Top Global Matches:** file_cluster_8: 9.79, file_cluster_6: 18.323, file_cluster_3: 21.513
- **Magnitude:** 118.24 | **LOC:** 247 | **CtrlFlow:** 44.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 10.981; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.2%), Debt Markers (formerly Tech Debt) (27.2%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDescriptorCode` **(Compute Cores)** (Impact: 43.7)
    * *Intent:* /** * Return an int representing the provided descriptor code. * * - number or string constant repre...
  * `getRouteCode` **(Compute Cores)** (Impact: 40.7)
    * *Intent:* /** * Return an int representing the provided route code. * * - number or string constant representi...
  * `send` **(I/O & Config Routines)** (Impact: 5.3)
  * `getMessageSummary` **(Stateful Encapsulated Methods)** (Impact: 3.6)
    * *Intent:* /** * Return a short summary of the WTO message. * */
  * `MVSWriteToOperator` **(State Mutators)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 0):` com.ibm.jzos.MvsConsole, com.ibm.jzos.WtoConstants, com.ibm.jzos.WtoMessage, java.util.logging.Level, java.util.logging.Logger
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Email.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.047)
- **Top Global Matches:** file_cluster_6: 12.047, file_cluster_4: 13.265, file_cluster_7: 16.725
- **Magnitude:** 117.66 | **LOC:** 367 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Debt Markers (formerly Tech Debt) (30.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 27.7)
    * *Intent:* /** * Send a mail using the information in properties. * * otherwise. */
  * `addAttachments` **(Stateful Encapsulated Methods)** (Impact: 19.1)
    * *Intent:* /** * Add attachments in the properties to the multipart message. * * - The multipart message to add...
  * `addBody` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* /** * Add property mail.content to to the multipart message. * * - The multipart message to add the ...
  * `getMessageSummary` **(Stateful Encapsulated Methods)** (Impact: 5.1)
    * *Intent:* /** * Return a short text summary of the mail. * */
  * `validForEmission` **(Compute Cores)** (Impact: 4.4)
    * *Intent:* /** * Return true if we should attempt to emit * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 2):` java.util.Date, java.util.Enumeration, java.util.logging.Level, java.util.logging.Logger, javax.activation.DataHandler, javax.mail.Authenticator, javax.mail.BodyPart, javax.mail.Message...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSQueue.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.312)
- **Top Global Matches:** file_cluster_8: 14.312, file_cluster_6: 15.304, file_cluster_4: 21.799
- **Magnitude:** 108.78 | **LOC:** 283 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (33.4%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 26.1)
  * `CICSQueue` **(Compute Cores)** (Impact: 21.9)
  * `getMessageSummary` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* /** * Return a short summary of the contents to be written to the queue. * */
  * `validForEmission` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Return true if we should attempt to emit * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 2):` com.ibm.cics.server.*, java.util.Arrays, java.util.logging.Level, java.util.logging.Logger
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSFile.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.863)
- **Top Global Matches:** file_cluster_7: 10.863, file_cluster_12: 11.206, file_cluster_5: 12.005
- **Magnitude:** 86.44 | **LOC:** 209 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 10.252; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.1%), Debt Markers (formerly Tech Debt) (42.7%), Complexity Load (formerly Cognitive Load) (36.3%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 13.8)
  * `CICSFile` **(Defensive Guards)** (Impact: 13.0)
  * `getMessageSummary` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* /** * Return a short summary of the contents to be written to the file. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.*, java.util.logging.Level, java.util.logging.Logger
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/JZOSFile.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.511)
- **Top Global Matches:** file_cluster_8: 13.511, file_cluster_6: 14.339, file_cluster_4: 20.888
- **Magnitude:** 75.92 | **LOC:** 257 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (70.4%), Debt Markers (formerly Tech Debt) (26.3%), Complexity Load (formerly Cognitive Load) (21.5%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 27.9)
  * `getMessageSummary` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* /** * Return a short summary of the contents to be written to the queue. * */
  * `JZOSFile` **(State Mutators)** (Impact: 1.6)
  * `validForEmission` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Return true if we should attempt to emit * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 2):` com.ibm.jzos.ZFile, com.ibm.jzos.ZFileConstants, com.ibm.jzos.ZFileException, java.util.Arrays, java.util.logging.Level, java.util.logging.Logger
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web/Event.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 12.897)
- **Top Global Matches:** file_cluster_1: 12.897, file_cluster_3: 49.573, file_cluster_8: 70.967
- **Magnitude:** 70.9 | **LOC:** 178 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 10.252; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (30.2%), Debt Markers (formerly Tech Debt) (19.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createEvent` **(Many-Argument Workhorses)** (Impact: 37.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.ibm.cics.ca1y.Emit, com.ibm.cics.ca1y.EmitProperties, java.io.StringReader, java.util.Iterator, java.util.List, java.util.ResourceBundle, java.util.logging.Level, java.util.logging.Logger...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/ConvertFOP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.36)
- **Top Global Matches:** file_cluster_7: 9.36, file_cluster_5: 10.239, file_cluster_12: 10.493
- **Magnitude:** 68.22 | **LOC:** 207 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 10.981; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (24.1%), Debt Markers (formerly Tech Debt) (15.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertFOP` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /** * Convert an XML or FO input stream to an output stream based on the specified xslt and target M...
  * `main` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* /** * Minimal test harness to convert a FO file to a PDF using the Java * command line. * * [0] FO f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 0):` java.io.BufferedOutputStream, java.io.File, java.io.FileInputStream, java.io.FileOutputStream, java.io.InputStream, java.io.OutputStream, java.util.Arrays, java.util.List...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/JavaHTTP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.92)
- **Top Global Matches:** file_cluster_8: 12.92, file_cluster_6: 13.547, file_cluster_4: 20.118
- **Magnitude:** 60.7 | **LOC:** 269 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.8%), Guard Balance (formerly Safety Score) (58.0%), Debt Markers (formerly Tech Debt) (28.9%), Complexity Load (formerly Cognitive Load) (17.1%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 23.8)
  * `getMessageSummary` **(Stateful Encapsulated Methods)** (Impact: 3.8)
    * *Intent:* /** * Return a short summary of the contents to be sent to the HTTP server. * */
  * `validForEmission` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* /** * Return true if we should attempt to emit using this class. * */
  * `JavaHTTP` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 1):` java.io.IOException, java.io.InputStream, java.nio.charset.StandardCharsets, java.util.Enumeration, java.util.logging.Level, java.util.logging.Logger, javax.ws.rs.client.Client, javax.ws.rs.client.ClientBuilder...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/ContextInfoType.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.434)
- **Top Global Matches:** file_cluster_11: 5.434, file_cluster_13: 6.571, file_cluster_15: 6.778
- **Magnitude:** 49.42 | **LOC:** 241 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 16.353; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (78.3%), Guard Balance (formerly Safety Score) (52.1%), Connectivity (formerly Api Exposure) (8.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setEventname` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the eventname property. * * allowed object is * {@link String } * */
  * `setUsertag` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the usertag property. * * allowed object is * {@link String } * */
  * `setNetworkapplid` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the networkapplid property. * * allowed object is * {@link String } * */...
  * `setTimestamp` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the timestamp property. * * allowed object is * {@link XMLGregorianCalendar ...
  * `setBindingname` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the bindingname property. * * allowed object is * {@link String } * */...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.353
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.026667
  * `Imports (Out-Degree: 0):` javax.xml.bind.annotation.XmlAccessType, javax.xml.bind.annotation.XmlAccessorType, javax.xml.bind.annotation.XmlElement, javax.xml.bind.annotation.XmlSchemaType, javax.xml.bind.annotation.XmlType, javax.xml.datatype.XMLGregorianCalendar
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/XMPP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_12: 6.986, file_cluster_15: 9.181, file_cluster_11: 9.195
- **Magnitude:** 48.68 | **LOC:** 158 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 10.252; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (66.6%), Dead Code Surface (formerly Dead Code) (56.0%), Guard Balance (formerly Safety Score) (53.7%), Mutation Surface (formerly State Flux) (48.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 9.0)
  * `XMPP` **(Defensive Guards)** (Impact: 3.3)
  * `destroy` **(Interface Declarations)** (Impact: 3.2)
  * `processMessage` **(Parameter Forwarders)** (Impact: 1.9)
  * `getMessageSummary` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 7`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` java.util.Properties, java.util.logging.Level, java.util.logging.Logger, org.jivesoftware.smack.Chat, org.jivesoftware.smack.ChatManager, org.jivesoftware.smack.ConnectionConfiguration, org.jivesoftware.smack.MessageListener, org.jivesoftware.smack.XMPPConnection...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/MVSJob.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.47)
- **Top Global Matches:** file_cluster_12: 7.47, file_cluster_7: 8.53, file_cluster_5: 9.634
- **Magnitude:** 34.48 | **LOC:** 141 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.981; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Debt Markers (formerly Tech Debt) (59.8%), Guard Balance (formerly Safety Score) (57.9%), Complexity Load (formerly Cognitive Load) (25.7%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(I/O & Config Routines)** (Impact: 9.8)
  * `MVSJob` **(State Mutators)** (Impact: 1.6)
  * `validForEmission` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Return true if we should attempt to emit * */
  * `getMessageSummary` **(Encapsulated Accessors)** (Impact: 1.1)
    * *Intent:* /** * Return a short summary of the MVS job. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 1):` com.ibm.jzos.MvsJobSubmitter, java.io.IOException, java.util.Scanner, java.util.StringTokenizer, java.util.logging.Level, java.util.logging.Logger
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/ca1y.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 3.918)
- **Top Global Matches:** file_cluster_7: 3.918, file_cluster_12: 8.136, file_cluster_14: 8.463
- **Magnitude:** 32.54 | **LOC:** 68 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.4%), Complexity Load (formerly Cognitive Load) (54.0%), Connectivity (formerly Api Exposure) (7.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/CA1YCOB3.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.461)
- **Top Global Matches:** file_cluster_11: 6.461, file_cluster_2: 6.983, file_cluster_17: 8.135
- **Magnitude:** 20.88 | **LOC:** 141 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.8%), Connectivity (formerly Api Exposure) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Main-program` **(I/O & Config Routines)** (Impact: 2.0)
  * `Main-program-exit` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* *
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/emailTemplate.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.903)
- **Top Global Matches:** file_cluster_13: 4.903, file_cluster_2: 5.634, file_cluster_17: 6.258
- **Magnitude:** 16.02 | **LOC:** 62 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/book.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.046)
- **Top Global Matches:** file_cluster_2: 2.046, file_cluster_17: 4.905, file_cluster_13: 6.247
- **Magnitude:** 15.36 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/Event.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.465)
- **Top Global Matches:** file_cluster_11: 5.465, file_cluster_13: 6.421, file_cluster_15: 6.851
- **Magnitude:** 15.0 | **LOC:** 100 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 11.995; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.6%), Guard Balance (formerly Safety Score) (50.7%), Mutation Surface (formerly State Flux) (31.0%), Connectivity (formerly Api Exposure) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setContextInfo` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the contextInfo property. * * allowed object is * {@link ContextInfoType } *...
  * `setPayloadData` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Sets the value of the payloadData property. * * allowed object is * {@link PayloadDataType } *...
  * `getContextInfo` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* /** * Gets the value of the contextInfo property. * * possible object is * {@link ContextInfoType } ...
  * `getPayloadData` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* /** * Gets the value of the payloadData property. * * possible object is * {@link PayloadDataType } ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013333
  * `Imports (Out-Degree: 0):` javax.xml.bind.annotation.XmlAccessType, javax.xml.bind.annotation.XmlAccessorType, javax.xml.bind.annotation.XmlElement, javax.xml.bind.annotation.XmlRootElement, javax.xml.bind.annotation.XmlType
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/ConvertXML.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.113)
- **Top Global Matches:** file_cluster_7: 9.113, file_cluster_5: 9.221, file_cluster_14: 9.87
- **Magnitude:** 12.56 | **LOC:** 72 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 10.981; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Debt Markers (formerly Tech Debt) (37.8%), Dead Code Surface (formerly Dead Code) (20.4%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertXSLT` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* /** * Convert an XML input stream to an output stream based on an XSLT. * */ //public static boolean...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017778
  * `Imports (Out-Degree: 0):` java.io.StringReader, java.io.StringWriter, java.util.Arrays, java.util.List, java.util.Properties, javax.xml.transform.Transformer, javax.xml.transform.TransformerFactory, javax.xml.transform.stream.StreamResult...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/package-info.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.673)
- **Top Global Matches:** file_cluster_13: 4.673, file_cluster_2: 6.019, file_cluster_17: 7.113
- **Magnitude:** 11.04 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/EPDEv1.java` (JAVA) | Magnitude: 336.24 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 402), Variable Declarations (core_var_decl: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 91), snake_case Names (design_snake_case: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitAdapter.java` (JAVA) | Magnitude: 3.18 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` (JAVA) | Magnitude: 283.12 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 284), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 65), Branches & Conditionals (branch: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/ConvertXML.java` (JAVA) | Magnitude: 12.56 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 9), Variable Declarations (core_var_decl: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` -> **Severity: 0.081** (Bridge: 0.0008 * Flux: 99.925%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` -> **Severity: 10.098** (Embedded: 0.12 * Error Risk: 84.1525%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java` -> **Severity: 7.464** (Embedded: 0.1008 * Error Risk: 74.0252%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` -> **Severity: 1.965** (Embedded: 0.03 * Error Risk: 65.4978%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/xmlns/prod/cics/events/cbe/PayloadDataType.java` -> **Severity: 1.44** (Embedded: 0.0267 * Error Risk: 53.9915%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSQueue.java` -> **Severity: 1.422** (Embedded: 0.0178 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/XMPP.java` -> **Severity: 1025.2** (Blast Radius: 10.252 * Doc Risk: 100.0%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web/Event.java` -> **Severity: 1025.2** (Blast Radius: 10.252 * Doc Risk: 100.0%)
- `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/web/EventConfig.java` -> **Severity: 1025.2** (Blast Radius: 10.252 * Doc Risk: 100.0%)
- `examples/CA1YCOB1.cbl` -> **Severity: 1025.2** (Blast Radius: 10.252 * Doc Risk: 100.0%)
- `examples/CA1YCOB2.cbl` -> **Severity: 1025.2** (Blast Radius: 10.252 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `7` files carry mainframe facts -- `6` call sites, `0` dataset bindings, `44` record items.

- **CICS operations:** `40` EXEC CICS operations naming a resource (`4` CHANNEL, `26` CONTAINER, `4` FILE, `6` QUEUE); verb, direction, VALUE-resolved name and INTO/FROM record in `cics_resource_data`.

### `examples/CA1YCOB3.cbl` (COBOL)
- **Calls:** `LINK CA1Y`
- **Record layouts (11 items):** `CONFIG (7)`, `WORKAREA (3)`, `CR (1)`
- **CICS operations:** `CONTAINER CA1Y (write)`, `CONTAINER TO (write)`, `CONTAINER SUBJECT (write)`, `CONTAINER CONTENT (write)`, `CONTAINER ATTACH1 (write)`, `CHANNEL CA1Y (pass)`
- **Compiler options:** `arith(extend)`, `trunc(bin)`
- **Data moves:** 41 (MOVE 5, STRING 36); most-fed items `WORKAREA-DATA`

### `examples/CA1YCOB4.cbl` (COBOL)
- **Calls:** `LINK CA1Y`
- **Record layouts (14 items):** `CONFIG (5)`, `PDF-DOC (4)`, `RESPONSE (4)`, `CR (1)`
- **CICS operations:** `CONTAINER CA1Y (write)`, `CHANNEL MyChannel (pass)`, `CONTAINER CA1YRESPONSE (read)`, `CONTAINER PDF (read)`
- **Compiler options:** `arith(extend)`, `trunc(bin)`
- **Data moves:** 14 (STRING 14); most-fed items `CONFIG-DATA`

### `examples/CA1YCOB2.cbl` (COBOL)
- **Calls:** `LINK CA1Y`
- **Record layouts (6 items):** `CONFIG (5)`, `CR (1)`
- **CICS operations:** `CONTAINER CA1Y (write)`, `CHANNEL MyChannel (pass)`
- **Compiler options:** `arith(extend)`, `trunc(bin)`
- **Data moves:** 20 (STRING 20); most-fed items `CONFIG-DATA`

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Emit.java` (JAVA)
- **Calls:** `LINK onfailure`, `LINK "DFHJSON"`, `LINK options[0]`
- **CICS operations:** `CHANNEL CA1Y (pass)`, `CONTAINER entry.getValue()? (write)`, `CONTAINER CA1Y (write)`, `CONTAINER CA1YRESPONSE (write)`, `CONTAINER DFHEP.ADAPTER (write)`, `CONTAINER DFHEP.DESCRIPTOR (write)`, `CONTAINER DFHEP.DATA.* (write)`, `CONTAINER DFHEP.ADAPTPARM (write)`, `CONTAINER DFHEP.CONTEXT (write)`, `CONTAINER CA1Y-TRANSFORM-I (write)`, `CONTAINER CA1Y-TRANSFORM-O (write)`, `CONTAINER DFHJSON-DATA (write)` … (+3 more)

### `examples/CA1YCOB1.cbl` (COBOL)
- **Record layouts (13 items):** `CHANNEL-INFO (4)`, `CUSTOMER (4)`, `ORDER-PLACED (4)`, `EVENT (1)`
- **CICS operations:** `CONTAINER Customer (write)`, `CONTAINER Order (write)`
- **Compiler options:** `arith(extend)`, `trunc(bin)`

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSQueue.java` (JAVA)
- **CICS operations:** `QUEUE props.getProperty(QUEUE)? (write)`

### `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSFile.java` (JAVA)
- **CICS operations:** `FILE props.getProperty(FILE)? (write)`

- **Mainframe skeleton completeness:** 33% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: CSD extract (DFHCSDUP LIST / CICSPlex SM), or the web / API layer that LINKs it (4 gaps); application programs (source or load-module list) (3 gaps).

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1325 call pairs -- scoped 17.9%, unique 1.1%, ambiguous 4.9%, external 76.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 1324 | 17.9% | 1.1% | 4.9% | 76.1% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 28 source files by call graph, 0 headers by include count, 48 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/EmitProperties.java` | 9 | 28 | 11 |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/Util.java` | 6 | 17 | 10 |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/epadapterinterface/Epde_epde__item.java` | 2 | 3 | 2 |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSHTTP.java` | 1 | 1 | 1 |
| `cics-event-consumer-ca1y/src/main/java/com/ibm/cics/ca1y/CICSQueue.java` | 1 | 1 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.apache.commons.io | 3 | 5 | 0 |
| com.fasterxml | 1 | 1 | 0 |
| org.apache.commons.lang3 | 1 | 1 | 0 |
| org.apache.commons.net | 1 | 5 | 0 |
| org.apache.fop | 1 | 4 | 0 |
| org.apache.http | 1 | 1 | 0 |
| org.jivesoftware | 1 | 8 | 0 |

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
