# ARCHITECTURAL_BRIEF: platform_dalvik
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/aosp-mirror/platform_dalvik.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1264 analyzed artifact(s), 207610 LOC.
- **Load-bearing artifact:** `dx/src/com/android/dx/util/FixedSizeList.java` -- 106 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `dx/src/com/android/dx/command/dexer/Main.java` -- pulls in 62 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `dx/tests/128-multidex-option-overflow/src/FillerField.java` at magnitude 66826.04 (structural weight, not risk).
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
| Total Artifacts | 1874 |
| Analyzed Artifacts (Scanned) | 1264 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 610 |
| Total LOC | 207610 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 67.4% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5639 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2125 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.8269 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 28 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 754 | 205105 | 59.7% |
| PLAINTEXT | 345 | 0 | 27.3% |
| SHELL | 152 | 1728 | 12.0% |
| HTML | 9 | 78 | 0.7% |
| BATCH | 2 | 156 | 0.2% |
| MAKEFILE | 1 | 8 | 0.1% |
| C | 1 | 535 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1264 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Large Core Modules (3) 21%, State Mutators Files 6%, Encapsulated Accessors Files 6%, Interface Declarations Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 919 | 72.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 345 | 27.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 610*

**Composition by Extension & Reason:**
- `.class`: 289x Excluded (Explicitly Denied Extension: '.class')
- `.j`: 179x Excluded (Unsupported Extension: '.j')
- `no_extension`: 105x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 11x Excluded (ignored directory: docs)
- `.bp`: 4x Excluded (Unsupported Extension: '.bp'), 3x Unsupported Format (.bp)
- `.css`: 4x Excluded (ignored directory: docs)
- `.jar`: 4x Excluded (Explicitly Denied Extension: '.jar')
- `.java`: 1x Excluded (Saturation: Line 4 exceeds 500 chars), 1x Unrecognized Syntax (Dense Structure / Global Regex Timeout), 1x Excluded (Machine-Generated Source Code Signature: 186 LOC)
- `.rules`: 2x Excluded (Unsupported Extension: '.rules')
- `.list`: 2x Excluded (Unsupported Extension: '.list')
- `.txt`: 1x Excluded (ignored directory: docs)
- `.js`: 1x Excluded (ignored directory: docs)
- `.flags`: 1x Excluded (Unsupported Extension: '.flags')
- `.awk`: 1x Excluded (Unsupported Extension: '.awk')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.2 | 12.0 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.8 | 39.7 | 52.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.8 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.0 | 7.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 93.3 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 17.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 17.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1298 | 343 | 3 | `dx/tests/141-invoke-polymorphic-varhandles/VarHandleDexTest.java` |
| cleanup | 152 | 63 | 0 | `dx/src/com/android/dx/command/dexer/Main.java` |
| guards | 8615 | 623 | 15 | `dexgen/src/com/android/dexgen/dex/code/DalvOps.java` |
| danger | 4451 | 548 | 11 | `dx/src/com/android/dx/command/dexer/Main.java` |
| concurrency | 139 | 30 | 0 | `dx/tests/141-invoke-polymorphic-varhandles/VarHandleDexTest.java` |
| connectivity | 140059 | 749 | 14 | `dx/tests/128-multidex-option-overflow/src/FillerField.java` |
| io | 95 | 42 | 0 | `dx/tests/129-numthread-deterministic/run` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 7 | 5 | 0 | `dx/src/com/android/dx/merge/DexMerger.java` |
| serialization | 0 | 0 | 0 | - |
| regex | 54 | 34 | 0 | `dx/tests/135-invoke-custom/run` |
| events | 0 | 0 | 0 | - |
| tests | 254 | 23 | 0 | `dx/junit-tests/com/android/dex/EncodedValueReaderTest.java` |
| docs | 8681 | 635 | 17 | `dx/src/com/android/dx/rop/code/Rops.java` |
| debt | 485 | 148 | 1 | `dx/tests/135-invoke-custom/src/invokecustom/InvokeCustom.java` |
| mutation | 19584 | 647 | 40 | `dx/src/com/android/dx/cf/code/Ropper.java` |
| dead_code | 1562 | 355 | 4 | `dx/junit-tests/com/android/dx/util/BitsTest.java` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 83 | 50 | 0 | `dx/etc/dx` |
| ui | 8 | 8 | 0 | `dx/src/com/android/dx/cf/attrib/package.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `dx/tests/129-numthread-deterministic/run` (Hits: 6)
- `dx/tests/130-numthread-multidex-deterministic/run` (Hits: 6)
- `dx/tests/run-test` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **FixedSizeList.java** (`dx/src/com/android/dx/util/FixedSizeList.java`) — 106 inbound connections
2. **Type.java** (`dx/src/com/android/dx/rop/type/Type.java`) — 88 inbound connections
3. **Hex.java** (`dx/src/com/android/dx/util/Hex.java`) — 86 inbound connections
4. **Constant.java** (`dx/src/com/android/dx/rop/cst/Constant.java`) — 85 inbound connections
5. **AnnotatedOutput.java** (`dx/src/com/android/dx/util/AnnotatedOutput.java`) — 78 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Main.java** (`dx/src/com/android/dx/command/dexer/Main.java`) — 62 outbound dependencies
2. **CfTranslator.java** (`dx/src/com/android/dx/dex/cf/CfTranslator.java`) — 52 outbound dependencies
3. **StdAttributeFactory.java** (`dx/src/com/android/dx/cf/direct/StdAttributeFactory.java`) — 45 outbound dependencies
4. **IndexMap.java** (`dx/src/com/android/dx/merge/IndexMap.java`) — 36 outbound dependencies
5. **ConstantPoolParser.java** (`dx/src/com/android/dx/cf/cst/ConstantPoolParser.java`) — 35 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parseInstruction` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/code/BytecodeArray.java`) -> Impact: **392.1** | LOC: 602
  * *Intent:* * <li>Numeric conversion ops ({@code i2l}, etc.) are left alone * to avoid too much confustion, but their {@code type} is * the pushed type. E.g., {@c...
- `visitNoArgs` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/code/Simulator.java`) -> Impact: **220.6** | LOC: 297
  * *Intent:* /** {@inheritDoc} */
- `run` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/code/ValueAwareMachine.java`) -> Impact: **210.4** | LOC: 168
  * *Intent:* /** {@inheritDoc} */
- `jopToRopOpcode` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/code/RopperMachine.java`) -> Impact: **183.8** | LOC: 247
  * *Intent:* /** * Gets the register opcode for the given Java opcode. * */
