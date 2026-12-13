# ARCHITECTURAL_BRIEF: cics-java-jcics-samples
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cicsdev/cics-java-jcics-samples.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 82 analyzed artifact(s), 2087 LOC.
- **Load-bearing artifact:** `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` -- 15 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` at magnitude 60.08 (structural weight, not risk).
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
| Total Artifacts | 207 |
| Analyzed Artifacts (Scanned) | 82 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 125 |
| Total LOC | 2087 |
| Volatility Index | 0.012 |
| % Scanned of codebase = | 39.6% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4372 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.432 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0656 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 37 | 1892 | 45.1% |
| MARKDOWN | 18 | 0 | 22.0% |
| PLAINTEXT | 12 | 0 | 14.6% |
| XML | 12 | 0 | 14.6% |
| COBOL | 2 | 164 | 2.4% |
| JCL | 1 | 31 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 82 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 51%, Large Core Modules 26%, Large Core Modules (2) 11%, Encapsulated Accessors Files 7%, Large Core Modules (3) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 52 | 63.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 30 | 36.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 125*

**Composition by Extension & Reason:**
- `no_extension`: 31x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.program`: 27x Excluded (Unsupported Extension: '.program')
- `.transaction`: 27x Excluded (Unsupported Extension: '.transaction')
- `.prefs`: 22x Excluded (ignored directory: .settings)
- `.osgibundle`: 6x Excluded (Unsupported Extension: '.osgibundle')
- `.mf`: 6x Excluded (Unsupported Extension: '.MF')
- `.jar`: 4x Excluded (Explicitly Denied Extension: '.jar')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 85.4 | 5.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 57.8 | 26.6 | 39.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 68.2 | 22.0 | 25.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 2.7 | 2.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 58.4 | 5.1 | 3.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.5 | 11.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1 | 1 | 0 | `projects/com.ibm.cicsdev.terminal/src/com/ibm/cicsdev/terminal/TerminalExample1.java` |
| cleanup | 6 | 5 | 0 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` |
| guards | 287 | 27 | 13 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` |
| danger | 93 | 22 | 3 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` |
| concurrency | 1 | 1 | 0 | `projects/com.ibm.cicsdev.serialize/src/com/ibm/cicsdev/serialize/SerializeExample1.java` |
| connectivity | 125 | 38 | 5 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` |
| io | 1 | 1 | 0 | `etc/VSAM/DEFVSAM.jcl` |
| crypto | 0 | 0 | 0 | - |
| ipc | 6 | 2 | 0 | `src/Cobol/EDUCHAN.cbl` |
| time | 10 | 5 | 0 | `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEC01.java` |
| serialization | 1 | 1 | 0 | `src/Cobol/EDUCHAN.cbl` |
| regex | 0 | 0 | 0 | - |
| events | 2 | 1 | 0 | `etc/VSAM/DEFVSAM.jcl` |
| tests | 0 | 0 | 0 | - |
| docs | 186 | 37 | 7 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` |
| debt | 3 | 2 | 0 | `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEduchan.java` |
| mutation | 503 | 39 | 20 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` |
| dead_code | 40 | 32 | 1 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 2 | 1 | 0 | `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `etc/VSAM/DEFVSAM.jcl` (Hits: 1)
- `MAINTAINERS.md` (Hits: 0)
- `README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **StockPartHelper.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java`) — 15 inbound connections
2. **VsamExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/VsamExampleCommon.java`) — 14 inbound connections
3. **KsdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java`) — 6 inbound connections
4. **RrdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java`) — 5 inbound connections
5. **EsdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **KsdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java`) — 16 outbound dependencies
2. **EsdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java`) — 13 outbound dependencies
3. **RrdsExampleCommon.java** (`projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java`) — 13 outbound dependencies
4. **README.md** (`README.md`) — 12 outbound dependencies
5. **LinkProg3.java** (`projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEduchan.java`) -> Impact: **19.8** | LOC: 57
  * *Intent:* /** * Main entry point to a CICS OSGi program. * * The fully qualified name of this class should be added to the * CICS-MainClass entry in the parent ...
- `main` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java`) -> Impact: **11.3** | LOC: 84
  * *Intent:* /** * Main entry point to a CICS OSGi program. * This can be called via a LINK or a 3270 attach. * * The fully qualified name of this class should be ...
- `main` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.serialize/src/com/ibm/cicsdev/serialize/SerializeExample1.java`) -> Impact: **10.4** | LOC: 67
  * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the CICS-MainClass entry in * the parent OSGi bundle's...
- `MAIN-PROCESSING` **(I/O & Config Routines)** (@ `src/Cobol/EDUCHAN.cbl`) -> Impact: **10.4** | LOC: 87
  * *Intent:* * -----------------------------------------------------------
- `main` **(I/O & Config Routines)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExample5.java`) -> Impact: **8.9** | LOC: 64
  * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the CICS-MainClass entry in * the parent OSGi bundle's...
- `main` **(I/O & Config Routines)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExample5.java`) -> Impact: **8.6** | LOC: 58
  * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the CICS-MainClass entry in * the parent OSGi bundle's...
- `browse` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java`) -> Impact: **8.0** | LOC: 56
  * *Intent:* /** * Provides an example of browsing a VSAM KSDS dataset. * * */
