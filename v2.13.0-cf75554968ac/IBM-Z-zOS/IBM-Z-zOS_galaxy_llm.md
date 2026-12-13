# ARCHITECTURAL_BRIEF: IBM-Z-zOS
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/IBM/IBM-Z-zOS.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 416 analyzed artifact(s), 39956 LOC.
- **Load-bearing artifact:** `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfPrintStream.java` -- 64 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `zOS-WLM/WLM Documents.md` -- pulls in 33 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` at magnitude 2661.46 (structural weight, not risk).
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
| Total Artifacts | 1423 |
| Analyzed Artifacts (Scanned) | 416 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1007 |
| Total LOC | 39956 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 29.2% |
| Dominant Lang | REXX |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3938 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2435 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4905 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 117 | 0 | 28.1% |
| JAVA | 84 | 8767 | 20.2% |
| PLAINTEXT | 65 | 0 | 15.6% |
| REXX | 54 | 14968 | 13.0% |
| C | 20 | 6584 | 4.8% |
| COBOL | 18 | 4607 | 4.3% |
| XML | 11 | 0 | 2.6% |
| PYTHON | 10 | 1527 | 2.4% |
| MAKEFILE | 9 | 154 | 2.2% |
| SHELL | 8 | 302 | 1.9% |
| JCL | 5 | 152 | 1.2% |
| JSON | 4 | 1438 | 1.0% |
| HTML | 3 | 540 | 0.7% |
| DOCKERFILE | 2 | 15 | 0.5% |
| ASSEMBLY | 2 | 78 | 0.5% |
| CSV | 1 | 73 | 0.2% |
| CPP | 1 | 16 | 0.2% |
| PERL | 1 | 97 | 0.2% |
| HLASM | 1 | 638 | 0.2% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 414 |
| cp1252 | cp1252-fallback | 1 |
| latin-1 | latin-1-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Large Core Modules (3) 16%, Compute Cores Files 8%, Declarative / Non-Code 6%, Large Core Modules 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 233 | 56.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 182 | 43.8% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1007*

**Composition by Extension & Reason:**
- `.pdf`: 735x Excluded (Explicitly Denied Extension: '.pdf')
- `.woff`: 90x Excluded (Explicitly Denied Extension: '.woff')
- `.woff2`: 90x Excluded (Explicitly Denied Extension: '.woff2')
- `.xml`: 2x Excluded (Saturation: Line 41 exceeds 500 chars), 1x Excluded (Static Asset Blob without Intent: 2213 LOC), 1x Excluded (Static Asset Blob without Intent: 1082 LOC)
- `.listing`: 17x Excluded (Unsupported Extension: '.listing')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable), 2x Excluded (Unsupported Extension: 'no_extension')
- `.json`: 1x Excluded (Static Asset Blob without Intent: 1990 LOC), 1x Excluded (Static Asset Blob without Intent: 2418 LOC), 1x Excluded (Massive Static Asset Blob: 4338 LOC)
- `.obj`: 4x Excluded (Explicitly Denied Extension: '.obj')
- `.jar`: 3x Excluded (Explicitly Denied Extension: '.jar')
- `.conf`: 3x Excluded (Unsupported Extension: '.conf')
- `.xmit`: 3x Excluded (Unsupported Extension: '.xmit')
- `.rex`: 2x Excluded (Unsupported Extension: '.rex')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.pptx`: 2x Excluded (Explicitly Denied Extension: '.pptx')
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2809 LOC), 1x Excluded (ignored directory: docs)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.6 | 36.6 | 33.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.6 | 55.0 | 66.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 21.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.0 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.4 | 5.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 61.3 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 69.8 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 53.1 | 1.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.0 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 15.5 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1818 | 94 | 6 | `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` |
| cleanup | 95 | 57 | 1 | `zOS-PKI/gencert.c` |
| guards | 912 | 132 | 6 | `SMF-Tools/SMF84Formatter/smf84fmt.c` |
| danger | 1425 | 158 | 10 | `zOS-Tools-and-Toys/submit2/submit2.sh` |
| concurrency | 9 | 6 | 0 | `zOS-Tools-and-Toys/msglg610/stdjes3.jcl` |
| connectivity | 1457 | 141 | 12 | `zOS-Tools-and-Toys/ping/netinet/ip_var.h` |
| io | 327 | 74 | 2 | `zOS-Tools-and-Toys/msglg610/iplmerg4.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 530 | 64 | 3 | `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` |
| time | 75 | 24 | 0 | `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` |
| serialization | 18 | 6 | 0 | `zOS-Automation/OMEGAMON-Integration/tems-rest-py/call_tems.py` |
| regex | 14 | 7 | 0 | `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKINPTS.COB` |
| events | 41 | 22 | 0 | `zOS-Tools-and-Toys/ping/ping.c` |
| tests | 1 | 1 | 0 | `zOSMF/ZosmfRESTClient/src/com/ibm/zosmf/restclient/basic/RestConnection.java` |
| docs | 949 | 110 | 8 | `SMF-Tools/SMF_WAS/src/com/ibm/smf/twas/request/ZosRequestInfoSection.java` |
| debt | 2068 | 124 | 13 | `zOS-Print/ACIF-User-Exit-samples/Cobol Source/STRFLDS.COB` |
| mutation | 18678 | 200 | 143 | `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` |
| dead_code | 356 | 87 | 4 | `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` |
| credential | 4 | 2 | 0 | `zOS-Workflow/Tailored Fit Pricing for IBM Z Workflow/workflow_tailoredfitpricing_colocated.xml` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 94 | 23 | 0 | `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ZCAPI.java` |
| ui | 53 | 11 | 0 | `zOS-Tools-and-Toys/msglg610/iplmerg4.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `zOS-Tools-and-Toys/msglg610/iplmerg4.html` (Hits: 78)
- `zOS-Tools-and-Toys/submit2/submit2.sh` (Hits: 14)
- `zOS-Automation/OMEGAMON-Integration/tems-rest-py/call_tems.py` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **SmfPrintStream.java** (`SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfPrintStream.java`) — 64 inbound connections
2. **UnsupportedVersionException.java** (`SMF-Tools/SMF_CORE/src/com/ibm/smf/format/UnsupportedVersionException.java`) — 40 inbound connections
3. **SmfRecord.java** (`SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfRecord.java`) — 34 inbound connections
4. **SmfStream.java** (`SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfStream.java`) — 32 inbound connections
5. **SmfEntity.java** (`SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfEntity.java`) — 28 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **WLM Documents.md** (`zOS-WLM/WLM Documents.md`) — 33 outbound dependencies
2. **RestConnection.java** (`zOSMF/ZosmfRESTClient/src/com/ibm/zosmf/restclient/basic/RestConnection.java`) — 23 outbound dependencies
3. **ping.c** (`zOS-Tools-and-Toys/ping/ping.c`) — 21 outbound dependencies
4. **ResponseTimes.java** (`SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ResponseTimes.java`) — 21 outbound dependencies
5. **readme.md** (`readme.md`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Many-Argument Workhorses)** (@ `zOS-PKI/gencert.c`) -> Impact: **433.4** | LOC: 1220
  * *Intent:* /* * Start of program */