- `ropFor` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/rop/code/Rops.java`) -> Impact: **142.8** | LOC: 128
  * *Intent:* * shared instance. * * <p><b>Note:</b> This method does not do complete error checking on * its arguments, and so it may return an instance which seem...
- `ropFor` **(Many-Argument Workhorses)** (@ `dexgen/src/com/android/dexgen/rop/code/Rops.java`) -> Impact: **137.7** | LOC: 116
  * *Intent:* * shared instance. * * <p><b>Note:</b> This method does not do complete error checking on * its arguments, and so it may return an instance which seem...
- `run` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/code/RopperMachine.java`) -> Impact: **134.6** | LOC: 371
  * *Intent:* /** {@inheritDoc} */
- `parseFlags` **(Compute Cores)** (@ `dx/src/com/android/dx/command/dexer/Main.java`) -> Impact: **110.8** | LOC: 123
- `dopFor` **(Compute Cores)** (@ `dx/src/com/android/dx/dex/code/RopToDop.java`) -> Impact: **98.8** | LOC: 137
  * *Intent:* /** * Returns the dalvik opcode appropriate for the given register-based * instruction. * * {@link Dops} */
- `parse0` **(Many-Argument Workhorses)** (@ `dx/src/com/android/dx/cf/direct/StdAttributeFactory.java`) -> Impact: **98.5** | LOC: 118
  * *Intent:* /** {@inheritDoc} */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `dx/tests/128-multidex-option-overflow/src` | 2 | 133652.08 | 0.0% | 0.0% |