- `deleteRecord` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java`) -> Impact: **8.0** | LOC: 76
  * *Intent:* /** * Provides a simple example of deleting a single record from a VSAM KSDS file. * * * identified by the specified key before it was deleted. */
- `deleteRecord` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java`) -> Impact: **7.9** | LOC: 73
  * *Intent:* /** * Provides a simple example of deleting a single record from a VSAM RRDS file. * * * identified by the specified key before it was deleted. */
- `browse` **(Defensive Guards)** (@ `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java`) -> Impact: **7.8** | LOC: 52
  * *Intent:* /** * Provides an example of browsing a VSAM ESDS dataset. * * */

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq` | 5 | 119.92 | 8.89% | 23.49% |
| `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link` | 6 | 118.86 | 4.86% | 25.67% |
| `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq` | 4 | 97.8 | 9.3% | 21.74% |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds` | 6 | 95.62 | 1.61% | 42.82% |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds` | 6 | 93.12 | 2.02% | 31.46% |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds` | 6 | 78.6 | 2.07% | 42.6% |
| `src/Cobol` | 2 | 50.68 | 65.26% | 13.37% |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam` | 2 | 46.12 | 0.0% | 0.0% |
| `projects/com.ibm.cicsdev.serialize/src/com/ibm/cicsdev/serialize` | 1 | 28.12 | 10.81% | 23.43% |
| `projects/com.ibm.cicsdev.terminal/src/com/ibm/cicsdev/terminal` | 1 | 23.08 | 8.21% | 34.34% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` -> **68.1542%** Exposure
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` -> **66.8188%** Exposure
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg1.java` -> **37.7541%** Exposure
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg2.java` -> **37.7541%** Exposure
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEC01.java` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample3.java` -> **99.9932%** Exposure
- `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample3.java` -> **99.9914%** Exposure
- `src/Cobol/EDUCHAN.cbl` -> **99.0149%** Exposure
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg2.java` -> **97.3403%** Exposure
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java` -> **97.0538%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` -> **6** Orphaned Functions | **0** Duplicates
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` -> **4** Orphaned Functions | **0** Duplicates
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg1.java` -> **1** Orphaned Functions | **0** Duplicates
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg2.java` -> **1** Orphaned Functions | **0** Duplicates
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `229` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.027)
- **Top Global Matches:** file_cluster_11: 6.027, file_cluster_15: 6.756, file_cluster_2: 7.266
- **Magnitude:** 60.08 | **LOC:** 389 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 23.179; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (68.2%), Mutation Surface (formerly State Flux) (44.4%), Guard Balance (formerly Safety Score) (38.7%), Connectivity (formerly Api Exposure) (5.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deleteRecord` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* /** * Provides a simple example of deleting a single record from a VSAM RRDS file. * * * identified ...
  * `browse` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* /** * Provides an example of browsing a VSAM RRDS dataset. * * */
  * `updateRecord` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* /** * Provides a simple example of updating a single record in a VSAM RRDS file. * * This method use...
  * `addRecord` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* /** * Provides a simple example of adding a record to a VSAM RRDS file. * */
  * `emptyFile` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* /** * Loops through all the records in the file, deleting them as we go. * Not expected to be very u...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.179
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.061728
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DuplicateRecordException, com.ibm.cics.server.EndOfFileException, com.ibm.cics.server.InvalidRequestException, com.ibm.cics.server.RRDS, com.ibm.cics.server.RRDS_Browse, com.ibm.cics.server.RecordHolder, com.ibm.cics.server.RecordNotFoundException...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.993)
- **Top Global Matches:** file_cluster_11: 5.993, file_cluster_15: 6.78, file_cluster_2: 7.259
- **Magnitude:** 51.12 | **LOC:** 362 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 25.104; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.2%), Mutation Surface (formerly State Flux) (31.8%), Connectivity (formerly Api Exposure) (31.2%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `browse` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /** * Provides an example of browsing a VSAM KSDS dataset. * * */
  * `deleteRecord` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /** * Provides a simple example of deleting a single record from a VSAM KSDS file. * * * identified ...
  * `updateRecord` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* /** * Provides a simple example of updating a single record in a VSAM KSDS file. * * This method use...
  * `readRecord` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* /** * Provides a simple example of reading a single record from a VSAM KSDS file. * * * identified b...
  * `addRecord` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* /** * Provides a simple example of adding a record to a VSAM KSDS file. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.104
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.074074
  * `Imports (Out-Degree: 2):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DuplicateRecordException, com.ibm.cics.server.EndOfFileException, com.ibm.cics.server.InvalidRequestException, com.ibm.cics.server.KSDS, com.ibm.cics.server.KeyHolder, com.ibm.cics.server.KeyedFileBrowse, com.ibm.cics.server.RecordHolder...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.035)
- **Top Global Matches:** file_cluster_11: 6.035, file_cluster_15: 6.786, file_cluster_2: 7.948
- **Magnitude:** 41.84 | **LOC:** 235 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **4**; blast radius 58.877; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Connectivity (formerly Api Exposure) (58.4%), Guard Balance (formerly Safety Score) (56.3%), Test Surface (formerly Verification) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* /** * Generate a StockPart object which contains random, but valid data. * */
  * `generateDescription` **(I/O & Config Routines)** (Impact: 2.1)
    * *Intent:* /** * Generates a description for a random part using the arrays of constants * {@link #SIZE}, {@lin...
  * `getKey` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* /** * Extracts the key from the supplied {@link StockPart} instance as * a byte array, suitable for ...
  * `getKey` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* /** * Extracts the key from the supplied part ID, which represents a * {@link StockPart} instance, a...
  * `generateKey` **(Interface Declarations)** (Impact: 1.7)
    * *Intent:* /** * Generates a random key. * */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 58.877
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.185185
  * `Imports (Out-Degree: 0):` com.ibm.cicsdev.bean.StockPart, java.math.BigDecimal, java.util.Calendar, java.util.concurrent.ThreadLocalRandom
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample3.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.614)
- **Top Global Matches:** file_cluster_15: 6.614, file_cluster_2: 6.629, file_cluster_11: 6.905
- **Magnitude:** 40.3 | **LOC:** 161 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 16.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (57.0%), Debt Markers (formerly Tech Debt) (25.5%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* /** * Read of byte[] data from a TSQ. */
  * `writeToQueue` **(I/O & Config Routines)** (Impact: 3.7)
    * *Intent:* /** * Write of byte[] data to a TSQ. */
  * `main` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
  * `TSQExample3` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.761
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.012346
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.ItemHolder, com.ibm.cics.server.TSQ, com.ibm.cics.server.TSQType, com.ibm.cics.server.Task, com.ibm.cicsdev.bean.TsqRecord, java.text.MessageFormat
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.971)
- **Top Global Matches:** file_cluster_11: 5.971, file_cluster_15: 6.879, file_cluster_2: 7.535
- **Magnitude:** 39.7 | **LOC:** 269 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 19.97; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (66.8%), Guard Balance (formerly Safety Score) (40.3%), Mutation Surface (formerly State Flux) (38.2%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `browse` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* /** * Provides an example of browsing a VSAM ESDS dataset. * * */
  * `updateRecord` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* /** * Provides a simple example of updating a single record in a VSAM ESDS file. * * This method use...
  * `addRecord` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* /** * Provides a simple example of adding a record to a VSAM ESDS file. * * */
  * `readRecord` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* /** * Provides a simple example of reading a single record from a VSAM ESDS file. * * * identified b...
  * `EsdsExampleCommon` **(Interface Declarations)** (Impact: 1.3)
    * *Intent:* /** * Constructor to initialise the reference to the sample file. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.97
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DuplicateRecordException, com.ibm.cics.server.ESDS, com.ibm.cics.server.ESDS_Browse, com.ibm.cics.server.EndOfFileException, com.ibm.cics.server.InvalidRequestException, com.ibm.cics.server.RecordHolder, com.ibm.cics.server.RecordNotFoundException...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample3.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.786)
- **Top Global Matches:** file_cluster_15: 5.786, file_cluster_11: 7.014, file_cluster_2: 7.217
- **Magnitude:** 39.06 | **LOC:** 153 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.6%), Debt Markers (formerly Tech Debt) (26.3%), Complexity Load (formerly Cognitive Load) (21.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* /** * Read of byte[] data from a TDQ. */
  * `writeToQueue` **(I/O & Config Routines)** (Impact: 3.7)
    * *Intent:* /** * Write of byte[] data to the instance TDQ. */
  * `main` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* /** * Main entry point to this CICS Java program. */
  * `TDQExample3` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DataHolder, com.ibm.cics.server.TDQ, com.ibm.cics.server.Task, com.ibm.cicsdev.bean.TdqRecord, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.585)