- `main` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/rexxc/rexx.c`) -> Impact: **109.2** | LOC: 279
  * *Intent:* /**********************************************************************/ /* main() */ /***************************************************************...
- `processRecord` **(Many-Argument Workhorses)** (@ `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/CSVExport.java`) -> Impact: **108.2** | LOC: 523
- `traverse` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/dirsize/dirsize.c`) -> Impact: **104.5** | LOC: 130
- `pager` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/jes/jes.rexx`) -> Impact: **100.4** | LOC: 206
  * *Intent:* /************************************************************/ /************************************************************/
- `pager` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/sdsfutil/jes.rexx`) -> Impact: **100.4** | LOC: 206
  * *Intent:* /************************************************************/ /************************************************************/
- `traverse` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/ifind/ifind.c`) -> Impact: **92.7** | LOC: 90
- `SMFType98SubType1` **(Compute Cores)** (@ `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/types/SMFType98SubType1.java`) -> Impact: **82.7** | LOC: 268
- `main` **(Many-Argument Workhorses)** (@ `zOS-Tools-and-Toys/sparse/sparse.c`) -> Impact: **82.4** | LOC: 263
  * *Intent:* int fopt=0; /* filename option */ int vopt=0; /* keep option */ int ropt=0; /* repeat string */ int lopt=0; /* line numbers */ int sopt=0; /* keep opt...
- `process_cmd` **(Compute Cores)** (@ `zOS-Tools-and-Toys/view/view.c`) -> Impact: **81.1** | LOC: 67
  * *Intent:* /* processes a given character command */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `zOS-Tools-and-Toys/wjsip` | 10 | 4605.5 | 79.39% | 32.72% |
| `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins` | 21 | 4005.2 | 65.69% | 72.9% |
| `zOS-Tools-and-Toys/wjsfsmon` | 2 | 2662.46 | 37.98% | 9.97% |
| `zOS-Print/ACIF-User-Exit-samples/Cobol Source` | 18 | 1684.84 | 32.43% | 52.89% |
| `zOS-Tools-and-Toys/view` | 7 | 1334.4 | 23.38% | 6.75% |
| `zOS-Tools-and-Toys/wjssmf` | 3 | 1246.46 | 71.77% | 0.0% |
| `zOS-Tools-and-Toys/devinfo` | 2 | 1082.2 | 34.07% | 5.1% |
| `zOS-Tools-and-Toys/fsq` | 2 | 1067.6 | 42.94% | 4.24% |
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format` | 16 | 935.86 | 21.03% | 19.92% |
| `zOS-PKI` | 3 | 917.1 | 23.76% | 15.28% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/STRFLDS.COB` -> **100.0%** Exposure
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/AffinityCreation.java` -> **99.9894%** Exposure
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/plugins/Type98CPU.java` -> **99.9447%** Exposure
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ReWrite.java` -> **99.7464%** Exposure
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/JzOSSmfFile.java` -> **99.593%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `SMF-Tools/SMF84Formatter/smf84fmt.c` -> **100.0%** Exposure
- `zOS-Tools-and-Toys/dirsize/dirsize.c` -> **100.0%** Exposure
- `zOS-Tools-and-Toys/getuids/getuids.c` -> **100.0%** Exposure
- `zOS-Tools-and-Toys/ifind/ifind.c` -> **100.0%** Exposure
- `zOS-Tools-and-Toys/ping/ping.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/AffinityCreation.java` -> **11** Orphaned Functions | **8** Duplicates
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ThreadRequestDensity.java` -> **11** Orphaned Functions | **4** Duplicates
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ThreadRequestDensity2.java` -> **11** Orphaned Functions | **4** Duplicates
- `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` -> **8** Orphaned Functions | **6** Duplicates
- `zOS-Tools-and-Toys/view/l_unix.c` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `zOS-PKI/gencert.c` -> **15.496%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `357` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `924` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `zOS-Tools-and-Toys/wjsfsmon/wjsfsmon.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.275)
- **Top Global Matches:** file_cluster_4: 7.275, file_cluster_15: 9.278, file_cluster_9: 9.784
- **Magnitude:** 2661.46 | **LOC:** 2797 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.0%)
- **Documentation Coverage:** 92.772% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `details` **(Compute Cores)** (Impact: 41.3)
    * *Intent:* /**********************************************************************/
  * `showbyfs` **(I/O & Config Routines)** (Impact: 33.4)
    * *Intent:* /**********************************************************************/
  * `cleanup` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `setcolors` **(I/O & Config Routines)** (Impact: 21.9)
    * *Intent:* /**********************************************************************/
  * `showcontention` **(I/O & Config Routines)** (Impact: 21.9)
    * *Intent:* /**********************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 618 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *State Mutation (weighted view):* 1968
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 411`, Structural Keywords (return/def/void/export) `structural_boundaries: 549`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 81`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 732`, Commented-Out Code `dead_code: 6`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/devinfo/devinfo.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.839)
- **Top Global Matches:** file_cluster_3: 9.839, file_cluster_8: 15.518, file_cluster_6: 28.182
- **Magnitude:** 1081.2 | **LOC:** 896 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 81.478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Getdev_Info` **(I/O & Config Routines)** (Impact: 43.7)
    * *Intent:* /*-------------------------------------------------------------------*/ /* Parse the D M=DEV() comma...
  * `DEVINW` **(Compute Cores)** (Impact: 42.7)
    * *Intent:* ** BOTPRINT - This is an optional keyword which, if provided, will ** ** reformat the generated outp...
  * `GetPhysical_Chp` **(I/O & Config Routines)** (Impact: 24.6)
    * *Intent:* /*-------------------------------------------------------------------*/
  * `Initialize` **(I/O & Config Routines)** (Impact: 23.1)
    * *Intent:* /*------------------------ Subroutines ------------------------------*/ /*--------------------------...
  * `Channel_Summary` **(I/O & Config Routines)** (Impact: 22.2)
    * *Intent:* /*-------------------------------------------------------------------*/ /* Write a summary of the ch...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 255 instances
* *State Mutation (weighted view):* 885
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 375`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/fsq/fsq.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.76)
- **Top Global Matches:** file_cluster_6: 6.76, file_cluster_4: 10.839, file_cluster_8: 15.397
- **Magnitude:** 1066.6 | **LOC:** 1131 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.257% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printinfo` **(I/O & Config Routines)** (Impact: 53.4)
    * *Intent:* /**********************************************************************/
  * `halt` **(Compute Cores)** (Impact: 43.2)
  * `getlfsinfo` **(Compute Cores)** (Impact: 39.0)
  * `getopts` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* /* do */ /* if opt.lca<>'' then say 'Option a was specified' */ /* if opt.lcb<>'' then say 'Option b...
  * `loadtemplate` **(Compute Cores)** (Impact: 23.8)
    * *Intent:* /**********************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 234 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 729
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 24`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 261`, Commented-Out Code `dead_code: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-PKI/gencert.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.304)
- **Top Global Matches:** file_cluster_8: 8.304, file_cluster_6: 10.106, file_cluster_4: 18.354
- **Magnitude:** 909.48 | **LOC:** 1621 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.844; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.3%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 433.4)
    * *Intent:* /* * Start of program */
  * `updateCPL` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `displayCPL` **(Compute Cores)** (Impact: 4.1)
  * `usage` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 117 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 413
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 179`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 13`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 47`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, errno.h, stddef.h, stdio.h, stdlib.h, string.h, strings.h, stat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/view/l_unix.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.685)
- **Top Global Matches:** file_cluster_6: 8.685, file_cluster_8: 13.598, file_cluster_4: 14.454
- **Magnitude:** 809.36 | **LOC:** 682 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_next_line` **(Compute Cores)** (Impact: 37.2)
    * *Intent:* /* reads in another line from the file, if any, else return NULL */
  * `rescreen` **(I/O & Config Routines)** (Impact: 25.1)
    * *Intent:* /* this is a refresh routine that prints out the current screen from topline it returns the next com...
  * `getcmd` **(Compute Cores)** (Impact: 23.1)
    * *Intent:* /* this function reads uses getchar() to read unbuffered input from the keyboard and processes the k...
  * `strinstr` **(Compute Cores)** (Impact: 16.1)
    * *Intent:* /* this determines if global searchstr is in the param string str */
  * `initialize` **(I/O & Config Routines)** (Impact: 16.0)
    * *Intent:* /* initializes the case globals for character formatting */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 622
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 356`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.202
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.002404
  * `Imports (Out-Degree: 2):` ctype.h, curses.h, l_unix.h, memory.h, signal.h, stdio.h, string.h, types.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zOS-Tools-and-Toys/wjsip/wjsipuse.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_12: 7.847, file_cluster_15: 8.695, file_cluster_9: 9.207
- **Magnitude:** 797.68 | **LOC:** 791 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatcb` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* /**********************************************************************/ /* this formats or dumps a ...
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `findlatch` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `start` **(I/O & Config Routines)** (Impact: 15.8)
  * `parseoptshelp` **(I/O & Config Routines)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 171 instances
* *State Mutation (weighted view):* 551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 209`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/fscp/fscp.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.835)
- **Top Global Matches:** file_cluster_4: 7.835, file_cluster_12: 10.606, file_cluster_15: 12.026
- **Magnitude:** 730.32 | **LOC:** 930 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compfs` **(I/O & Config Routines)** (Impact: 60.2)
    * *Intent:* /* compare two file systems */
  * `docopy` **(I/O & Config Routines)** (Impact: 19.1)
    * *Intent:* /* copy one file system to another using pax or copytree */
  * `compfile` **(I/O & Config Routines)** (Impact: 12.6)
    * *Intent:* /* compare two files */
  * `mkzfs` **(I/O & Config Routines)** (Impact: 12.2)
  * `compspace` **(I/O & Config Routines)** (Impact: 11.9)
    * *Intent:* /* compare space attributes between file systems */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 492
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 180`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsip/wjsigmmp.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.649)
- **Top Global Matches:** file_cluster_12: 7.649, file_cluster_15: 8.353, file_cluster_11: 9.306
- **Magnitude:** 710.44 | **LOC:** 677 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatcb` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* /**********************************************************************/ /* this formats or dumps a ...
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `rungyac` **(Compute Cores)** (Impact: 14.9)
  * `parseoptshelp` **(I/O & Config Routines)** (Impact: 14.2)
  * `wjsidstart` **(I/O & Config Routines)** (Impact: 13.4)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 500
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 200`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/jes/jes.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.535)
- **Top Global Matches:** file_cluster_4: 6.535, file_cluster_15: 9.212, file_cluster_11: 9.858
- **Magnitude:** 665.16 | **LOC:** 614 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pager` **(Many-Argument Workhorses)** (Impact: 100.4)
    * *Intent:* /************************************************************/ /************************************...
  * `getline` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* /************************************************************/ /************************************...
  * `find` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* /************************************************************/
  * `set` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /************************************************************/
  * `canon` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 128 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 466
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 210`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/sdsfutil/jes.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.535)
- **Top Global Matches:** file_cluster_4: 6.535, file_cluster_15: 9.212, file_cluster_11: 9.858
- **Magnitude:** 665.16 | **LOC:** 614 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.191% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pager` **(Many-Argument Workhorses)** (Impact: 100.4)
    * *Intent:* /************************************************************/ /************************************...
  * `getline` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* /************************************************************/ /************************************...
  * `find` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* /************************************************************/
  * `set` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /************************************************************/
  * `canon` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 128 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 466
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 210`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjssmf/wjssmfr.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.077)
- **Top Global Matches:** file_cluster_6: 7.077, file_cluster_4: 11.33, file_cluster_8: 15.375
- **Magnitude:** 629.88 | **LOC:** 673 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getargs` **(I/O & Config Routines)** (Impact: 33.8)
    * *Intent:* /* parse command line arguments */
  * `checksel` **(Compute Cores)** (Impact: 18.8)
  * `formatsec` **(I/O & Config Routines)** (Impact: 18.4)
  * `dump` **(Type Conversions)** (Impact: 11.4)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
  * `getsrc` **(Compute Cores)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 453
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 151`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `SMF-Tools/SMF84Formatter/smf84fmt.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.278)
- **Top Global Matches:** file_cluster_4: 6.278, file_cluster_16: 8.057, file_cluster_15: 8.973
- **Magnitude:** 598.46 | **LOC:** 1418 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.844; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.2%), Guard Balance (formerly Safety Score) (65.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_parm` **(Compute Cores)** (Impact: 38.4)
  * `format_records_json` **(I/O & Config Routines)** (Impact: 23.0)
    * *Intent:* /*********************************************************************/ /* Record formatting - JSON ...
  * `format_headings_csv` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `format_records_csv` **(I/O & Config Routines)** (Impact: 20.0)
    * *Intent:* /*********************************************************************/ /* Record formatting - CSV *...
  * `main` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /*********************************************************************/ /* smf84fmt mainline */ /***...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 163`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ctype.h, smf84fmt.h, stdarg.h, stdint.h, stdio.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/ping/ping.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.349)