| `dx/src/com/android/dx/cf/code` | 27 | 5473.68 | 25.02% | 31.12% |
| `dx/src/com/android/dx/dex/file` | 55 | 3856.42 | 14.78% | 69.13% |
| `dx/src/com/android/dx/ssa` | 24 | 3685.8 | 28.21% | 36.0% |
| `dexgen/src/com/android/dexgen/dex/file` | 50 | 3634.78 | 14.49% | 82.56% |
| `dx/src/com/android/dx/dex/code` | 31 | 3386.02 | 19.74% | 42.6% |
| `dexgen/src/com/android/dexgen/dex/code` | 32 | 3302.92 | 18.52% | 41.19% |
| `dx/src/com/android/dx/rop/code` | 29 | 3139.96 | 14.59% | 5.19% |
| `dexgen/src/com/android/dexgen/rop/code` | 27 | 2887.28 | 14.95% | 20.52% |
| `dexgen/src/com/android/dexgen/util` | 29 | 1829.84 | 15.22% | 25.89% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `dexgen/src/com/android/dexgen/util/Output.java` -> **100.0%** Exposure
- `dx/src/com/android/dx/cf/code/LocalsArray.java` -> **100.0%** Exposure
- `dx/src/com/android/dx/cf/code/Machine.java` -> **100.0%** Exposure
- `dx/src/com/android/dx/util/Output.java` -> **100.0%** Exposure
- `dexgen/src/com/android/dexgen/dex/file/Section.java` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `dexgen/src/com/android/dexgen/dex/code/OutputFinisher.java` -> **100.0%** Exposure
- `dexgen/src/com/android/dexgen/dex/code/RopToDop.java` -> **100.0%** Exposure
- `dexgen/src/com/android/dexgen/rop/code/LocalVariableExtractor.java` -> **100.0%** Exposure
- `dexgen/src/com/android/dexgen/rop/code/RopMethod.java` -> **100.0%** Exposure
- `dexgen/src/com/android/dexgen/util/BitIntSet.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `dx/junit-tests/com/android/dx/util/BitsTest.java` -> **28** Orphaned Functions | **0** Duplicates
- `dexgen/src/com/android/dexgen/dex/file/ClassDefItem.java` -> **21** Orphaned Functions | **0** Duplicates
- `dexgen/src/com/android/dexgen/dex/file/DexFile.java` -> **21** Orphaned Functions | **0** Duplicates
- `dx/src/com/android/dx/cf/code/BaseMachine.java` -> **21** Orphaned Functions | **0** Duplicates
- `dx/tests/070-dex-multianewarray/Blort.java` -> **18** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `8` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3380` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `dx/tests/128-multidex-option-overflow/src/FillerField.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.725)
- **Top Global Matches:** file_cluster_2: 4.725, file_cluster_17: 6.332, file_cluster_15: 7.425
- **Magnitude:** 66826.04 | **LOC:** 65503 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (20.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 65501`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/tests/128-multidex-option-overflow/src/FillerStatic.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.725)
- **Top Global Matches:** file_cluster_2: 4.725, file_cluster_17: 6.332, file_cluster_15: 7.425
- **Magnitude:** 66826.04 | **LOC:** 65503 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (20.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 65501`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/src/com/android/dx/command/dexer/Main.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.403)
- **Top Global Matches:** file_cluster_4: 10.403, file_cluster_5: 10.708, file_cluster_12: 11.083
- **Magnitude:** 1062.74 | **LOC:** 1975 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **62**; blast radius 0.443; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 53.0612% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseFlags` **(Compute Cores)** (Impact: 110.8)
  * `dumpMethod` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* /** * Dumps any method with the given name in the given file. * * method(s) */
  * `processAllFiles` **(I/O & Config Routines)** (Impact: 31.6)
    * *Intent:* /** * Constructs the output {@link DexFile}, fill it in with all the * specified classes, and popula...
  * `parse` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* /** * Parses all command-line arguments and updates the state of the {@code Arguments} object * acco...
  * `processFileBytes` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* /** * Processes one file, which may be either a class or a resource. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 124 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 245`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 173`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 91`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 37):` com.android.dex.Dex, com.android.dex.DexException, com.android.dex.DexFormat, com.android.dex.util.FileUtils, com.android.dx.Version, com.android.dx.cf.code.SimException, com.android.dx.cf.direct.ClassPathOpener, com.android.dx.cf.direct.ClassPathOpener.FileNameFilter...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/src/com/android/dx/rop/code/Rops.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.404)
- **Top Global Matches:** file_cluster_12: 9.404, file_cluster_4: 10.329, file_cluster_7: 11.119
- **Magnitude:** 835.06 | **LOC:** 2132 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **10**; blast radius 0.823; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ropFor` **(Many-Argument Workhorses)** (Impact: 142.8)
    * *Intent:* * shared instance. * * <p><b>Note:</b> This method does not do complete error checking on * its argu...
  * `pickBinaryOp` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* * Returns the appropriate binary arithmetic rop for the given type * and arguments. The result is a ...
  * `opConv` **(Compute Cores)** (Impact: 47.0)
    * *Intent:* /** * Returns the appropriate {@code conv} rop for the given types. The * result is a shared instanc...
  * `pickIf` **(Many-Argument Workhorses)** (Impact: 33.6)
    * *Intent:* /** * Helper for all the {@code if*}-related methods, which * checks types and picks one of the four...
  * `opNewArray` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* /** * Returns the appropriate {@code new-array} rop for the given * type. The result is a shared ins...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 474`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 253`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 259`, Immutability (const/readonly/final) `immutability_locks: 208`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.823
  * `Betweenness (structural):` 0.000435 | `Closeness (structural):` 0.015574
  * `Imports (Out-Degree: 14):` com.android.dx.rop.cst.Constant, com.android.dx.rop.cst.CstBaseMethodRef, com.android.dx.rop.cst.CstCallSiteRef, com.android.dx.rop.cst.CstMethodRef, com.android.dx.rop.cst.CstType, com.android.dx.rop.type.Prototype, com.android.dx.rop.type.StdTypeList, com.android.dx.rop.type.Type...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `dexgen/src/com/android/dexgen/rop/code/Rops.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.506)
- **Top Global Matches:** file_cluster_12: 9.506, file_cluster_4: 10.226, file_cluster_7: 11.238
- **Magnitude:** 815.92 | **LOC:** 2087 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.511; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.8%), Complexity Load (formerly Cognitive Load) (9.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ropFor` **(Many-Argument Workhorses)** (Impact: 137.7)
    * *Intent:* * shared instance. * * <p><b>Note:</b> This method does not do complete error checking on * its argu...
  * `pickBinaryOp` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* * Returns the appropriate binary arithmetic rop for the given type * and arguments. The result is a ...
  * `opConv` **(Compute Cores)** (Impact: 39.9)
    * *Intent:* /** * Returns the appropriate {@code conv} rop for the given types. The * result is a shared instanc...
  * `pickIf` **(Many-Argument Workhorses)** (Impact: 33.6)
    * *Intent:* /** * Helper for all the {@code if*}-related methods, which * checks types and picks one of the four...
  * `opNewArray` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* /** * Returns the appropriate {@code new-array} rop for the given * type. The result is a shared ins...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 463`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 252`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 257`, Immutability (const/readonly/final) `immutability_locks: 208`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.511
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.001781
  * `Imports (Out-Degree: 11):` com.android.dexgen.rop.cst.Constant, com.android.dexgen.rop.cst.CstBaseMethodRef, com.android.dexgen.rop.cst.CstMethodRef, com.android.dexgen.rop.cst.CstType, com.android.dexgen.rop.type.Prototype, com.android.dexgen.rop.type.StdTypeList, com.android.dexgen.rop.type.Type, com.android.dexgen.rop.type.TypeBearer...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/cf/code/BytecodeArray.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.974)
- **Top Global Matches:** file_cluster_4: 6.974, file_cluster_12: 8.479, file_cluster_15: 8.795
- **Magnitude:** 805.94 | **LOC:** 1440 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **15**; blast radius 0.607; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Connectivity (formerly Api Exposure) (55.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseInstruction` **(Many-Argument Workhorses)** (Impact: 392.1)
    * *Intent:* * <li>Numeric conversion ops ({@code i2l}, etc.) are left alone * to avoid too much confustion, but ...
  * `parseNewarray` **(Many-Argument Workhorses)** (Impact: 83.5)
    * *Intent:* /** * Helper to deal with {@code newarray}. * */
  * `parseWide` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* /** * Helper to deal with {@code wide}. * */
  * `parseTableswitch` **(Stateful Encapsulated Methods)** (Impact: 8.7)
    * *Intent:* /** * Helper to deal with {@code tableswitch}. * */
  * `processWorkSet` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* /** * Processes the given "work set" by repeatedly finding the lowest bit * in the set, clearing it,...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 271`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.607
  * `Betweenness (structural):` 0.000126 | `Closeness (structural):` 0.008709
  * `Imports (Out-Degree: 19):` com.android.dx.rop.cst.Constant, com.android.dx.rop.cst.ConstantPool, com.android.dx.rop.cst.CstDouble, com.android.dx.rop.cst.CstFloat, com.android.dx.rop.cst.CstInteger, com.android.dx.rop.cst.CstInvokeDynamic, com.android.dx.rop.cst.CstKnownNull, com.android.dx.rop.cst.CstLiteralBits...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/cf/code/Ropper.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_12: 7.19, file_cluster_5: 7.738, file_cluster_7: 9.641
- **Magnitude:** 784.48 | **LOC:** 1802 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **32**; blast radius 0.516; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (34.9%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processBlock` **(Many-Argument Workhorses)** (Impact: 81.8)
    * *Intent:* /** * Processes the given block. * * which this method may add to */
  * `mergeAndWorkAsNecessary` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* /** * Helper for {@link #processBlock}, which merges frames and * adds to the work set, as necessary...
  * `copyBlock` **(Many-Argument Workhorses)** (Impact: 17.3)
    * *Intent:* /** * Copies a basic block, mapping its successors along the way. * */
  * `addSetupBlocks` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* /** * Constructs and adds the blocks that perform setup for the rest of * the method. This includes ...
  * `forEachNonSubBlockDepthFirst0` **(Stateful Encapsulated Methods)** (Impact: 13.5)
    * *Intent:* /** * Visits each block once in depth-first successor order, ignoring * {@code jsr} targets. Worker ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 426
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 192`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 91`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.516
  * `Betweenness (structural):` 0.000236 | `Closeness (structural):` 0.004311
  * `Imports (Out-Degree: 46):` com.android.dx.cf.iface.MethodList, com.android.dx.dex.DexOptions, com.android.dx.rop.code.AccessFlags, com.android.dx.rop.code.BasicBlock, com.android.dx.rop.code.BasicBlockList, com.android.dx.rop.code.Insn, com.android.dx.rop.code.InsnList, com.android.dx.rop.code.PlainCstInsn...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/merge/DexMerger.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.792)
- **Top Global Matches:** file_cluster_12: 7.792, file_cluster_16: 7.934, file_cluster_15: 8.523
- **Magnitude:** 686.38 | **LOC:** 1202 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 0.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Complexity Load (formerly Cognitive Load) (65.4%), Debt Markers (formerly Tech Debt) (8.0%)
- **Documentation Coverage:** 82.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformDebugInfoItem` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `transformCode` **(Stateful Encapsulated Methods)** (Impact: 12.1)
  * `readIntoMap` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `readSortableTypes` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* /** * Reads just enough data on each class so that we can sort it and then find * it later. */
  * `getSortedTypes` **(I/O & Config Routines)** (Impact: 9.7)
    * *Intent:* /** * Returns the union of classes from both files, sorted in order such that * a class is always pr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Documentation Blocks `doc: 20`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.799
  * `Betweenness (structural):` 0.000251 | `Closeness (structural):` 0.003167
  * `Imports (Out-Degree: 22):` com.android.dex.Annotation, com.android.dex.CallSiteId, com.android.dex.ClassData, com.android.dex.ClassDef, com.android.dex.Code, com.android.dex.Dex, com.android.dex.DexException, com.android.dex.DexIndexOverflowException...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/cf/code/RopperMachine.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.524)
- **Top Global Matches:** file_cluster_4: 10.524, file_cluster_6: 11.828, file_cluster_12: 13.266
- **Magnitude:** 662.12 | **LOC:** 1033 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 0.453; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (52.3%)
- **Documentation Coverage:** 3.0303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jopToRopOpcode` **(Many-Argument Workhorses)** (Impact: 183.8)
    * *Intent:* /** * Gets the register opcode for the given Java opcode. * */
  * `run` **(Many-Argument Workhorses)** (Impact: 134.6)
    * *Intent:* /** {@inheritDoc} */
  * `getSources` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /** * Helper for {@link #run}, which gets the list of sources for the. * instruction. * * instructio...
  * `updateReturnOp` **(Stateful Encapsulated Methods)** (Impact: 13.3)
    * *Intent:* /** * Sets or updates the information about the return block. * */
  * `RopperMachine` **(Many-Argument Workhorses)** (Impact: 10.5)
    * *Intent:* /** * Constructs an instance. * * that defines {@code method}. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.453
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.002586
  * `Imports (Out-Degree: 45):` com.android.dx.cf.iface.Method, com.android.dx.cf.iface.MethodList, com.android.dx.rop.code.AccessFlags, com.android.dx.rop.code.FillArrayDataInsn, com.android.dx.rop.code.Insn, com.android.dx.rop.code.InvokePolymorphicInsn, com.android.dx.rop.code.PlainCstInsn, com.android.dx.rop.code.PlainInsn...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/ssa/back/FirstFitLocalCombiningAllocator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.885)
- **Top Global Matches:** file_cluster_12: 6.885, file_cluster_5: 7.242, file_cluster_16: 9.448
- **Magnitude:** 635.02 | **LOC:** 1260 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.464; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Complexity Load (formerly Cognitive Load) (38.3%)
- **Documentation Coverage:** 5.3571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findAnyFittingRange` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* /** * Finds an unreserved range that will fit the sources of the * specified instruction. Does not b...
  * `fitPlanForRange` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /** * Attempts to build a plan for fitting a range of sources into rop * registers. * * the category...
  * `findRangeAndAdjust` **(Compute Cores)** (Impact: 21.5)
    * *Intent:* /** * Find a contiguous rop register range that fits the specified * instruction's sources. First, t...
  * `handleCheckCastResults` **(I/O & Config Routines)** (Impact: 14.7)
    * *Intent:* /** * Handles check cast results to reuse the same source register. * Inserts a move if it can't map...
  * `tryMapRegs` **(Stateful Encapsulated Methods)** (Impact: 14.4)
    * *Intent:* /** * Tries to map a list of SSA registers into the a rop reg, marking * used rop space as reserved....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 57`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.464
  * `Betweenness (structural):` 0.000629 | `Closeness (structural):` 0.007522
  * `Imports (Out-Degree: 22):` com.android.dx.dex.DexOptions, com.android.dx.rop.code.CstInsn, com.android.dx.rop.code.LocalItem, com.android.dx.rop.code.RegOps, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList, com.android.dx.rop.code.Rop, com.android.dx.rop.cst.CstInteger...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/io/instructions/InstructionCodec.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.306)
- **Top Global Matches:** file_cluster_12: 7.306, file_cluster_5: 9.578, file_cluster_7: 9.587
- **Magnitude:** 595.0 | **LOC:** 1113 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 1.601; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.3%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 95.082% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Compute Cores)** (Impact: 23.3)
  * `FORMAT_FILL_ARRAY_DATA_PAYLOAD` **(Type Conversions)** (Impact: 21.8)
  * `decodeRegisterList` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /** * Helper method that decodes any of the register-list formats. */
  * `encode` **(Type Conversions)** (Impact: 13.2)
  * `codeUnit` **(Stateful Encapsulated Methods)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.601
  * `Betweenness (structural):` 0.001827 | `Closeness (structural):` 0.026076
  * `Imports (Out-Degree: 21):` com.android.dex.DexException, com.android.dx.io.IndexType, com.android.dx.io.OpcodeInfo, com.android.dx.io.Opcodes, com.android.dx.util.Hex, java.io.EOFException, java.util.Arrays
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/cf/code/Simulator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.904)
- **Top Global Matches:** file_cluster_4: 8.904, file_cluster_6: 9.237, file_cluster_12: 14.08
- **Magnitude:** 554.56 | **LOC:** 956 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.453; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.1%), Guard Balance (formerly Safety Score) (57.6%), Complexity Load (formerly Cognitive Load) (27.2%)
- **Documentation Coverage:** 17.0732% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitNoArgs` **(Many-Argument Workhorses)** (Impact: 220.6)
    * *Intent:* /** {@inheritDoc} */
  * `visitConstant` **(Many-Argument Workhorses)** (Impact: 58.9)
    * *Intent:* /** {@inheritDoc} */
  * `visitBranch` **(Many-Argument Workhorses)** (Impact: 53.8)
    * *Intent:* /** {@inheritDoc} */
  * `visitLocal` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* /** {@inheritDoc} */
  * `checkInvokeInterfaceSupported` **(Many-Argument Workhorses)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.453
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.002981
  * `Imports (Out-Degree: 27):` com.android.dex.DexFormat, com.android.dx.dex.DexOptions, com.android.dx.rop.code.LocalItem, com.android.dx.rop.cst.Constant, com.android.dx.rop.cst.CstFieldRef, com.android.dx.rop.cst.CstInteger, com.android.dx.rop.cst.CstInterfaceMethodRef, com.android.dx.rop.cst.CstInvokeDynamic...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/ssa/SCCP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.754)
- **Top Global Matches:** file_cluster_6: 10.754, file_cluster_8: 14.82, file_cluster_4: 16.202
- **Magnitude:** 514.26 | **LOC:** 681 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.443; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (43.7%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simulateBranch` **(Compute Cores)** (Impact: 61.0)
    * *Intent:* /** * Simulates branch insns, if possible. Adds reachable successor blocks * to the CFG worklists. *...
  * `simulateMath` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* /** * Simulates math insns, if possible. * */
  * `simulateStmt` **(Compute Cores)** (Impact: 41.7)
    * *Intent:* /** * Simulates a statement and set the result lattice value. */
  * `run` **(I/O & Config Routines)** (Impact: 17.7)
  * `simulatePhi` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* /** * Simulates a PHI node and set the lattice for the result * to the appropriate value. * Meet val...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` com.android.dx.rop.code.CstInsn, com.android.dx.rop.code.Insn, com.android.dx.rop.code.PlainInsn, com.android.dx.rop.code.RegOps, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList, com.android.dx.rop.code.Rop, com.android.dx.rop.code.Rops...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/src/com/android/dx/ssa/EscapeAnalysis.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.433)
- **Top Global Matches:** file_cluster_4: 9.433, file_cluster_5: 9.584, file_cluster_12: 10.469
- **Magnitude:** 504.2 | **LOC:** 847 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.443; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Debt Markers (formerly Tech Debt) (45.8%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processUse` **(Many-Argument Workhorses)** (Impact: 66.7)
    * *Intent:* /** * Handles non-phi uses of new objects. Checks to see how instruction is * used and updates the e...
  * `replaceUse` **(Many-Argument Workhorses)** (Impact: 32.9)
    * *Intent:* /** * Replaces the use for a scalar replaceable array. Gets and puts become * move instructions, and...
  * `processMoveResultPseudoInsn` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* /** * Determine the origin of a move result pseudo instruction that generates * an object. Creates a...
  * `processInsn` **(Stateful Encapsulated Methods)** (Impact: 14.0)
    * *Intent:* /** * Process a single instruction, looking for new objects resulting from * move result or move par...
  * `insertPlainInsnBefore` **(Stateful Encapsulated Methods)** (Impact: 13.6)
    * *Intent:* /** * Inserts a new PlainInsn before the given instruction. * TODO: move this somewhere more appropr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` com.android.dx.rop.code.Exceptions, com.android.dx.rop.code.FillArrayDataInsn, com.android.dx.rop.code.Insn, com.android.dx.rop.code.PlainCstInsn, com.android.dx.rop.code.PlainInsn, com.android.dx.rop.code.RegOps, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/src/com/android/dx/cf/direct/StdAttributeFactory.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.801)
- **Top Global Matches:** file_cluster_12: 8.801, file_cluster_7: 9.373, file_cluster_5: 9.742
- **Magnitude:** 441.06 | **LOC:** 862 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **45**; blast radius 0.768; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%), Complexity Load (formerly Cognitive Load) (16.4%)
- **Documentation Coverage:** 3.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse0` **(Many-Argument Workhorses)** (Impact: 98.5)
    * *Intent:* /** {@inheritDoc} */
  * `code` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /** * Parses a {@code Code} attribute. */
  * `parseBootstrapMethods` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `parseLocalVariables` **(Many-Argument Workhorses)** (Impact: 17.0)
    * *Intent:* /** * Parse the table part of either a {@code LocalVariableTable} * or a {@code LocalVariableTypeTab...
  * `innerClasses` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* /** * Parses an {@code InnerClasses} attribute. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.768
  * `Betweenness (structural):` 0.000518 | `Closeness (structural):` 0.006334
  * `Imports (Out-Degree: 52):` com.android.dx.cf.attrib.AttAnnotationDefault, com.android.dx.cf.attrib.AttBootstrapMethods, com.android.dx.cf.attrib.AttCode, com.android.dx.cf.attrib.AttConstantValue, com.android.dx.cf.attrib.AttDeprecated, com.android.dx.cf.attrib.AttEnclosingMethod, com.android.dx.cf.attrib.AttExceptions, com.android.dx.cf.attrib.AttInnerClasses...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/dex/code/OutputFinisher.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.596)
- **Top Global Matches:** file_cluster_5: 7.596, file_cluster_12: 8.184, file_cluster_7: 9.539
- **Magnitude:** 439.68 | **LOC:** 947 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.745; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.5%), Complexity Load (formerly Cognitive Load) (38.7%)
- **Documentation Coverage:** 20.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `align64bits` **(Compute Cores)** (Impact: 32.5)
  * `performExpansion` **(Stateful Encapsulated Methods)** (Impact: 20.1)
    * *Intent:* /** * Helper for {@link #massageInstructions}, which constructs a * replacement list, where each {li...
  * `addConstants` **(Stateful Encapsulated Methods)** (Impact: 18.4)
    * *Intent:* /** * Helper for {@link #getAllConstants} which adds all the info for * a single instruction. * */
  * `addConstants` **(Stateful Encapsulated Methods)** (Impact: 11.7)
    * *Intent:* /** * Helper for {@link #getAllConstants} which adds all the info for * a single {@code RegisterSpec...
  * `hasLocalInfo` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* /** * Helper for {@link #add} which scrutinizes a single * instruction for local variable informatio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 35`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.745
  * `Betweenness (structural):` 0.00063 | `Closeness (structural):` 0.005458
  * `Imports (Out-Degree: 26):` com.android.dex.DexException, com.android.dx.dex.DexOptions, com.android.dx.io.Opcodes, com.android.dx.rop.code.LocalItem, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList, com.android.dx.rop.code.RegisterSpecSet, com.android.dx.rop.code.SourcePosition...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/ssa/SsaMethod.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.509)
- **Top Global Matches:** file_cluster_5: 6.509, file_cluster_7: 8.497, file_cluster_12: 8.547
- **Magnitude:** 419.38 | **LOC:** 858 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **17**; blast radius 1.642; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Connectivity (formerly Api Exposure) (52.8%)
- **Documentation Coverage:** 8.046% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deleteInsns` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* /** * Deletes all insns in the set from this method. * */
  * `forEachBlockDepthFirst` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* /** * Walks the basic block tree in depth-first order, calling the visitor * method once for every b...
  * `updateOneDefinition` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* /** * Updates a single definition. * * a definition * be no longer considered a definition by this i...
  * `isRegALocal` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** * Checks to see if the given SSA reg is ever associated with a local * local variable. Each SSA ...
  * `onSourceChanged` **(Compute Cores)** (Impact: 8.8)
    * *Intent:* /** * Updates the use list for a single change in source register. * * applicable */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 82`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.642
  * `Betweenness (structural):` 0.000383 | `Closeness (structural):` 0.015044
  * `Imports (Out-Degree: 16):` com.android.dx.rop.code.BasicBlockList, com.android.dx.rop.code.Insn, com.android.dx.rop.code.PlainInsn, com.android.dx.rop.code.RegOps, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList, com.android.dx.rop.code.Rop, com.android.dx.rop.code.RopMethod...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/ssa/SsaBasicBlock.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.948)
- **Top Global Matches:** file_cluster_12: 5.948, file_cluster_5: 7.435, file_cluster_15: 8.416
- **Magnitude:** 418.08 | **LOC:** 1012 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **19**; blast radius 1.475; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Connectivity (formerly Api Exposure) (53.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scheduleUseBeforeAssigned` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* /** * Ensures that all move operations in this block occur such that * reads of any register happen ...
  * `scheduleMovesFromPhis` **(I/O & Config Routines)** (Impact: 16.0)
    * *Intent:* /** * Sorts move instructions added via {@code addMoveToEnd} during * phi removal so that results do...
  * `addMoveToEnd` **(Many-Argument Workhorses)** (Impact: 15.0)
    * *Intent:* /** * Adds a move instruction to the end of this basic block, just * before the last instruction. If...
  * `replaceSuccessor` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* /** * Replaces an old successor with a new successor. This will throw * RuntimeException if {@code o...
  * `newFromRop` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* /** * Creates a new SSA basic block from a ROP form basic block. * * updated */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.475
  * `Betweenness (structural):` 0.000555 | `Closeness (structural):` 0.014291
  * `Imports (Out-Degree: 23):` com.android.dx.rop.code.BasicBlock, com.android.dx.rop.code.BasicBlockList, com.android.dx.rop.code.Insn, com.android.dx.rop.code.InsnList, com.android.dx.rop.code.PlainInsn, com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecList, com.android.dx.rop.code.Rop...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `dexgen/src/com/android/dexgen/dex/code/LocalList.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.843)
- **Top Global Matches:** file_cluster_12: 6.843, file_cluster_5: 8.013, file_cluster_7: 8.217
- **Magnitude:** 379.78 | **LOC:** 949 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 0.708; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Connectivity (formerly Api Exposure) (43.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startLocal` **(Many-Argument Workhorses)** (Impact: 31.7)
    * *Intent:* /** * Starts a local at the given address. * * started local */
  * `debugVerify0` **(Compute Cores)** (Impact: 24.2)
    * *Intent:* /** * Helper for {@link #debugVerify} which does most of the work. */
  * `checkForEmptyRange` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* * Helper for {@link #endLocal}, which handles the cases where * and end local is issued at the same ...
  * `snapshot` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /** * Sets the local state at the given address to the given snapshot. * The first call on this inst...
  * `aboutToProcess` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* /** * Checks the address and other vitals as a prerequisite to * further processing. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 54`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.708
  * `Betweenness (structural):` 0.000722 | `Closeness (structural):` 0.032629
  * `Imports (Out-Degree: 10):` com.android.dexgen.rop.code.RegisterSpec, com.android.dexgen.rop.code.RegisterSpecSet, com.android.dexgen.rop.cst.CstType, com.android.dexgen.rop.cst.CstUtf8, com.android.dexgen.rop.type.Type, com.android.dexgen.util.FixedSizeList, java.io.PrintStream, java.util.ArrayList...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dx/dex/code/LocalList.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.671)
- **Top Global Matches:** file_cluster_12: 6.671, file_cluster_5: 7.708, file_cluster_7: 8.179
- **Magnitude:** 376.78 | **LOC:** 948 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.564; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%), Connectivity (formerly Api Exposure) (41.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startLocal` **(Many-Argument Workhorses)** (Impact: 31.7)
    * *Intent:* /** * Starts a local at the given address. * * started local */
  * `debugVerify0` **(Compute Cores)** (Impact: 24.2)
    * *Intent:* /** * Helper for {@link #debugVerify} which does most of the work. */
  * `checkForEmptyRange` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* * Helper for {@link #endLocal}, which handles the cases where * and end local is issued at the same ...
  * `snapshot` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /** * Sets the local state at the given address to the given snapshot. * The first call on this inst...
  * `aboutToProcess` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* /** * Checks the address and other vitals as a prerequisite to * further processing. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 54`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.564
  * `Betweenness (structural):` 0.000514 | `Closeness (structural):` 0.017162
  * `Imports (Out-Degree: 13):` com.android.dx.rop.code.RegisterSpec, com.android.dx.rop.code.RegisterSpecSet, com.android.dx.rop.cst.CstString, com.android.dx.rop.cst.CstType, com.android.dx.rop.type.Type, com.android.dx.util.FixedSizeList, java.io.PrintStream, java.util.ArrayList...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `dx/src/com/android/dex/Dex.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.855)
- **Top Global Matches:** file_cluster_15: 7.855, file_cluster_11: 7.959, file_cluster_0: 8.068
- **Magnitude:** 362.54 | **LOC:** 820 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **27**; blast radius 6.597; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.3%), Guard Balance (formerly Safety Score) (54.2%)
- **Documentation Coverage:** 84.0237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Dex` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* /** * Creates a new dex buffer from the dex file {@code file}. */
  * `findCatchHandlerIndex` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `readCode` **(I/O & Config Routines)** (Impact: 5.5)
  * `checkBounds` **(Encapsulated Accessors)** (Impact: 5.4)
  * `open` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 80`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 15`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.597
  * `Betweenness (structural):` 0.004478 | `Closeness (structural):` 0.085177
  * `Imports (Out-Degree: 18):` com.android.dex.Code.CatchHandler, com.android.dex.Code.Try, com.android.dex.MethodHandle.MethodHandleType, com.android.dex.util.ByteInput, com.android.dex.util.ByteOutput, com.android.dex.util.FileUtils, java.io.ByteArrayOutputStream, java.io.File...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `dx/junit-tests/com/android/dx/util/BitsTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.479)
- **Top Global Matches:** file_cluster_11: 5.479, file_cluster_15: 7.103, file_cluster_16: 7.429
- **Magnitude:** 360.64 | **LOC:** 346 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.443; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test2_set1` **(I/O & Config Routines)** (Impact: 11.3)
  * `test2_bitCount` **(I/O & Config Routines)** (Impact: 8.2)
  * `test_makeBitSet` **(I/O & Config Routines)** (Impact: 6.0)
  * `test_clear` **(I/O & Config Routines)** (Impact: 5.8)
  * `test_set2` **(I/O & Config Routines)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 82`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.443
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` junit.framework.TestCase
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dx/src/com/android/dx/dex/file/DebugInfoEncoder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.217)
- **Top Global Matches:** file_cluster_5: 8.217, file_cluster_12: 9.345, file_cluster_7: 9.366
- **Magnitude:** 348.66 | **LOC:** 933 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **30**; blast radius 2.684; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (23.0%)
- **Documentation Coverage:** 25.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitHeader` **(Many-Argument Workhorses)** (Impact: 40.2)
    * *Intent:* /** * Emits the header sequence, which consists of LEB128-encoded initial * line number and string i...
  * `emitLocalsAtAddress` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* /** * Emits all local variable activity that occurs at the current * {@link #address} starting at th...
  * `convert0` **(I/O & Config Routines)** (Impact: 15.7)
  * `emitPosition` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* /** * Emits the necessary byte sequences to emit the given position table * entry. This will typical...
  * `entryAnnotationString` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* /** * Returns a string representation of this LocalList entry that is * appropriate for emitting as ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.684
  * `Betweenness (structural):` 0.003476 | `Closeness (structural):` 0.027492
  * `Imports (Out-Degree: 20):` com.android.dex.util.ExceptionWithContext, com.android.dx.dex.code.LocalList, com.android.dx.dex.code.PositionList, com.android.dx.dex.file.DebugInfoConstants.DBG_ADVANCE_LINE, com.android.dx.dex.file.DebugInfoConstants.DBG_ADVANCE_PC, com.android.dx.dex.file.DebugInfoConstants.DBG_END_LOCAL, com.android.dx.dex.file.DebugInfoConstants.DBG_END_SEQUENCE, com.android.dx.dex.file.DebugInfoConstants.DBG_FIRST_SPECIAL...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `dexgen/src/com/android/dexgen/util/ByteArrayAnnotatedOutput.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.486)