- **Top Global Matches:** file_cluster_12: 7.585, file_cluster_7: 7.873, file_cluster_5: 8.89
- **Magnitude:** 37.9 | **LOC:** 216 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Guard Balance (formerly Safety Score) (56.3%), Debt Markers (formerly Tech Debt) (19.0%), Complexity Load (formerly Cognitive Load) (17.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 11.3)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * This can be called via a LINK or a 3270 attach. * *...
  * `buildChannel` **(Stateful Encapsulated Methods)** (Impact: 2.2)
    * *Intent:* /** * Build channel and populate with simple char container with string data. * */
  * `linkProg` **(Encapsulated Accessors)** (Impact: 1.9)
    * *Intent:* /** * LINK to the CICS program. * */
  * `LinkProg3` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` com.ibm.cics.server.CCSIDErrorException, com.ibm.cics.server.Channel, com.ibm.cics.server.ChannelErrorException, com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.CodePageErrorException, com.ibm.cics.server.Container, com.ibm.cics.server.ContainerErrorException, com.ibm.cics.server.InvalidRequestException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEduchan.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.813)
- **Top Global Matches:** file_cluster_12: 6.813, file_cluster_16: 9.185, file_cluster_7: 9.329
- **Magnitude:** 35.94 | **LOC:** 184 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 9.06; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.7%), Mutation Surface (formerly State Flux) (28.2%), Debt Markers (formerly Tech Debt) (21.7%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 19.8)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The fully qualified name of this class should be ...
  * `buildRcContainer` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* /** * Build a BIT container from an int and put into a CICS container in the channel. * */
  * `ReturnCode` **(Encapsulated Accessors)** (Impact: 1.6)
  * `getNumVal` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` com.ibm.cics.server.CCSIDErrorException, com.ibm.cics.server.Channel, com.ibm.cics.server.ChannelErrorException, com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.CodePageErrorException, com.ibm.cics.server.Container, com.ibm.cics.server.ContainerErrorException, com.ibm.cics.server.InvalidRequestException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Cobol/EDUCHAN.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.661)