- **Top Global Matches:** file_cluster_12: 9.349, file_cluster_9: 9.716, file_cluster_16: 10.458
- **Magnitude:** 531.86 | **LOC:** 1117 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 1.844; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Complexity Load (formerly Cognitive Load) (72.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finish` **(Type Conversions)** (Impact: 13.0)
    * *Intent:* /* * finish -- * Print out statistics, and give up. */
  * `catcher` **(Type Conversions)** (Impact: 8.0)
    * *Intent:* /* * catcher -- * This routine causes another PING to be transmitted, and then * schedules another S...
  * `pr_addr` **(C Struct Operations)** (Impact: 6.5)
    * *Intent:* /* * pr_addr -- * Return an ascii host address as a dotted quad and optionally with * a hostname. */
  * `status` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* /* * status -- * Print out statistics when SIGINFO is received. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 156 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 15
* *State Mutation (weighted view):* 472
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 160`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 10`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` inet.h, ctype.h, errno.h, netdb.h, in.h, in_systm.h, ip.h, ip_icmp.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsip/wjsigshm.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.894)
- **Top Global Matches:** file_cluster_4: 7.894, file_cluster_15: 9.42, file_cluster_11: 9.688
- **Magnitude:** 518.88 | **LOC:** 463 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `halt` **(Compute Cores)** (Impact: 54.6)
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* /**********************************************************************/
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
  * `getpprp` **(Type Conversions)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 119 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 380
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 142`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/where/where.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.488)
- **Top Global Matches:** file_cluster_9: 5.488, file_cluster_15: 11.89, file_cluster_16: 12.028
- **Magnitude:** 496.68 | **LOC:** 498 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.2%), Complexity Load (formerly Cognitive Load) (61.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 72.22% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ismember` **(Compute Cores)** (Impact: 20.7)
  * `findem` **(Compute Cores)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 451
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 295`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsip/wjsigref.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.582)
- **Top Global Matches:** file_cluster_4: 7.582, file_cluster_15: 9.804, file_cluster_11: 10.369
- **Magnitude:** 447.4 | **LOC:** 455 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `halt` **(Compute Cores)** (Impact: 46.9)
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
  * `getstor64` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* /**********************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 95 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 16`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 117`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsip/wjsipndc.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.087)
- **Top Global Matches:** file_cluster_15: 7.087, file_cluster_11: 8.181, file_cluster_16: 8.758
- **Magnitude:** 441.7 | **LOC:** 478 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `halt` **(Compute Cores)** (Impact: 26.5)
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* /**********************************************************************/
  * `zfspfsctl` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* /**********************************************************************/ /* pfsctl: issue the pfsctl...
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 94 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 130`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/CSVExport.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.532)
- **Top Global Matches:** file_cluster_6: 6.532, file_cluster_8: 12.308, file_cluster_4: 13.098
- **Magnitude:** 441.6 | **LOC:** 602 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.844; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processRecord` **(Many-Argument Workhorses)** (Impact: 108.2)
  * `preParse` **(Compute Cores)** (Impact: 4.6)
  * `initialize` **(Compute Cores)** (Impact: 3.2)
  * `parse` **(Parameter Forwarders)** (Impact: 1.6)
  * `processingComplete` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 170`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` com.ibm.smf.format.DefaultFilter, com.ibm.smf.format.SMFFilter, com.ibm.smf.format.SmfPrintStream, com.ibm.smf.format.SmfRecord, com.ibm.smf.format.Triplet, com.ibm.smf.twas.request.NetworkDataSection, com.ibm.smf.twas.request.PlatformNeutralRequestInfoSection, com.ibm.smf.twas.request.RequestActivitySmfRecord...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsftp/iftp.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_6: 6.858, file_cluster_4: 9.221, file_cluster_9: 15.795
- **Magnitude:** 436.96 | **LOC:** 658 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localfile` **(Compute Cores)** (Impact: 39.6)
  * `hostfile` **(Compute Cores)** (Impact: 39.6)
  * `sortstem` **(Compute Cores)** (Impact: 13.3)
  * `runcmds` **(Defensive Guards)** (Impact: 12.6)
  * `showdirs` **(I/O & Config Routines)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 255
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 85`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsip/wjsigrfi.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.51)
- **Top Global Matches:** file_cluster_15: 7.51, file_cluster_11: 8.212, file_cluster_16: 8.668
- **Magnitude:** 433.2 | **LOC:** 423 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `halt` **(Compute Cores)** (Impact: 22.4)
  * `setflags` **(Compute Cores)** (Impact: 14.9)
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 93 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 305
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 119`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/view/view.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.785)
- **Top Global Matches:** file_cluster_6: 6.785, file_cluster_4: 9.736, file_cluster_8: 16.501
- **Magnitude:** 428.54 | **LOC:** 326 | **CtrlFlow:** 42.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 3.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Guard Balance (formerly Safety Score) (87.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_cmd` **(Compute Cores)** (Impact: 81.1)
    * *Intent:* /* processes a given character command */
  * `main` **(Compute Cores)** (Impact: 31.6)
    * *Intent:* /*************************************************************** main */
  * `process_arg` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /*************************************************************** functions */ /* this processes comm...
  * `search` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* /* this is the linear search algorithm, starting from the given line_t *search */
  * `pipeout` **(Compute Cores)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 81`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.202
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.002404
  * `Imports (Out-Degree: 2):` stdio.h, string.h, stat.h, view.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zOS-Tools-and-Toys/wjsip/wjsigstl.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.505)