- **Top Global Matches:** file_cluster_12: 5.486, file_cluster_15: 8.293, file_cluster_16: 8.791
- **Magnitude:** 348.58 | **LOC:** 640 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 0.779; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.3%), Connectivity (formerly Api Exposure) (53.0%), Complexity Load (formerly Cognitive Load) (35.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enableAnnotations` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* /** * Indicates that this instance should keep annotations. This method may * be called only once pe...
  * `write` **(Many-Argument Workhorses)** (Impact: 13.1)
    * *Intent:* /** {@inheritDoc} */
  * `writeAnnotationsTo` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* /** * Writes the annotated content of this instance to the given writer. * */
  * `alignTo` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** {@inheritDoc} */
  * `annotate` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** {@inheritDoc} */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 49`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.779
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.025161
  * `Imports (Out-Degree: 3):` java.io.IOException, java.io.Writer, java.util.ArrayList
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `dexgen/src/com/android/dexgen/dex/file/DebugInfoEncoder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.597)
- **Top Global Matches:** file_cluster_5: 8.597, file_cluster_12: 9.327, file_cluster_7: 9.436
- **Magnitude:** 348.08 | **LOC:** 921 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **20**; blast radius 2.76; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Complexity Load (formerly Cognitive Load) (24.0%)
- **Documentation Coverage:** 25.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitHeader` **(Many-Argument Workhorses)** (Impact: 40.2)
    * *Intent:* /** * Emits the header sequence, which consists of LEB128-encoded initial * line number and string i...
  * `emitLocalsAtAddress` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* /** * Emits all local variable activity that occurs at the current * {@link #address} starting at th...
  * `convert0` **(I/O & Config Routines)** (Impact: 15.7)
  * `emitPosition` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* /** * Emits the necessary byte sequences to emit the given position table * entry. This will typical...
  * `entryAnnotationString` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* /** * Returns a string representation of this LocalList entry that is * appropriate for emitting as ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.76
  * `Betweenness (structural):` 0.002488 | `Closeness (structural):` 0.034463
  * `Imports (Out-Degree: 19):` com.android.dexgen.dex.code.LocalList, com.android.dexgen.dex.code.PositionList, com.android.dexgen.dex.file.DebugInfoConstants.*, com.android.dexgen.rop.code.RegisterSpec, com.android.dexgen.rop.code.SourcePosition, com.android.dexgen.rop.cst.CstMethodRef, com.android.dexgen.rop.cst.CstType, com.android.dexgen.rop.cst.CstUtf8...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `dx/tests/139-lambda-metafactory/Main.java` (JAVA) | Magnitude: 6.0 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `dx/junit-tests/com/android/dex/EncodedValueReaderTest.java` (JAVA) | Magnitude: 38.44 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Test Assertions (test: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 12)
- `dx/src/com/android/dex/EncodedValue.java` (JAVA) | Magnitude: 22.94 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 6)
- `dx/tests/089-dex-define-object/Object.java` (JAVA) | Magnitude: 26.28 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Public / Exported Surface (api: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 11)
- `dexgen/src/com/android/dexgen/rop/cst/CstLong.java` (JAVA) | Magnitude: 18.74 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Documentation Blocks (doc: 10), Public / Exported Surface (api: 9)
- `dx/src/com/android/dx/io/instructions/DecodedInstruction.java` (JAVA) | Magnitude: 150.32 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Public / Exported Surface (api: 43), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `dx/src/com/android/dx/command/dexer/DxContext.java` (JAVA) | Magnitude: 15.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 8), Imports & Includes (import: 5)
- `dx/src/com/android/dx/dex/code/form/Form10t.java` (JAVA) | Magnitude: 26.02 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Documentation Blocks (doc: 9), Public / Exported Surface (api: 8)
- `dx/src/com/android/dx/merge/SortableType.java` (JAVA) | Magnitude: 70.18 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 17), Variable Declarations (core_var_decl: 10)
- `dx/src/com/android/dx/dex/code/form/Form20t.java` (JAVA) | Magnitude: 26.02 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Documentation Blocks (doc: 9), Public / Exported Surface (api: 8)
- `dx/src/com/android/dx/util/FixedSizeList.java` (JAVA) | Magnitude: 94.5 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Branches & Conditionals (branch: 16), Documentation Blocks (doc: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `dx/src/com/android/dx/cf/attrib/AttBootstrapMethods.java` (JAVA) | Magnitude: 19.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Immutability (const/readonly/final) (immutability_locks: 6)
- `dx/src/com/android/dx/cf/iface/Field.java` (JAVA) | Magnitude: 3.22 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Space Indentation (indent_spaces: 2)
- `dx/src/com/android/dex/DexException.java` (JAVA) | Magnitude: 6.4 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `dexgen/src/com/android/dexgen/rop/FieldList.java` (JAVA) | Magnitude: 7.84 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 4), Documentation Blocks (doc: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `dexgen/src/com/android/dexgen/rop/type/TypeBearer.java` (JAVA) | Magnitude: 11.7 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 6), Documentation Blocks (doc: 6), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `dx/tests/062-dex-synch-method/Blort.java` (JAVA) | Magnitude: 41.34 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 10)
- `dx/src/com/android/dex/Dex.java` (JAVA) | Magnitude: 362.54 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 622), Structural Keywords (return/def/void/export) (structural_boundaries: 223), Variable Declarations (core_var_decl: 134), Calls & Signatures With Arguments (args: 91)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `dexgen/src/com/android/dexgen/dex/file/AnnotationUtils.java` (JAVA) | Magnitude: 106.38 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 35), State Mutation (state_mutation: 28)
- `dx/src/com/android/dx/dex/file/AnnotationUtils.java` (JAVA) | Magnitude: 111.3 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 37), State Mutation (state_mutation: 30)
- `dx/tests/137-dexmerger-dex38/src/invokecustom/InvokeCustom.java` (JAVA) | Magnitude: 69.66 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Print / Console Output (debug_prints: 33), Calls & Signatures With Arguments (args: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `dexgen/src/com/android/dexgen/dex/code/DalvOps.java` (JAVA) | Magnitude: 266.38 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 261), Public / Exported Surface (api: 260), Immutability (const/readonly/final) (immutability_locks: 260), Global State (globals: 259)
- `dx/tests/113-old-style-inner-class/run` (SHELL) | Magnitude: 2.32 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Math & Scientific Calls (scientific: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `dx/tests/069-dex-source-position/Blort.java` (JAVA) | Magnitude: 13.22 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `dx/src/com/android/dx/cf/iface/Method.java` (JAVA) | Magnitude: 3.24 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Space Indentation (indent_spaces: 2)
- `dx/src/com/android/dx/cf/code/SimException.java` (JAVA) | Magnitude: 9.38 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `dx/src/com/android/dx/cf/iface/ParseException.java` (JAVA) | Magnitude: 9.38 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `dx/src/com/android/dx/util/MutabilityException.java` (JAVA) | Magnitude: 9.38 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `dx/src/com/android/dx/ssa/EscapeAnalysis.java` (JAVA) | Magnitude: 504.2 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 485), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Variable Declarations (core_var_decl: 106), Branches & Conditionals (branch: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `dexgen/src/com/android/dexgen/dex/file/EncodedMethod.java` (JAVA) | Magnitude: 63.8 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Documentation Blocks (doc: 13), Public / Exported Surface (api: 11)
- `dexgen/src/com/android/dexgen/dex/file/UniformItemSection.java` (JAVA) | Magnitude: 23.96 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 8), Documentation Blocks (doc: 8)
- `dx/src/com/android/dx/dex/file/UniformItemSection.java` (JAVA) | Magnitude: 23.96 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 8), Documentation Blocks (doc: 8)
- `dexgen/src/com/android/dexgen/dex/file/ClassDefItem.java` (JAVA) | Magnitude: 148.2 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Documentation Blocks (doc: 32), Public / Exported Surface (api: 24)
- `dexgen/src/com/android/dexgen/dex/code/DalvInsnList.java` (JAVA) | Magnitude: 103.8 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `dx/tests/106-verify-object-ops/run` (SHELL) | Magnitude: 6.6 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Branches & Conditionals (branch: 2)
- `dexgen/src/com/android/dexgen/rop/cst/CstString.java` (JAVA) | Magnitude: 33.72 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Documentation Blocks (doc: 13), Public / Exported Surface (api: 12)
- `dx/src/com/android/dx/dex/code/form/Form22b.java` (JAVA) | Magnitude: 32.38 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 11)
- `dx/src/com/android/dx/dex/code/form/Form22s.java` (JAVA) | Magnitude: 32.5 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 11)
- `dx/src/com/android/dx/cf/attrib/AttSourceDebugExtension.java` (JAVA) | Magnitude: 14.1 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 6), Public / Exported Surface (api: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `dx/src/com/android/dex/TypeList.java` -> **Severity: 0.375** (Bridge: 0.0041 * Flux: 91.6827%)
- `dx/src/com/android/dex/Dex.java` -> **Severity: 0.368** (Bridge: 0.0045 * Flux: 82.1476%)
- `dx/src/com/android/dx/dex/file/DebugInfoEncoder.java` -> **Severity: 0.347** (Bridge: 0.0035 * Flux: 99.8462%)
- `dx/src/com/android/dx/dex/file/DexFile.java` -> **Severity: 0.283** (Bridge: 0.0029 * Flux: 98.4863%)
- `dexgen/src/com/android/dexgen/dex/file/DebugInfoEncoder.java` -> **Severity: 0.249** (Bridge: 0.0025 * Flux: 99.881%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `dx/src/com/android/dx/util/Hex.java` -> **Severity: 10.182** (Embedded: 0.1256 * Error Risk: 81.0728%)
- `dexgen/src/com/android/dexgen/util/Hex.java` -> **Severity: 8.868** (Embedded: 0.1094 * Error Risk: 81.0728%)
- `dexgen/src/com/android/dexgen/rop/code/RegisterSpec.java` -> **Severity: 7.403** (Embedded: 0.0968 * Error Risk: 76.4684%)
- `dx/src/com/android/dx/util/FixedSizeList.java` -> **Severity: 7.301** (Embedded: 0.113 * Error Risk: 64.6154%)
- `dexgen/src/com/android/dexgen/util/FixedSizeList.java` -> **Severity: 7.25** (Embedded: 0.1117 * Error Risk: 64.8837%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `dx/tests/089-dex-define-object/Object.java` -> **Severity: 1382.1** (Blast Radius: 13.821 * Doc Risk: 100.0%)
- `dx/src/com/android/dex/Dex.java` -> **Severity: 554.304** (Blast Radius: 6.597 * Doc Risk: 84.0237%)
- `dx/src/com/android/dex/TypeList.java` -> **Severity: 353.1** (Blast Radius: 3.531 * Doc Risk: 100.0%)
- `dx/src/com/android/dex/DexException.java` -> **Severity: 162.75** (Blast Radius: 3.255 * Doc Risk: 50.0%)
- `dx/src/com/android/dx/io/instructions/InstructionCodec.java` -> **Severity: 152.226** (Blast Radius: 1.601 * Doc Risk: 95.082%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 360 literal sites + 5 sites through wrappers = 365
- **`panics_and_aborts`:** 1414 literal sites + 146 sites through wrappers = 1560

- `throwBadType` (function, panics_and_aborts, primitive): 17 call sites in 1 files -- `dexgen/src/com/android/dexgen/rop/code/Rops.java`
- `throwBadType` (function, panics_and_aborts, primitive): 17 call sites in 1 files -- `dx/src/com/android/dx/rop/code/Rops.java`
- `throwBadLength` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `dx/src/com/android/dx/cf/direct/StdAttributeFactory.java`
- `throwSeverelyTruncated` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `dx/src/com/android/dx/cf/direct/StdAttributeFactory.java`
- `fail` (function, panics_and_aborts, primitive): 11 call sites in 5 files -- `dx/src/com/android/dx/cf/code/Simulator.java`
- `throwBadUtf8` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `dexgen/src/com/android/dexgen/rop/cst/CstUtf8.java`
- `throwBadUtf8` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `dx/src/com/android/dx/rop/cst/CstString.java`
- `throwBounds` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `dexgen/src/com/android/dexgen/util/ByteArrayAnnotatedOutput.java`
- `throwBounds` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `dx/src/com/android/dx/util/ByteArrayAnnotatedOutput.java`
- `throwSimException` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `dx/src/com/android/dx/cf/code/OneLocalsArray.java`
- `throwTruncated` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `dx/src/com/android/dx/cf/direct/StdAttributeFactory.java`
- `getStarts0` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `dexgen/src/com/android/dexgen/rop/code/LocalVariableInfo.java`
*(+17 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 17463 call pairs -- scoped 64.7%, unique 0.8%, ambiguous 11.9%, external 22.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 17120 | 65.7% | 0.8% | 12.1% | 21.5% |
| shell | 276 | 6.5% | 0.0% | 0.0% | 93.5% |
| c | 67 | 49.3% | 0.0% | 0.0% | 50.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 737 source files by call graph, 0 headers by include count, 527 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `dx/src/com/android/dx/command/dump/BaseDumper.java` | 41 | 122 | 37 |
| `dx/src/com/android/dex/Dex.java` | 22 (+8 possible) | 78 | 70 |
| `dx/src/com/android/dx/ssa/SsaMethod.java` | 21 (+3 possible) | 55 | 64 |
| `dx/src/com/android/dx/ssa/SsaBasicBlock.java` | 18 (+3 possible) | 45 | 41 |
| `dx/src/com/android/dx/io/instructions/DecodedInstruction.java` | 15 (+2 possible) | 49 | 50 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| junit.framework | 9 | 9 | 0 |
| org.junit | 4 | 15 | 0 |
| org.objectweb | 3 | 21 | 0 |
| dalvik.system | 1 | 1 | 0 |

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