- **Top Global Matches:** file_cluster_11: 6.661, file_cluster_2: 7.156, file_cluster_15: 7.589
- **Magnitude:** 32.74 | **LOC:** 173 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 12.91; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Complexity Load (formerly Cognitive Load) (85.4%), Guard Balance (formerly Safety Score) (53.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MAIN-PROCESSING` **(I/O & Config Routines)** (Impact: 10.4)
    * *Intent:* * -----------------------------------------------------------
  * `RESP-ERROR` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* * -----------------------------------------------------------
  * `ABEND-ROUTINE` **(I/O & Config Routines)** (Impact: 1.1)
    * *Intent:* * ----------------------------------------------------------- * Abnormal end * ---------------------...
  * `END-PGM` **(I/O & Config Routines)** (Impact: 1.1)
    * *Intent:* * ----------------------------------------------------------- * Finish * ---------------------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012346
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample2.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_15: 7.166, file_cluster_2: 7.586, file_cluster_11: 7.663
- **Magnitude:** 28.14 | **LOC:** 162 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.1%), Guard Balance (formerly Safety Score) (45.9%), Debt Markers (formerly Tech Debt) (24.8%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* /** * Simple read of string data from a TSQ. */
  * `writeToQueue` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* /** * Write of Java string data to a TSQ. */
  * `main` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
  * `TSQExample2` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.ItemHolder, com.ibm.cics.server.TSQ, com.ibm.cics.server.TSQType, com.ibm.cics.server.Task, java.io.UnsupportedEncodingException, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.serialize/src/com/ibm/cicsdev/serialize/SerializeExample1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.43)
- **Top Global Matches:** file_cluster_16: 5.43, file_cluster_15: 7.644, file_cluster_2: 7.952
- **Magnitude:** 28.12 | **LOC:** 181 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.06; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.9%), Guard Balance (formerly Safety Score) (44.6%), Debt Markers (formerly Tech Debt) (23.4%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
  * `acquireLock` **(Stateful Encapsulated Methods)** (Impact: 2.4)
    * *Intent:* /** * Attempts to acquire the shared resource lock. This method calls the * {@link NameResource#enqu...
  * `randomSleep` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* /** * Sleep this thread for a random interval. */
  * `doUpdate` **(Encapsulated Accessors)** (Impact: 1.2)
    * *Intent:* /** * Provides a dummy method to represent an update of some shared application * resource. * * give...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.LengthErrorException, com.ibm.cics.server.NameResource, com.ibm.cics.server.ResourceUnavailableException, com.ibm.cics.server.Task, java.util.concurrent.ThreadLocalRandom
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample2.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.132)
- **Top Global Matches:** file_cluster_15: 6.132, file_cluster_11: 7.564, file_cluster_13: 7.845
- **Magnitude:** 26.8 | **LOC:** 154 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.8%), Guard Balance (formerly Safety Score) (45.2%), Debt Markers (formerly Tech Debt) (25.5%), Complexity Load (formerly Cognitive Load) (7.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* /** * Simple read of string data from a TDQ. */
  * `writeToQueue` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* /** * Write some sample data to the instance TDQ. */
  * `main` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* /** * Main entry point to this CICS Java program. */
  * `TDQExample2` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DataHolder, com.ibm.cics.server.TDQ, com.ibm.cics.server.Task, java.io.UnsupportedEncodingException, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.877)
- **Top Global Matches:** file_cluster_15: 6.877, file_cluster_2: 7.353, file_cluster_11: 7.379
- **Magnitude:** 24.7 | **LOC:** 134 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.6%), Guard Balance (formerly Safety Score) (49.1%), Debt Markers (formerly Tech Debt) (33.6%), Complexity Load (formerly Cognitive Load) (8.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(I/O & Config Routines)** (Impact: 3.3)
    * *Intent:* /** * Simple read of string data from a TSQ. */
  * `writeToQueue` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* /** * Write of Java string data to a TSQ. */
  * `main` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
  * `TSQExample1` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.ItemHolder, com.ibm.cics.server.TSQ, com.ibm.cics.server.TSQType, com.ibm.cics.server.Task, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.001)
- **Top Global Matches:** file_cluster_15: 6.001, file_cluster_11: 7.413, file_cluster_13: 7.805
- **Magnitude:** 23.36 | **LOC:** 126 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.4%), Guard Balance (formerly Safety Score) (48.4%), Debt Markers (formerly Tech Debt) (35.1%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromQueue` **(I/O & Config Routines)** (Impact: 3.2)
    * *Intent:* /** * Simple read of string data from a TDQ. */
  * `writeToQueue` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* /** * Write some sample data to the instance TDQ. */
  * `main` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* /** * Main entry point to this CICS Java program. */
  * `TDQExample1` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DataHolder, com.ibm.cics.server.TDQ, com.ibm.cics.server.Task, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.terminal/src/com/ibm/cicsdev/terminal/TerminalExample1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.277)