- **Top Global Matches:** file_cluster_15: 7.505, file_cluster_11: 8.189, file_cluster_16: 8.671
- **Magnitude:** 424.96 | **LOC:** 415 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `halt` **(Compute Cores)** (Impact: 19.3)
  * `setflags` **(Compute Cores)** (Impact: 14.9)
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 118`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/rexxc/rexx.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.307)
- **Top Global Matches:** file_cluster_6: 10.307, file_cluster_8: 14.754, file_cluster_4: 15.444
- **Magnitude:** 420.06 | **LOC:** 516 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.844; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 82.457% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 109.2)
    * *Intent:* /**********************************************************************/ /* main() */ /*************...
  * `newline` **(Type Conversions)** (Impact: 7.5)
    * *Intent:* /**********************************************************************/
  * `catline` **(Type Conversions)** (Impact: 4.9)
    * *Intent:* /**********************************************************************/
  * `cknull` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* /**********************************************************************/
  * `usage` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* /**********************************************************************/
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 87 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 99`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 5`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, fcntl.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zOS-Tools-and-Toys/wjsigshl/wjsigshl.rexx` (REXX | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.54)
- **Top Global Matches:** file_cluster_15: 7.54, file_cluster_11: 8.144, file_cluster_16: 8.659
- **Magnitude:** 396.0 | **LOC:** 438 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 90.55% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$fetch$` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /**********************************************************************/
  * `runshlm` **(Type Conversions)** (Impact: 13.0)
  * `getstor` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* /**********************************************************************/
  * `halt` **(Compute Cores)** (Impact: 11.9)
  * `dump` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /**********************************************************************/ /* formatted dump utility *...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 83 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 112`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ResponseTimes.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.637)
- **Top Global Matches:** file_cluster_6: 9.637, file_cluster_4: 13.993, file_cluster_8: 15.895
- **Magnitude:** 383.2 | **LOC:** 475 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 1.844; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getTable` **(Many-Argument Workhorses)** (Impact: 56.1)
  * `processRecord` **(Compute Cores)** (Impact: 41.5)
  * `initialize` **(Compute Cores)** (Impact: 22.3)
  * `processingComplete` **(I/O & Config Routines)** (Impact: 13.0)
  * `processTimeTable` **(Stateful Encapsulated Methods)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` com.ibm.smf.format.DefaultFilter, com.ibm.smf.format.SMFFilter, com.ibm.smf.format.SmfPrintStream, com.ibm.smf.format.SmfRecord, com.ibm.smf.format.Triplet, com.ibm.smf.twas.request.NetworkDataSection, com.ibm.smf.twas.request.PlatformNeutralRequestInfoSection, com.ibm.smf.twas.request.RequestActivitySmfRecord...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/DefaultFilter.java` (JAVA) | Magnitude: 124.64 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 30)
- `SMF-Tools/SMF_WAS/src/com/ibm/smf/twas/outbound/OutboundRequestWolaTypeSpecificSection.java` (JAVA) | Magnitude: 23.94 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Documentation Blocks (doc: 11), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `zOS-Tools-and-Toys/cksparse/cksparse.rexx` (REXX) | Magnitude: 81.48 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), State Mutation (state_mutation: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 12)
- `zOS-Tools-and-Toys/editmacs/bpxget.rexx` (REXX) | Magnitude: 93.3 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29), State Mutation (state_mutation: 25)
- `zOS-Container-Platform/multi-architecture-images/basic-image-building/src/java/ExampleTool.java` (JAVA) | Magnitude: 8.86 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Print / Console Output (debug_prints: 4)
- `zOS-Tools-and-Toys/editmacs/bpxput.rexx` (REXX) | Magnitude: 102.74 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 33), State Mutation (state_mutation: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/UnsupportedVersionException.java` (JAVA) | Magnitude: 4.74 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Documentation Blocks (doc: 3), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `zOS-Tools-and-Toys/zfsspace/zfsspace.rexx` (REXX) | Magnitude: 113.96 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40), State Mutation (state_mutation: 38)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACSTCHR.COB` (COBOL) | Magnitude: 35.76 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 11), Pointers & Addressing (pointers: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/RequestDensity2.java` (JAVA) | Magnitude: 309.02 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Variable Declarations (core_var_decl: 99), State Mutation (state_mutation: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `zOSMF/ZosmfRESTClient/src/com/ibm/zosmf/restclient/basic/RestConnection.java` (JAVA) | Magnitude: 126.28 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 36), Private Scope (private/static/_name) (encapsulation: 27)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `SMF-Tools/SMF84Formatter/smf84fmt.c` -> **Kevin Grigorenko** (100.0% isolated ownership) | Magnitude: 598.46
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/CSVExport.java` -> **Kevin Grigorenko** (100.0% isolated ownership) | Magnitude: 441.6
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ResponseTimes.java` -> **Kevin Grigorenko** (100.0% isolated ownership) | Magnitude: 383.2
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/RequestsPerServer.java` -> **Kevin Grigorenko** (100.0% isolated ownership) | Magnitude: 369.28
- `SMF-Tools/SMF_WAS_PLUGINS/src/com/ibm/smf/was/plugins/ThreadRequestDensity.java` -> **Kevin Grigorenko** (100.0% isolated ownership) | Magnitude: 355.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `SMF-Tools/SMF_WAS/src/com/ibm/smf/twas/request/RequestActivitySmfRecord.java` -> **Severity: 0.091** (Bridge: 0.0009 * Flux: 100.0%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfRecord.java` -> **Severity: 0.06** (Bridge: 0.0006 * Flux: 100.0%)
- `SMF-Tools/SMF_WAS/src/com/ibm/smf/liberty/request/LibertyRequestRecord.java` -> **Severity: 0.018** (Bridge: 0.0002 * Flux: 100.0%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/DefaultFilter.java` -> **Severity: 0.017** (Bridge: 0.0002 * Flux: 99.8654%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfPrintStream.java` -> **Severity: 0.017** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfPrintStream.java` -> **Severity: 10.964** (Embedded: 0.1547 * Error Risk: 70.8937%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfStream.java` -> **Severity: 7.318** (Embedded: 0.1069 * Error Risk: 68.4657%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfRecord.java` -> **Severity: 5.829** (Embedded: 0.0823 * Error Risk: 70.8542%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfUtil.java` -> **Severity: 5.214** (Embedded: 0.099 * Error Risk: 52.6735%)
- `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfEntity.java` -> **Severity: 4.981** (Embedded: 0.0999 * Error Risk: 49.8571%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `zOS-Container-Platform/multi-architecture-images/basic-image-building/src/java/ExampleTool.java` -> **Severity: 474.4** (Blast Radius: 4.744 * Doc Risk: 100.0%)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACIFIBDT.COB` -> **Severity: 419.6** (Blast Radius: 4.196 * Doc Risk: 100.0%)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKXPSEG.COB` -> **Severity: 341.2** (Blast Radius: 3.412 * Doc Risk: 100.0%)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKOTLLE.COB` -> **Severity: 262.8** (Blast Radius: 2.628 * Doc Risk: 100.0%)
- `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKPTXOP.COB` -> **Severity: 262.8** (Blast Radius: 2.628 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `23` files carry mainframe facts -- `42` call sites, `21` dataset bindings, `2108` record items.

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/STRFLDS.COB` (COBOL)
- **Record layouts (719 items):** `STRUCTURED-FIELDS (719)`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKRSLST.COB` (COBOL)
- **Calls:** `CALL FLAG`
- **Datasets:** `PAPKRSLS(OUTPUT)`
- **Record layouts (135 items):** `PAGE-SUBTITLE-1 (15)`, `PAGE-SUBTITLE-2 (15)`, `RES-PARMS (12)`, `PAGE-TITLE (8)`, `RES-ATTR (8)`, `OBJECTS-USED (4)`, `PAGE-SUBTITLE-3 (4)`, `LINE-DETAIL (4)`, `TIME-STAMP (4)`, `CPGS-USED (3)`, `CSETS-USED (3)`, `PSEGS-USED (3)` … (+40 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 74 (ACCEPT 2, ADD 12, MOVE 55, WRITE 5); most-fed items `LINE-COUNT`, `PS-RESTYPE`, `LINE-RESNAME`, `PRINT-RECORD`, `BCOCA-TABLE`, `CPGS-TABLE`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKPTXOP.COB` (COBOL)
- **Calls:** `CALL WRITE-SF`, `CALL PUT-IN-BUF`, `CALL BUILD-SF`
- **Datasets:** `DOUTFILE(declared)`
- **Record layouts (138 items):** `DATE-DATA (13)`, `PRINT-IN-RECORD (12)`, `PRINT-OUT-RECORD⟵PRINT-OUT-FILE (11)`, `OUT-PARMS (11)`, `OUT-ATTR (10)`, `PRINT-FILE-ATTRS (8)`, `BSF-RECORD (8)`, `WSF-RECORD (8)`, `BINARY-NUMBERS (7)`, `SUBROUTINE-NAMES (5)`, `OUT-UAREA (4)`, `BPT-FLAG (3)` … (+26 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 47 (ACCEPT 2, ADD 10, COMPUTE 2, DIVIDE 4, MOVE 28, WRITE 1); most-fed items `PTX-BUFFER`, `BUF-PTR`, `BIN2-2`, `BSF-CC`, `BSF-DATA`, `BSF-LEN`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APRPTXOP.COB` (COBOL)
- **Calls:** `CALL WRITE-SF`, `CALL PUT-IN-BUF`, `CALL BUILD-SF`
- **Datasets:** `DINFILE(INPUT)`, `DOUTFILE(OUTPUT)`
- **Record layouts (123 items):** `DATE-DATA (13)`, `PRINT-IN-RECORD⟵PRINT-IN-FILE (12)`, `PRINT-OUT-RECORD⟵PRINT-OUT-FILE (11)`, `PRINT-FILE-ATTRS (8)`, `BSF-RECORD (8)`, `WSF-RECORD (8)`, `BINARY-NUMBERS (7)`, `SUBROUTINE-NAMES (5)`, `TRN-BLANK-FLAG (3)`, `BPT-FLAG (3)`, `LAST-FONT-FLAG (3)`, `PTX-CONTROL (3)` … (+28 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 45 (ADD 10, COMPUTE 2, DIVIDE 4, MOVE 28, WRITE 1); most-fed items `PTX-BUFFER`, `BUF-PTR`, `BIN2-2`, `BSF-CC`, `BSF-DATA`, `BSF-LEN`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACIFINX.COB` (COBOL)
- **Calls:** `CALL AFPWRITE`
- **Record layouts (131 items):** `LOCATION-TABLES (37)`, `INP-PARMS (13)`, `INP-LINE (12)`, `INP-ATTR (10)`, `MISC-SAVED-DATA (9)`, `RECORD-BUFFERS (9)`, `SF-RECORD (8)`, `NOP-DATA (7)`, `CC-TOF (3)`, `CC-CONTINUED (3)`, `CC-MESSAGE (3)`, `CC-BARCODE (3)` … (+14 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 34 (ADD 4, MOVE 27, SUBTRACT 3); most-fed items `INP-LINE`, `COPY-PHRASE-CC`, `INP-RECLEN`, `AFP-INSERT-LEN`, `INSERT-RECORD-BUFFER`, `NOP-DIVISION-CODE`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACIFOBDT.COB` (COBOL)
- **Calls:** `CALL AFPWRITE`
- **Datasets:** `AFPPAGOT(declared)`
- **Record layouts (101 items):** `NOP-RECORD (17)`, `DATE-DATA (13)`, `AFPPAGOT-RECORD⟵AFPPAGOT-FILE (11)`, `OUT-PARMS (11)`, `OUT-ATTR (10)`, `OUT-LINE (8)`, `BINARY-NUMBERS (7)`, `OUT-UAREA (5)`, `XDT-RECORD (3)`, `AFPPAGOT-STATUS (2)`, `AFPPAGOT-EOF-FLAG (2)`, `AFPPAGOT-ERROR-FLAG (2)` … (+10 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 15 (ACCEPT 2, ADD 2, COMPUTE 1, MOVE 9, WRITE 1); most-fed items `RETURN-CODE`, `AFPPAGOT-LENGTH`, `AFPPAGOT-RECORD`, `COMPILE-DATE`, `OUT-SFSEQ`, `XDT-LINE`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKINPXT.COB` (COBOL)
- **Calls:** `CALL AFPWRITE`
- **Record layouts (95 items):** `DESTINATION-TABLE (16)`, `INP-PARMS (13)`, `INP-ATTR (10)`, `SF-RECORD (8)`, `PSEG-DATA (6)`, `INDEX-FIELD (4)`, `CC-TOF (3)`, `FIRST-LINE-FLAG (3)`, `INSERT-FLAG (3)`, `INP-LINE (3)`, `PGMNAME (1)`, `ABND-PGM (1)` … (+24 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 20 (ADD 4, MOVE 13, SUBTRACT 3); most-fed items `INDEX-DEPT`, `INP-LINE`, `AFP-INSERT-LEN`, `INDEX-REPTDATE`, `INDEX-REPTNUM`, `PAGE-DISP`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKOUTXT.COB` (COBOL)
- **Record layouts (76 items):** `DATE-DATA (13)`, `OUT-PARMS (11)`, `OUT-ATTR (10)`, `OUT-LINE (8)`, `BINARY-NUMBERS (7)`, `FQN-TRIPLET (5)`, `COMMENT-TRIPLET (4)`, `TRIPLET-DATA (4)`, `OUT-UAREA (4)`, `FQN-FOUND-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)` … (+5 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 37 (ACCEPT 2, ADD 16, MOVE 19); most-fed items `COMMENT-DATA`, `OUT-SFDATA`, `BIN2-2`, `COMMENT-LEN`, `COMMENT-TYPE`, `COMPILE-DATE`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACIFOTX.COB` (COBOL)
- **Datasets:** `AFPPAGOT(declared)`
- **Record layouts (78 items):** `DATE-DATA (13)`, `OUT-PARMS (11)`, `OUT-ATTR (10)`, `OUT-LINE (8)`, `NOP-DATA (7)`, `BINARY-NUMBERS (7)`, `OUT-UAREA (5)`, `VSAM-STATUS (4)`, `AFPPAGOT-STATUS (2)`, `AFPPAGOT-EOF-FLAG (2)`, `AFPPAGOT-ERROR-FLAG (2)`, `PGMNAME (1)` … (+6 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Keyed files:** `AFPPAGOT-FILE RELATIVE/SEQUENTIAL key AFPPAGOT-REC`
- **Data moves:** 14 (ACCEPT 2, ADD 3, MOVE 8, WRITE 1); most-fed items `RETURN-CODE`, `AFPPAGOT-LENGTH`, `AFPPAGOT-RECORD`, `COMPILE-DATE`, `OUT-SFSEQ`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKOTLLE.COB` (COBOL)
- **Record layouts (60 items):** `OUT-PARMS (11)`, `OUT-ATTR (10)`, `OUT-LINE (9)`, `BINARY-NUMBERS (7)`, `FQN-TRIPLET (5)`, `OUT-UAREA (4)`, `FQN-FOUND-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `LINE-COUNT (1)` … (+6 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 30 (ADD 7, MOVE 17, SUBTRACT 6); most-fed items `TRIPLET-PTR`, `OUT-RECLEN`, `OUT-SFDATA`, `OUT-SFLEN`, `BIN2-2`, `FQN-IDENT`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACIFIBDT.COB` (COBOL)
- **Calls:** `CALL AFPWRITE`
- **Record layouts (75 items):** `NOP-RECORD (17)`, `INP-PARMS (13)`, `INP-ATTR (10)`, `MISC-SAVED-DATA (9)`, `SF-RECORD (8)`, `RECORD-BUFFERS (3)`, `SF-CC-VALUE (2)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `AFPWRITE (1)`, `REPT-LEN (1)` … (+8 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 13 (ADD 2, MOVE 9, SUBTRACT 2); most-fed items `AFP-INSERT-LEN`, `INP-RECLEN`, `NOP-RECORD`, `PAGE-DISP`, `SF-DATA`, `SF-INTRO-CC`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKXPSEG.COB` (COBOL)
- **Calls:** `CALL FLAG`
- **Datasets:** `PAPKXPSE(declared)`
- **Record layouts (58 items):** `RES-PARMS (8)`, `RES-ATTR (8)`, `LINE-DETAIL (6)`, `TIME-STAMP (4)`, `FIRST-TIME-FLAG (3)`, `PRINT-RECORD⟵PRINT-FILE (2)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `PRINT-REC-LEN (1)`, `MIN-REC-LEN (1)` … (+21 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 18 (ADD 5, MOVE 12, WRITE 1); most-fed items `LINE-RESNAME`, `LINE-TYPE`, `PRINT-RECORD`, `RES-ACTION`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKINPTS.COB` (COBOL)
- **Record layouts (62 items):** `INP-PARMS (13)`, `INP-LINE (11)`, `INP-ATTR (10)`, `INP-UAREA (8)`, `NEW-LINE (6)`, `CC-TOF (3)`, `FIRST-LINE-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `AFPWRITE (1)` … (+3 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 10 (ADD 4, MOVE 6); most-fed items `INP-LINE`, `NEW-COUNT`, `NEW-EOF`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKZREC.COB` (COBOL)
- **Record layouts (54 items):** `INP-PARMS (13)`, `INP-ATTR (10)`, `INP-REC (9)`, `INP-UAREA (6)`, `CC-TOF (3)`, `FIRST-LINE-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `LINE-COUNT (1)`, `PAGE-COUNT (1)` … (+4 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 17 (ADD 7, MOVE 10); most-fed items `ZREC-BUFFER`, `INP-CCVAL`, `INP-DATA`, `INP-LEN`, `INP-REC`, `INP-RECLEN`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKINFIL.COB` (COBOL)
- **Datasets:** `SYS001-S-APKINFIL(declared)`
- **Record layouts (56 items):** `INP-PARMS (13)`, `APKINFIL-IN-RECORD⟵APKINFIL-IN (11)`, `INP-ATTR (10)`, `INP-UAREA (6)`, `GLOBAL-VARIABLES (4)`, `INP-LINE (4)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `AFPWRITE (1)`, `PAGE-COUNT (1)` … (+2 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 5 (ADD 1, MOVE 4); most-fed items `RETURN-CODE`, `INP-LINE`, `INP-RECLEN`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/ACSTCHR.COB` (COBOL)
- **Record layouts (49 items):** `INP-PARMS (13)`, `INP-ATTR (10)`, `INP-UAREA (7)`, `INP-LINE (5)`, `GLOBAL-VARIABLES (4)`, `INP-NEWLINE (4)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `AFPWRITE (1)`, `ACSTCHR-LENGTH (1)`
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 6 (ADD 2, MOVE 3, SUBTRACT 1); most-fed items `INP-NEWLINE`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKDUMIN.COB` (COBOL)
- **Calls:** `CALL FROM`
- **Record layouts (54 items):** `INP-PARMS (13)`, `INP-LINE (11)`, `INP-ATTR (10)`, `INP-UAREA (8)`, `FIRST-LINE-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `ABEND-OPTS (1)`, `AFPWRITE (1)`, `DIV-BY-ZERO (1)`, `PAGE-COUNT (1)` … (+2 more)
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`

### `zOS-Print/ACIF-User-Exit-samples/Cobol Source/APKINLLE.COB` (COBOL)
- **Record layouts (44 items):** `INP-PARMS (13)`, `INP-ATTR (10)`, `INP-REC (8)`, `FIRST-LINE-FLAG (3)`, `INSERT-FLAG (3)`, `PGMNAME (1)`, `ABND-PGM (1)`, `ABEND-CODE (1)`, `LINE-COUNT (1)`, `PAGE-COUNT (1)`, `PAGE-DISP (1)`, `INP-UAREA (1)`
- **Compiler options:** `NUMPROC(PFD)`, `TRUNC(OPT)`
- **Data moves:** 7 (ADD 3, MOVE 4); most-fed items `INP-FLAGSEQ`, `INP-SFID`, `PAGE-DISP`

### `zOS-Tools-and-Toys/msglg610/stdjes2.jcl` (JCL)
- **Calls:** `EXEC PGM MSGLG610`
- **Datasets:** `STEPLIB→KKELLEY.MSGLGPGM.LOAD`, `DATA→KKELLEY.IZB.SYSA.SYSLOG`, `TTLLIB→KKELLEY.MSGRTDB.TBLS`
- **Job flow:** `MSGRATE=MSGLG610`; creates `&&DBIPLIN`, `&&DBMSGIN`, `&&DBRTIN`

### `zOS-Tools-and-Toys/msglg610/stdjes3.jcl` (JCL)
- **Calls:** `EXEC PGM MSGLG212`
- **Datasets:** `STEPLIB→KKELLEY.MSGLGPGM.LOAD`, `DATA→XDCK.SYSLOG.HISTORY`, `DATA→XDCK.SYSLOG.HISTORY`, `TTLLIB→KKELLEY.MSGLGTBL.TEXT`
- **Job flow:** `MSGRATE=MSGLG212`

*(+3 more files with mainframe facts; full detail in `record_data`/`call_site_data`/`dataset_data`.)*

- **Mainframe skeleton completeness:** 71% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: JCL and PROC libraries (15 gaps); application programs (source or load-module list) (3 gaps); scheduler export (CA-7 / Control-M / TWS) (3 gaps).

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1659 literal sites + 18 sites through wrappers = 1677
- **`memory_alloc`:** 37 literal sites + 11 sites through wrappers = 48
- **`panics_and_aborts`:** 337 literal sites + 4 sites through wrappers = 341

- `logMessage` (function, debug_prints, primitive): 9 call sites in 1 files -- `zOSMF/ZosmfRESTClient/src/com/ibm/zosmf/restclient/basic/RestConnection.java`
- `clone` (function, memory_alloc, primitive): 3 call sites in 1 files -- `zOS-Tools-and-Toys/stat/stat.c`
- `catline` (function, memory_alloc, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/rexxc/rexx.c`
- `get_stat` (function, memory_alloc, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/dirsize/dirsize.c`
- `usage` (function, debug_prints, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/rexxc/rexx.c`
- `usage` (function, debug_prints, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/view/view.c`
- `usage` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/rexxc/rexx.c`
- `usage` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `zOS-Tools-and-Toys/view/view.c`
- `get_stat` (function, memory_alloc, primitive): 1 call sites in 1 files -- `zOS-Tools-and-Toys/ifind/ifind.c`
- `getgroup` (function, memory_alloc, via clone): 1 call sites in 1 files -- `zOS-Tools-and-Toys/stat/stat.c`
- `getuser` (function, memory_alloc, via clone): 1 call sites in 1 files -- `zOS-Tools-and-Toys/stat/stat.c`
- `load_prog_ind` (function, debug_prints, primitive): 1 call sites in 1 files -- `zOS-Tools-and-Toys/view/l_unix.c`
*(+5 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2808 call pairs -- scoped 49.1%, unique 1.6%, ambiguous 1.9%, external 47.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 1500 | 59.3% | 2.1% | 3.5% | 35.2% |
| rexx | 434 | 82.3% | 0.0% | 0.0% | 17.7% |
| c | 409 | 21.3% | 2.7% | 0.0% | 76.0% |
| python | 339 | 9.4% | 0.0% | 0.0% | 90.6% |
| shell | 43 | 7.0% | 0.0% | 0.0% | 93.0% |
| cobol | 36 | 22.2% | 8.3% | 0.0% | 69.4% |
| html | 17 | 0.0% | 0.0% | 0.0% | 100.0% |
| perl | 13 | 0.0% | 0.0% | 0.0% | 100.0% |
| hlasm | 10 | 0.0% | 0.0% | 0.0% | 100.0% |
| jcl | 5 | 20.0% | 0.0% | 0.0% | 80.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 187 source files by call graph, 8 headers by include count, 221 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfPrintStream.java` | 65 | 81 | 115 |
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfStream.java` | 38 (+1 possible) | 41 | 31 |
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfEntity.java` | 28 | 31 | 42 |
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/SmfRecord.java` | 26 (+4 possible) | 38 | 37 |
| `SMF-Tools/SMF_CORE/src/com/ibm/smf/format/Triplet.java` | 25 | 29 | 10 |

| Header | Files that include it |
|---|---|
| `SMF-Tools/SMF84Formatter/smf84fmt.h` | 1 |
| `SMF-Tools/SMFReal/smfreal.h` | 1 |
| `zOS-Tools-and-Toys/ping/netinet/in_systm.h` | 1 |
| `zOS-Tools-and-Toys/ping/netinet/ip.h` | 1 |
| `zOS-Tools-and-Toys/ping/netinet/ip_icmp.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| matplotlib | 5 | 10 | 0 |
| numpy | 5 | 5 | 0 |
| pandas | 5 | 5 | 0 |
| requests | 5 | 10 | 0 |
| urllib3 | 1 | 1 | 0 |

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