- **Top Global Matches:** file_cluster_7: 7.277, file_cluster_12: 7.459, file_cluster_5: 7.877
- **Magnitude:** 23.08 | **LOC:** 127 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 9.06; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.5%), Guard Balance (formerly Safety Score) (57.8%), Debt Markers (formerly Tech Debt) (34.3%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* /** * Main entry point to a CICS OSGi program. */
  * `getTerminalString` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* /** * Verifies the current task is associated with a terminal and then * receives the input data. Th...
  * `parseTerminalString` **(Stateful Encapsulated Methods)** (Impact: 3.6)
    * *Intent:* /** * Breaks down the input string into */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.DataHolder, com.ibm.cics.server.EndOfChainIndicatorException, com.ibm.cics.server.Task, com.ibm.cics.server.TerminalPrincipalFacility, java.util.ArrayList, java.util.List, java.util.StringTokenizer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg2.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.279)
- **Top Global Matches:** file_cluster_16: 5.279, file_cluster_2: 7.301, file_cluster_11: 7.57
- **Magnitude:** 19.56 | **LOC:** 128 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Guard Balance (formerly Safety Score) (52.0%), Debt Markers (formerly Tech Debt) (37.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 3.3)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * This can be called via a LINK or a 3270 attach. * *...
  * `linkProg` **(Stateful Encapsulated Methods)** (Impact: 2.0)
    * *Intent:* /** * Link to the CICS COBOL program and catch any errors from CICS. * */
  * `buildCommarea` **(Encapsulated Accessors)** (Impact: 1.7)
    * *Intent:* /** * Build the commarea using the supplied JZOS wrapper * and set the input fields as required. * *...
  * `LinkProg2` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.Program, com.ibm.cics.server.Task, com.ibm.cicsdev.bean.JZOSCommareaWrapper, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample4.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_15: 6.788, file_cluster_2: 7.253, file_cluster_11: 7.305
- **Magnitude:** 18.7 | **LOC:** 130 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (70.5%), Guard Balance (formerly Safety Score) (46.0%), Debt Markers (formerly Tech Debt) (33.6%), Complexity Load (formerly Cognitive Load) (5.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateQueue` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* /** * Browses through a queue created by {@link TSQExample3} and updates each record. * * Each item ...
  * `main` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
  * `TSQExample4` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * * be manipulating in this example. ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.ItemErrorException, com.ibm.cics.server.ItemHolder, com.ibm.cics.server.TSQ, com.ibm.cics.server.TSQType, com.ibm.cics.server.Task, com.ibm.cicsdev.bean.TsqRecord
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Cobol/EC01.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.757)
- **Top Global Matches:** file_cluster_11: 5.757, file_cluster_2: 6.542, file_cluster_15: 7.347
- **Magnitude:** 17.94 | **LOC:** 119 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 12.91; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.5%), Guard Balance (formerly Safety Score) (52.3%), Complexity Load (formerly Cognitive Load) (45.2%), Debt Markers (formerly Tech Debt) (26.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `A-CONTROL` **(I/O & Config Routines)** (Impact: 4.7)
    * *Intent:* ********************
  * `ZZX-CICS-ERROR-ROUTINE` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* ********************************
  * `ZZX-EXIT` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012346
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExample5.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_0: 7.125, file_cluster_15: 7.235, file_cluster_2: 7.258
- **Magnitude:** 17.52 | **LOC:** 103 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.1%), Guard Balance (formerly Safety Score) (53.8%), Debt Markers (formerly Tech Debt) (37.8%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 8.9)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` com.ibm.cics.server.Task, com.ibm.cicsdev.bean.StockPart, com.ibm.cicsdev.vsam.StockPartHelper, java.util.List
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExample5.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.129)
- **Top Global Matches:** file_cluster_0: 7.129, file_cluster_2: 7.189, file_cluster_15: 7.189
- **Magnitude:** 17.24 | **LOC:** 97 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.1%), Guard Balance (formerly Safety Score) (53.8%), Debt Markers (formerly Tech Debt) (37.8%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` com.ibm.cics.server.Task, com.ibm.cicsdev.bean.StockPart, com.ibm.cicsdev.vsam.StockPartHelper, java.util.List
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg1.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.302)
- **Top Global Matches:** file_cluster_16: 6.302, file_cluster_15: 8.215, file_cluster_17: 8.311
- **Magnitude:** 13.04 | **LOC:** 123 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.0%), Debt Markers (formerly Tech Debt) (37.8%), Mutation Surface (formerly State Flux) (23.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * This can be called via a LINK or a 3270 attach. * *...
  * `linkProg` **(Stateful Encapsulated Methods)** (Impact: 2.2)
    * *Intent:* /** * Link to the CICS COBOL program catching any errors from CICS * The invoked CICS progra will re...
  * `LinkProg1` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* /** * Constructor used to pass data to superclass constructor. * */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` com.ibm.cics.server.CicsConditionException, com.ibm.cics.server.InvalidRequestException, com.ibm.cics.server.Program, com.ibm.cics.server.Task, java.io.UnsupportedEncodingException, java.text.MessageFormat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExample5.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.057)
- **Top Global Matches:** file_cluster_0: 7.057, file_cluster_2: 7.229, file_cluster_15: 7.267
- **Magnitude:** 12.6 | **LOC:** 95 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.7%), Mutation Surface (formerly State Flux) (40.1%), Debt Markers (formerly Tech Debt) (37.8%), Complexity Load (formerly Cognitive Load) (4.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* /** * Main entry point to a CICS OSGi program. * * The FQ name of this class should be added to the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` com.ibm.cics.server.Task, com.ibm.cicsdev.bean.StockPart, com.ibm.cicsdev.vsam.StockPartHelper, java.util.List
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link.cicsbundle/META-INF/cics.xml` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.link.resources.cicsbundle/META-INF/cics.xml` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `projects/com.ibm.cicsdev.serialize.cicsbundle/META-INF/cics.xml` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.06
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExample5.java` (JAVA) | Magnitude: 17.24 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), snake_case Names (design_snake_case: 6)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExample5.java` (JAVA) | Magnitude: 17.52 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample3.java` (JAVA) | Magnitude: 40.3 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 13), State Mutation (state_mutation: 10)
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEC01.java` (JAVA) | Magnitude: 6.52 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Documentation Blocks (doc: 6), Variable Declarations (core_var_decl: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample3.java` -> **Severity: 0.015** (Bridge: 0.0002 * Flux: 99.9932%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` -> **Severity: 0.007** (Bridge: 0.0002 * Flux: 44.3718%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` -> **Severity: 0.006** (Bridge: 0.0002 * Flux: 38.2252%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` -> **Severity: 0.005** (Bridge: 0.0002 * Flux: 31.8088%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` -> **Severity: 10.433** (Embedded: 0.1852 * Error Risk: 56.3383%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` -> **Severity: 2.906** (Embedded: 0.0741 * Error Risk: 39.229%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` -> **Severity: 2.388** (Embedded: 0.0617 * Error Risk: 38.68%)
- `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` -> **Severity: 1.988** (Embedded: 0.0494 * Error Risk: 40.2639%)
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProgCommon.java` -> **Severity: 1.862** (Embedded: 0.037 * Error Risk: 50.2857%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/Cobol/EC01.cbl` -> **Severity: 1291.0** (Blast Radius: 12.91 * Doc Risk: 100.0%)
- `src/Cobol/EDUCHAN.cbl` -> **Severity: 1291.0** (Blast Radius: 12.91 * Doc Risk: 100.0%)
- `etc/VSAM/DEFVSAM.jcl` -> **Severity: 866.589** (Blast Radius: 9.06 * Doc Risk: 95.65%)
- `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEduchan.java` -> **Severity: 388.285** (Blast Radius: 9.06 * Doc Risk: 42.8571%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `19` files carry mainframe facts -- `4` call sites, `0` dataset bindings, `38` record items.

- **CICS operations:** `49` EXEC CICS operations naming a resource (`1` CHANNEL, `11` CONTAINER, `21` FILE, `16` QUEUE); verb, direction, VALUE-resolved name and INTO/FROM record in `cics_resource_data`.

### `src/Cobol/EDUCHAN.cbl` (COBOL)
- **Record layouts (23 items):** `DATE-TIME (4)`, `ERR-RECORD (3)`, `DATE-CONT (1)`, `INPUT-CONT (1)`, `OUTPUT-CONT (1)`, `LENGTH-CONT (1)`, `ERROR-CONT (1)`, `RESP-CONT (1)`, `INPUTLENGTH (1)`, `DATALENGTH (1)`, `CURRENTTIME (1)`, `ABENDCODE (1)` … (+6 more)
- **CICS operations:** `CONTAINER INPUTDATA (read)`, `CONTAINER CICSRC (write)`, `CONTAINER OUTPUTDATA (write)`, `CONTAINER CICSTIME (write)`
- **Data moves:** 6 (MOVE 5, STRING 1); most-fed items `RC-RECORD`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `4/5` RESP results tested

### `src/Cobol/EC01.cbl` (COBOL)
- **Record layouts (15 items):** `WS-DEBUG-AREA (8)`, `DFHCOMMAREA (5)`, `FILLER (1)`, `FILLER (1)`
- **Data moves:** 4 (MOVE 4); most-fed items `WS-DATE-DEBUG-AREA`, `WS-TIME-DEBUG-AREA`
- **Unit of work:** `0` commit / `0` rollback points; handlers `ERROR->ZZX-CICS-ERROR-ROUTINE`; `0/0` RESP results tested

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` (JAVA)
- **CICS operations:** `FILE XMPLRRDS (browse/delete/read/update/write)`

### `etc/VSAM/DEFVSAM.jcl` (JCL)
- **Calls:** `EXEC PGM IDCAMS`
- **VSAM defines:** `CLUSTER JAVAED.TEST.KSDS.STOCK KEYS(8 0)`, `CLUSTER JAVAED.TEST.ESDS.STOCK KEYS(8 0)`, `CLUSTER JAVAED.TEST.RRDS.STOCK`
- **Job flow:** `DEFINE=IDCAMS`

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` (JAVA)
- **CICS operations:** `FILE XMPLKSDS (browse/delete/read/update/write)`

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg3.java` (JAVA)
- **Calls:** `LINK PROG_NAME`
- **CICS operations:** `CONTAINER CICSTIME (read)`, `CONTAINER CICSRC (read)`, `CHANNEL EDUCHAN (pass)`, `CONTAINER INPUTDATA (write)`

### `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` (JAVA)
- **CICS operations:** `FILE XMPLESDS (browse/read/update/write)`

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkServEduchan.java` (JAVA)
- **CICS operations:** `CONTAINER INPUTDATA (read)`, `CONTAINER OUTPUTDATA (write)`, `CONTAINER CICSTIME (write)`, `CONTAINER CICSRC (write)`

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample1.java` (JAVA)
- **CICS operations:** `QUEUE MYQ1 (read/write)`

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample2.java` (JAVA)
- **CICS operations:** `QUEUE MYQ1 (read/write)`

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQExample3.java` (JAVA)
- **CICS operations:** `QUEUE MYQ1 (read/write)`

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample1.java` (JAVA)
- **CICS operations:** `QUEUE MYTSQ (read/write)`

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample2.java` (JAVA)
- **CICS operations:** `QUEUE MYTSQ (read/write)`

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample3.java` (JAVA)
- **CICS operations:** `QUEUE MYTSQ (read/write)`

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQExample4.java` (JAVA)
- **CICS operations:** `QUEUE MYTSQ (read/update)`

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg1.java` (JAVA)
- **Calls:** `LINK PROG_NAME`

### `projects/com.ibm.cicsdev.link/src/com/ibm/cicsdev/link/LinkProg2.java` (JAVA)
- **Calls:** `LINK PROG_NAME`

### `projects/com.ibm.cicsdev.tdq/src/com/ibm/cicsdev/tdq/TDQCommon.java` (JAVA)
- **CICS operations:** `QUEUE ? (delete)`

### `projects/com.ibm.cicsdev.tsq/src/com/ibm/cicsdev/tsq/TSQCommon.java` (JAVA)
- **CICS operations:** `QUEUE ? (delete)`

- **Mainframe skeleton completeness:** 89% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: application programs (source or load-module list) (1 gaps).

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 673 call pairs -- scoped 18.3%, unique 2.1%, ambiguous 0.0%, external 79.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 666 | 17.6% | 2.1% | 0.0% | 80.3% |
| cobol | 6 | 100.0% | 0.0% | 0.0% | 0.0% |
| jcl | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 40 source files by call graph, 0 headers by include count, 42 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/StockPartHelper.java` | 15 | 19 | 18 |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/VsamExampleCommon.java` | 11 | 11 | 0 |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/ksds/KsdsExampleCommon.java` | 5 | 5 | 0 |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/rrds/RrdsExampleCommon.java` | 5 | 5 | 0 |
| `projects/com.ibm.cicsdev.vsam/src/com/ibm/cicsdev/vsam/esds/EsdsExampleCommon.java` | 4 | 4 | 0 |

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
