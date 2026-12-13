# ARCHITECTURAL_BRIEF: Perl-Critic
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Perl-Critic/Perl-Critic.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 279 analyzed artifact(s), 36394 LOC.
- **Load-bearing artifact:** `lib/Perl/Critic/Utils.pm` -- 190 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `t/05_utils_ppi.t` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Perl/Critic/DEVELOPER.pod` at magnitude 4155.47 (structural weight, not risk).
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
| Total Artifacts | 439 |
| Analyzed Artifacts (Scanned) | 279 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 160 |
| Total LOC | 36394 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.6% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4615 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.532 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4553 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 264 | 36229 | 94.6% |
| PLAINTEXT | 9 | 0 | 3.2% |
| MARKDOWN | 3 | 0 | 1.1% |
| YAML | 1 | 109 | 0.4% |
| HTML | 1 | 30 | 0.4% |
| DOCKERFILE | 1 | 26 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 279 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Interface Declarations Files 39%, Declarative / Non-Code 18%, Large Core Modules (3) 13%, Large Core Modules (2) 10%, Parameter Forwarders Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 267 | 95.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 4.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 160*

**Composition by Extension & Reason:**
- `.run`: 136x Excluded (Unsupported Extension: '.run')
- `no_extension`: 8x Unsupported Format (.undeterminable), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unresolved Ambiguity (No Retainable Structure)
- `.pdf`: 2x Excluded (Explicitly Denied Extension: '.pdf')
- `.pl`: 1x Excluded (Machine-Generated Source Code Signature: 306 LOC), 1x Excluded (Machine-Generated Source Code Signature: 848 LOC)
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.developer`: 1x Excluded (Unsupported Extension: '.developer')
- `.release`: 1x Excluded (Unsupported Extension: '.release')
- `.graffle`: 1x Excluded (Unsupported Extension: '.graffle')
- `.el`: 1x Excluded (Unsupported Extension: '.el')
- `.pm`: 1x Excluded (ignored directory: Build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.7 | 17.1 | 11.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.1 | 34.1 | 47.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 51.2 | 59.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.2 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 47.0 | 6.2 | 7.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 97.8 | 0.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.1 | 22.4 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.6 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 78.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 471 | 193 | 4 | `lib/Perl/Critic/Document.pm` |
| cleanup | 62 | 24 | 0 | `lib/Perl/Critic/Policy/InputOutput/RequireCheckedClose.pm` |
| guards | 2065 | 258 | 15 | `lib/Perl/Critic/Utils.pm` |
| danger | 241 | 65 | 2 | `lib/Perl/Critic/Command.pm` |
| concurrency | 5 | 4 | 0 | `lib/Perl/Critic/Policy/BuiltinFunctions/ProhibitSleepViaSelect.pm` |
| connectivity | 1415 | 220 | 8 | `lib/Perl/Critic/Utils.pm` |
| io | 234 | 57 | 2 | `doc/links.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 34 | 10 | 0 | `lib/Perl/Critic/Policy/InputOutput/ProhibitBacktickOperators.pm` |
| time | 41 | 26 | 0 | `lib/Perl/Critic/Policy/BuiltinFunctions/ProhibitSleepViaSelect.pm` |
| serialization | 0 | 0 | 0 | - |
| regex | 914 | 132 | 8 | `lib/Perl/Critic/Utils.pm` |
| events | 18 | 15 | 0 | `lib/Perl/Critic/Policy/Miscellanea/ProhibitUselessNoCritic.pm` |
| tests | 910 | 54 | 7 | `t/01_config.t` |
| docs | 240 | 217 | 1 | `inc/Devel/CheckOS.pm` |
| debt | 277 | 81 | 3 | `t/Variables/RequireLocalizedPunctuationVars.run.PL` |
| mutation | 2787 | 214 | 27 | `lib/Perl/Critic/Config.pm` |
| dead_code | 785 | 157 | 6 | `lib/Perl/Critic/Policy/InputOutput/RequireEncodingWithUTF8Layer.pm` |
| credential | 1 | 1 | 0 | `doc/links.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 10 | 5 | 0 | `lib/Perl/Critic/Utils.pm` |
| ui | 5 | 3 | 0 | `bin/perlcritic` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **5.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `doc/links.html` (Hits: 22)
- `lib/Perl/Critic/Policy/InputOutput/RequireBriefOpen.pm` (Hits: 14)
- `bin/perlcritic` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Utils.pm** (`lib/Perl/Critic/Utils.pm`) — 190 inbound connections
2. **TestUtils.pm** (`lib/Perl/Critic/TestUtils.pm`) — 51 inbound connections
3. **PolicyFactory.pm** (`lib/Perl/Critic/PolicyFactory.pm`) — 22 inbound connections
4. **Constants.pm** (`lib/Perl/Critic/Utils/Constants.pm`) — 10 inbound connections
5. **Internal.pm** (`lib/Perl/Critic/Exception/Fatal/Internal.pm`) — 9 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **05_utils_ppi.t** (`t/05_utils_ppi.t`) — 21 outbound dependencies
2. **TestUtils.pm** (`lib/Perl/Critic/TestUtils.pm`) — 20 outbound dependencies
3. **Command.pm** (`lib/Perl/Critic/Command.pm`) — 19 outbound dependencies
4. **Policy.pm** (`lib/Perl/Critic/Policy.pm`) — 18 outbound dependencies
5. **05_utils.t** (`t/05_utils.t`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `print_fail_non_local` **(Many-Argument Workhorses)** (@ `t/Variables/RequireLocalizedPunctuationVars.run.PL`) -> Impact: **53.3** | LOC: 83
- `_validate_word_version` **(Defensive Guards)** (@ `lib/Perl/Critic/Policy/ValuesAndExpressions/RequireConstantVersion.pm`) -> Impact: **43.6** | LOC: 33
  * *Intent:* #----------------------------------------------------------------------------- # Validate $VERSION = version->new();
- `_validate_fully_qualified_symbols` **(Many-Argument Workhorses)** (@ `lib/Perl/Critic/Policy/ValuesAndExpressions/ProhibitComplexVersion.pm`) -> Impact: **41.1** | LOC: 61
  * *Intent:* #-----------------------------------------------------------------------------
- `_enough_assignments` **(Defensive Guards)** (@ `lib/Perl/Critic/Policy/RegularExpressions/ProhibitUnusedCapture.pm`) -> Impact: **39.6** | LOC: 64
- `violates` **(Many-Argument Workhorses)** (@ `lib/Perl/Critic/Policy/Subroutines/RequireArgUnpacking.pm`) -> Impact: **39.1** | LOC: 63
  * *Intent:* #-----------------------------------------------------------------------------
- `violates` **(Defensive Guards)** (@ `lib/Perl/Critic/Policy/InputOutput/RequireBracedFileHandleWithPrint.pm`) -> Impact: **38.2** | LOC: 45
  * *Intent:* #-----------------------------------------------------------------------------
- `_init` **(Many-Argument Workhorses)** (@ `lib/Perl/Critic/Annotation.pm`) -> Impact: **36.7** | LOC: 76
  * *Intent:* #============================================================================= # OBJECT methods
- `violates` **(Compute Cores)** (@ `lib/Perl/Critic/Policy/InputOutput/RequireBriefOpen.pm`) -> Impact: **36.2** | LOC: 45
  * *Intent:* #-----------------------------------------------------------------------------
- `_get_module_abstract_from_filehandle` **(Many-Argument Workhorses)** (@ `lib/Perl/Critic/Utils/POD.pm`) -> Impact: **36.0** | LOC: 81
  * *Intent:* #-----------------------------------------------------------------------------
- `_load_policies` **(Compute Cores)** (@ `lib/Perl/Critic/Config.pm`) -> Impact: **35.1** | LOC: 44
  * *Intent:* #-----------------------------------------------------------------------------

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Perl/Critic` | 21 | 8108.55 | 29.1% | 5.5% |
| `bin` | 1 | 2030.64 | 19.24% | 8.68% |
| `t` | 40 | 1800.55 | 7.26% | 1.19% |
| `lib/Perl/Critic/Policy/ValuesAndExpressions` | 21 | 1367.76 | 23.77% | 85.04% |
| `lib/Perl/Critic/Policy/RegularExpressions` | 13 | 968.8 | 22.3% | 87.58% |
| `lib/Perl/Critic/Policy/Subroutines` | 12 | 886.06 | 24.07% | 76.22% |
| `lib/Perl/Critic/Policy/Variables` | 15 | 769.58 | 14.43% | 86.55% |
| `__monolith__` | 8 | 726.58 | 0.92% | 1.08% |
| `lib/Perl/Critic/Policy/BuiltinFunctions` | 17 | 652.26 | 29.64% | 96.34% |
| `lib/Perl/Critic/Policy/InputOutput` | 15 | 600.94 | 18.47% | 93.85% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/testsuite.yml` -> **100.0%** Exposure
- `lib/Perl/Critic/Policy/BuiltinFunctions/ProhibitShiftRef.pm` -> **100.0%** Exposure
- `lib/Perl/Critic/Policy/InputOutput/ProhibitExplicitStdin.pm` -> **100.0%** Exposure
- `lib/Perl/Critic/Policy/InputOutput/ProhibitJoinedReadline.pm` -> **99.9995%** Exposure
- `lib/Perl/Critic/Policy/InputOutput/ProhibitBarewordFileHandles.pm` -> **99.9981%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/Perl/Critic/OptionsProcessor.pm` -> **100.0%** Exposure
- `lib/Perl/Critic/ProfilePrototype.pm` -> **100.0%** Exposure
- `t/14_policy_parameter_behavior_integer.t` -> **100.0%** Exposure
- `t/14_policy_parameter_behavior_enumeration.t` -> **99.9998%** Exposure
- `t/14_policy_parameter_behavior_boolean.t` -> **99.999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/workflows/testsuite.yml` -> **0** Orphaned Functions | **8** Duplicates
- `lib/Perl/Critic/Policy/Modules/RequireExplicitPackage.pm` -> **7** Orphaned Functions | **0** Duplicates
- `lib/Perl/Critic/Policy/ValuesAndExpressions/ProhibitMagicNumbers.pm` -> **7** Orphaned Functions | **0** Duplicates
- `lib/Perl/Critic/Policy/BuiltinFunctions/ProhibitLvalueSubstr.pm` -> **6** Orphaned Functions | **0** Duplicates
- `lib/Perl/Critic/Policy/BuiltinFunctions/ProhibitShiftRef.pm` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1666` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Perl/Critic/DEVELOPER.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.901)
- **Top Global Matches:** file_cluster_2: 2.901, file_cluster_17: 5.263, file_cluster_13: 5.654
- **Magnitude:** 4155.47 | **LOC:** 1104 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (8.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/perlcritic` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.082)
- **Top Global Matches:** file_cluster_2: 4.082, file_cluster_13: 5.532, file_cluster_17: 5.801
- **Magnitude:** 2030.64 | **LOC:** 1049 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (67.0%), Guard Balance (formerly Safety Score) (53.5%), Complexity Load (formerly Cognitive Load) (19.2%), Concurrency Surface (formerly Concurrency) (13.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Perl::Critic::Command, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/CORE_DEVELOPER.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.777)
- **Top Global Matches:** file_cluster_2: 2.777, file_cluster_17: 5.159, file_cluster_13: 5.421
- **Magnitude:** 688.16 | **LOC:** 315 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (7.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `TODO.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.205)
- **Top Global Matches:** file_cluster_2: 3.205, file_cluster_17: 5.514, file_cluster_13: 5.621
- **Magnitude:** 632.0 | **LOC:** 672 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Debt Markers (formerly Tech Debt) (8.7%), Complexity Load (formerly Cognitive Load) (7.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Config.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.492)
- **Top Global Matches:** file_cluster_15: 5.492, file_cluster_11: 7.738, file_cluster_16: 7.861
- **Magnitude:** 547.74 | **LOC:** 1395 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **16**; blast radius 8.541; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load_policies` **(Compute Cores)** (Impact: 35.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_validate_and_save_regex` **(Many-Argument Workhorses)** (Impact: 27.5)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_init` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_validate_and_save_severity` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_validate_and_save_color_severity` **(Many-Argument Workhorses)** (Impact: 17.5)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 79`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.541
  * `Betweenness (structural):` 0.003126 | `Closeness (structural):` 0.113991
  * `Imports (Out-Degree: 9):` English, List::SomeUtils, Perl::Critic::Exception::AggregateConfiguration, Perl::Critic::Exception::Configuration, Perl::Critic::Exception::Configuration::Option::Global::ParameterValue, Perl::Critic::Exception::Fatal::Internal, Perl::Critic::PolicyFactory, Perl::Critic::Theme...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `t/03_pragmas.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.788)
- **Top Global Matches:** file_cluster_2: 2.788, file_cluster_17: 5.022, file_cluster_13: 5.975
- **Magnitude:** 482.2 | **LOC:** 969 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (57.5%), Guard Balance (formerly Safety Score) (50.7%), Debt Markers (formerly Tech Debt) (11.1%), Complexity Load (formerly Cognitive Load) (8.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* State Mutation `state_mutation: 32`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Perl::Critic::PolicyFactory, Perl::Critic::TestUtils, Test::More, critic, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Utils.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.506)
- **Top Global Matches:** file_cluster_15: 5.506, file_cluster_16: 7.995, file_cluster_11: 8.09
- **Magnitude:** 460.88 | **LOC:** 2011 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **190** in-repo importer(s); it depends on **16**; blast radius 224.036; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.3%), Mutation Surface (formerly State Flux) (16.5%), Complexity Load (formerly Cognitive Load) (10.6%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_unchecked_call` **(Many-Argument Workhorses)** (Impact: 31.3)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_fatal` **(Defensive Guards)** (Impact: 27.4)
  * `parse_arg_list` **(Defensive Guards)** (Impact: 20.5)
    * *Intent:* #-----------------------------------------------------------------------------
  * `is_hash_key` **(Defensive Guards)** (Impact: 19.8)
    * *Intent:* #-----------------------------------------------------------------------------
  * `is_in_void_context` **(Defensive Guards)** (Impact: 17.0)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 428`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 44`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 50`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 224.036
  * `Betweenness (structural):` 0.005274 | `Closeness (structural):` 0.706395
  * `Imports (Out-Degree: 2):` B::Keywords, Carp, English, Exporter, File::Find, File::Spec, List::SomeUtils, PPI::Token::Quote::Single...
  * `Imported By (In-Degree: 190):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Policy/RegularExpressions/ProhibitUnusedCapture.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.36)
- **Top Global Matches:** file_cluster_15: 7.36, file_cluster_4: 7.625, file_cluster_11: 8.797
- **Magnitude:** 391.46 | **LOC:** 878 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Debt Markers (formerly Tech Debt) (34.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_enough_assignments` **(Defensive Guards)** (Impact: 39.6)
  * `_mark_magic` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `_mark_magic_in_content` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* # Find capture variables in the content of a double-quotish thing, and # record their use. RT #38942...
  * `violates` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `_enough_uses_in_regexp` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* # Find uses of both numbered and named capture variables in the regexp itself. # Return true if all ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 30`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` List::SomeUtils, Perl::Critic::Utils, Readonly, Scalar::Util, a, parent, strict, the...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Document.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.835)
- **Top Global Matches:** file_cluster_15: 5.835, file_cluster_16: 8.181, file_cluster_12: 8.32
- **Magnitude:** 361.86 | **LOC:** 970 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 3.559; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Complexity Load (formerly Cognitive Load) (29.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_inner_element_is_in_outer_scope_really` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* # Helper for element_is_in_lexical_scope_after_statement_containing(). # Given that the outer elemen...
  * `_find_use_re_modifiers_in_scope_from_element` **(Defensive Guards)** (Impact: 15.0)
  * `_determine_is_module` **(Type Conversions)** (Impact: 15.0)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_init_from_external_source` **(Compute Cores)** (Impact: 14.3)
    * *Intent:* #-----------------------------------------------------------------------------
  * `find` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 35`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.559
  * `Betweenness (structural):` 0.001451 | `Closeness (structural):` 0.072782
  * `Imports (Out-Degree: 3):` List::Util, PPI::Document, PPI::Document::File, PPIx::Regexp, PPIx::Utils::Traversal, Perl::Critic::Annotation, Perl::Critic::Document, Perl::Critic::Exception::Parse...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Command.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.982)
- **Top Global Matches:** file_cluster_15: 5.982, file_cluster_11: 7.07, file_cluster_16: 7.987
- **Magnitude:** 250.86 | **LOC:** 732 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 2.957; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (21.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render_report` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* #------------------------------------------------------------------------------
  * `_critique` **(Compute Cores)** (Impact: 21.9)
    * *Intent:* #------------------------------------------------------------------------------
  * `_report_statistics` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_validate_options` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_dispatch_special_requests` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 25`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.957
  * `Betweenness (structural):` 0.000806 | `Closeness (structural):` 0.007168
  * `Imports (Out-Degree: 9):` English, Exporter, Getopt::Long, List::Util, Perl::Critic, Perl::Critic::Exception::Parse, Perl::Critic::PolicyFactory, Perl::Critic::PolicyListing...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Policy/ValuesAndExpressions/ProhibitMagicNumbers.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.338)
- **Top Global Matches:** file_cluster_4: 6.338, file_cluster_15: 8.964, file_cluster_11: 9.874
- **Magnitude:** 241.4 | **LOC:** 680 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Complexity Load (formerly Cognitive Load) (32.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_element_is_in_a_constant_subroutine` **(Defensive Guards)** (Impact: 25.8)
  * `violates` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `_determine_allowed_values` **(Compute Cores)** (Impact: 21.1)
  * `_element_is_in_an_include_readonly_or_version_statement` **(Defensive Guards)** (Impact: 19.2)
  * `_element_is_in_a_plan_statement` **(Defensive Guards)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 8`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Perl::Critic::Utils, Readonly, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Policy/ValuesAndExpressions/RequireConstantVersion.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.029)
- **Top Global Matches:** file_cluster_4: 7.029, file_cluster_6: 10.497, file_cluster_9: 11.893
- **Magnitude:** 241.32 | **LOC:** 434 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.5%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_word_version` **(Defensive Guards)** (Impact: 43.6)
    * *Intent:* #----------------------------------------------------------------------------- # Validate $VERSION =...
  * `_validate_word_qv` **(Defensive Guards)** (Impact: 27.5)
    * *Intent:* #----------------------------------------------------------------------------- # Validate $VERSION =...
  * `_validate_operator_bind_regex` **(Defensive Guards)** (Impact: 27.2)
    * *Intent:* #----------------------------------------------------------------------------- # Validate a bind_reg...
  * `violates` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_validate_word_vstring` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* #----------------------------------------------------------------------------- # Validate $VERSION =...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Perl::Critic::Utils, Perl::Critic::Utils::PPI, Readonly, parent, strict, version, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/OptionsProcessor.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.314)
- **Top Global Matches:** file_cluster_15: 6.314, file_cluster_4: 7.715, file_cluster_11: 8.269
- **Magnitude:** 219.9 | **LOC:** 455 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 3.176; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_check_for_extra_options` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* #-----------------------------------------------------------------------------
  * `new` **(Type Conversions)** (Impact: 2.0)
    * *Intent:* #-----------------------------------------------------------------------------
  * `severity` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* #----------------------------------------------------------------------------- # Public ACCESSOR met...
  * `theme` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 56`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.176
  * `Betweenness (structural):` 0.000844 | `Closeness (structural):` 0.077314
  * `Imports (Out-Degree: 4):` List::SomeUtils, Perl::Critic::Exception::AggregateConfiguration, Perl::Critic::Exception::Configuration::Option::Global::ExtraParameter, Perl::Critic::Utils, Perl::Critic::Utils::Constants, strict, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Policy/NamingConventions/Capitalization.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.69)
- **Top Global Matches:** file_cluster_15: 6.69, file_cluster_11: 8.011, file_cluster_16: 8.613
- **Magnitude:** 211.74 | **LOC:** 770 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (38.7%), Debt Markers (formerly Tech Debt) (33.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_variable_capitalization` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `_foreach_variable_capitalization` **(Compute Cores)** (Impact: 19.4)
  * `_is_directly_in_scope_block` **(Defensive Guards)** (Impact: 17.0)
    * *Intent:* # { my $x } parses as # PPI::Document # PPI::Statement::Compound # PPI::Structure::Block { ... } # P...
  * `initialize_if_enabled` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `violates` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` English, List::SomeUtils, PPIx::Utils::Traversal, Perl::Critic::Exception::AggregateConfiguration, Perl::Critic::Exception::Configuration::Option::Policy::ParameterValue, Perl::Critic::Utils, Perl::Critic::Utils::PPI, Perl::Critic::Utils::Perl...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Policy/Subroutines/RequireArgUnpacking.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.687)
- **Top Global Matches:** file_cluster_4: 6.687, file_cluster_15: 9.258, file_cluster_9: 9.298
- **Magnitude:** 205.08 | **LOC:** 520 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.4%), Guard Balance (formerly Safety Score) (46.5%), Debt Markers (formerly Tech Debt) (26.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `violates` **(Many-Argument Workhorses)** (Impact: 39.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_unpack` **(Defensive Guards)** (Impact: 20.3)
  * `_is_size_check` **(Compute Cores)** (Impact: 17.2)
  * `_is_cast_of_scalar` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* # This subroutine recognizes (e.g.) $$_[0]. This is a use of $_ (equivalent to # $_->[0]), not @_.
  * `_is_delegation` **(Defensive Guards)** (Impact: 12.3)
    * *Intent:* # A literal @_ is allowed as the argument for a delegation. # An example of the idiom we are looking...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Perl::Critic::Utils, Readonly, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/TestUtils.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.382)
- **Top Global Matches:** file_cluster_4: 6.382, file_cluster_15: 8.812, file_cluster_12: 8.827
- **Magnitude:** 196.98 | **LOC:** 662 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **51** in-repo importer(s); it depends on **20**; blast radius 34.173; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Guard Balance (formerly Safety Score) (53.6%), Complexity Load (formerly Cognitive Load) (39.6%), Debt Markers (formerly Tech Debt) (15.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_subtests_from_file` **(Compute Cores)** (Impact: 29.0)
    * *Intent:* # The internal representation of a subtest is just a hash with some # named keys. It could be an obj...
  * `_finalize_subtest` **(Compute Cores)** (Impact: 17.5)
  * `subtests_in_tree` **(Compute Cores)** (Impact: 16.2)
    * *Intent:* # Note: $include_extras is not documented in the POD because I'm not # committing to the interface y...
  * `_globals_from_file` **(Compute Cores)** (Impact: 15.8)
  * `fcritique_with_violations` **(Many-Argument Workhorses)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 16`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.173
  * `Betweenness (structural):` 0.013986 | `Closeness (structural):` 0.182796
  * `Imports (Out-Degree: 7):` Carp, English, Exporter, ExtUtils::Manifest, File::Find, File::Path, File::Spec, File::Spec::Unix...
  * `Imported By (In-Degree: 51):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Policy/RegularExpressions/ProhibitCaptureWithoutTest.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_6: 6.953, file_cluster_4: 10.068, file_cluster_8: 16.43
- **Magnitude:** 195.16 | **LOC:** 408 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.4%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (65.4%), Guard Balance (formerly Safety Score) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_unambiguous_goto` **(Compute Cores)** (Impact: 30.4)
    * *Intent:* # Determine whether the given goto represents an unambiguous transfer of # control around anything t...
  * `_is_in_conditional_structure` **(Defensive Guards)** (Impact: 28.0)
  * `_get_method_name` **(Defensive Guards)** (Impact: 27.1)
    * *Intent:* # If the argument introduces a method call, return the method name; # otherwise just return.
  * `_is_control_transfer_to_right` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* # This subroutine returns true if there is a control transfer to the right of # the match operation ...
  * `_is_control_transfer_to_left` **(Defensive Guards)** (Impact: 13.1)
    * *Intent:* # This subroutine returns true if there is a control transfer to the left of # the match operation w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Perl::Critic::Utils, Readonly, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Policy.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.222)
- **Top Global Matches:** file_cluster_15: 5.222, file_cluster_11: 6.207, file_cluster_10: 7.307
- **Magnitude:** 188.6 | **LOC:** 910 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **18**; blast radius 5.456; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (50.6%), Debt Markers (formerly Tech Debt) (27.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_set_maximum_violations_per_document` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `__set_base_parameters` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* #-----------------------------------------------------------------------------
  * `to_string` **(Callbacks & Closures)** (Impact: 7.9)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_format_parameters` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 29`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.456
  * `Betweenness (structural):` 0.00165 | `Closeness (structural):` 0.027165
  * `Imports (Out-Degree: 10):` English, Exception::Class, File::Spec, Perl::Critic::Exception::AggregateConfiguration, Perl::Critic::Exception::Configuration, Perl::Critic::Exception::Configuration::Option::Policy::ExtraParameter, Perl::Critic::Exception::Configuration::Option::Policy::ParameterValue, Perl::Critic::Exception::Fatal::PolicyDefinition...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Policy/InputOutput/RequireBriefOpen.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.114)
- **Top Global Matches:** file_cluster_4: 8.114, file_cluster_6: 9.638, file_cluster_9: 13.654
- **Magnitude:** 168.28 | **LOC:** 365 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%), Debt Markers (formerly Tech Debt) (38.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `violates` **(Compute Cores)** (Impact: 36.2)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_find_close_invocations_or_return` **(Defensive Guards)** (Impact: 33.0)
  * `_get_scope` **(Compute Cores)** (Impact: 23.9)
  * `_get_opened_fh` **(Defensive Guards)** (Impact: 17.5)
  * `_unwrap_block` **(Defensive Guards)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` List::SomeUtils, Perl::Critic::Utils, Readonly, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Policy/ErrorHandling/RequireCheckingReturnValueOfEval.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.279)
- **Top Global Matches:** file_cluster_15: 7.279, file_cluster_11: 7.787, file_cluster_9: 7.957
- **Magnitude:** 165.96 | **LOC:** 454 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (34.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_is_in_correct_position_in_a_structure_condition` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `violates` **(Compute Cores)** (Impact: 21.3)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_in_postfix_expression` **(Defensive Guards)** (Impact: 14.4)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_in_right_hand_side_of_assignment` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_in_correct_position_in_a_condition_or_foreach_loop_collection` **(Defensive Guards)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Perl::Critic::Utils, Readonly, Scalar::Util, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Policy/Subroutines/RequireFinalReturn.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.629)
- **Top Global Matches:** file_cluster_15: 6.629, file_cluster_11: 7.795, file_cluster_9: 8.434
- **Magnitude:** 152.64 | **LOC:** 378 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.8%), Guard Balance (formerly Safety Score) (46.6%), Debt Markers (formerly Tech Debt) (38.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_is_given_when_return` **(Defensive Guards)** (Impact: 21.7)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_compound_return` **(Defensive Guards)** (Impact: 18.7)
    * *Intent:* #-----------------------------------------------------------------------------
  * `violates` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_terminal_stmnt` **(Defensive Guards)** (Impact: 14.6)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_is_suffix_when_with_return` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` List::SomeUtils, Perl::Critic::Exception::Fatal::Internal, Perl::Critic::Utils, Readonly, more, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Statistics.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.748)
- **Top Global Matches:** file_cluster_15: 4.748, file_cluster_11: 7.092, file_cluster_2: 7.129
- **Magnitude:** 152.04 | **LOC:** 413 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 3.068; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.9%), Guard Balance (formerly Safety Score) (61.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `accumulate` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* #-----------------------------------------------------------------------------
  * `violations_per_statement` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* #-----------------------------------------------------------------------------
  * `average_sub_mccabe` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* #-----------------------------------------------------------------------------
  * `violations_per_file` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* #-----------------------------------------------------------------------------
  * `violations_per_line_of_code` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 19`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.068
  * `Betweenness (structural):` 0.000735 | `Closeness (structural):` 0.07233
  * `Imports (Out-Degree: 1):` English, Perl::Critic::Utils::McCabe, strict, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `t/05_utils.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.893)
- **Top Global Matches:** file_cluster_11: 6.893, file_cluster_15: 7.533, file_cluster_12: 7.665
- **Magnitude:** 149.7 | **LOC:** 633 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.6%), Guard Balance (formerly Safety Score) (47.3%), Complexity Load (formerly Cognitive Load) (16.2%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_is_unchecked_call` **(I/O & Config Routines)** (Impact: 12.2)
    * *Intent:* #-----------------------------------------------------------------------------
  * `test_is_perl_and_shebang_line` **(I/O & Config Routines)** (Impact: 9.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `test_is_script` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* #-----------------------------------------------------------------------------
  * `test_first_arg` **(Annotated & Test Methods)** (Impact: 3.9)
    * *Intent:* #-----------------------------------------------------------------------------
  * `test_is_assignment_operator` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Carp, English, Fatal, Fatal::Exception, File::Temp, List::SomeUtils, PPI::Document, PPI::Document::File...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Perl/Critic/Violation.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.559)
- **Top Global Matches:** file_cluster_15: 5.559, file_cluster_11: 6.871, file_cluster_10: 7.319
- **Magnitude:** 147.06 | **LOC:** 600 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 7.733; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (77.1%), Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (24.5%), Debt Markers (formerly Tech Debt) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `sort_by_location` **(Type Conversions)** (Impact: 9.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_line_containing_violation` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* #-----------------------------------------------------------------------------
  * `diagnostics` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* #-----------------------------------------------------------------------------
  * `sort_by_severity` **(Type Conversions)** (Impact: 6.3)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.733
  * `Betweenness (structural):` 0.001535 | `Closeness (structural):` 0.088889
  * `Imports (Out-Degree: 3):` File::Basename, Perl::Critic::Exception::Fatal::Internal, Perl::Critic::Utils, Perl::Critic::Utils::POD, Readonly, Scalar::Util, String::Format, explanation...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib/Perl/Critic/Utils/POD.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.348)
- **Top Global Matches:** file_cluster_15: 6.348, file_cluster_2: 8.124, file_cluster_4: 8.149
- **Magnitude:** 140.52 | **LOC:** 724 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 5.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.4%), Mutation Surface (formerly State Flux) (17.9%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_module_abstract_from_filehandle` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* #-----------------------------------------------------------------------------
  * `_get_pod_section_from_filehandle` **(Parameter Forwarders)** (Impact: 4.8)
    * *Intent:* #-----------------------------------------------------------------------------
  * `get_raw_pod_section_for_module` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* #-----------------------------------------------------------------------------
  * `get_pod_section_for_module` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* #-----------------------------------------------------------------------------
  * `get_pod_file_for_module` **(Parameter Forwarders)** (Impact: 3.5)
    * *Intent:* #-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.18
  * `Betweenness (structural):` 0.000879 | `Closeness (structural):` 0.073995
  * `Imports (Out-Degree: 3):` English, Exporter, Perl::Critic::Exception::Fatal::Generic, Perl::Critic::Exception::IO, Perl::Critic::Utils, Pod::PlainText, Pod::Select, strict...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/Perl/Critic/Policy/Variables/ProhibitPackageVars.pm` (PERL) | Magnitude: 52.94 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 81), Space Indentation (indent_spaces: 62), Branches & Conditionals (branch: 17), Imports & Includes (import: 13)
- `lib/Perl/Critic/Policy/Variables/ProhibitUnusedVariables.pm` (PERL) | Magnitude: 82.14 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 29), Imports & Includes (import: 10)
- `lib/Perl/Critic/Policy/TestingAndDebugging/RequireUseStrict.pm` (PERL) | Magnitude: 79.2 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 74), Space Indentation (indent_spaces: 60), Branches & Conditionals (branch: 25), Imports & Includes (import: 13)
- `lib/Perl/Critic/Policy/TestingAndDebugging/RequireUseWarnings.pm` (PERL) | Magnitude: 66.56 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 75), Space Indentation (indent_spaces: 52), Branches & Conditionals (branch: 24), Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/Perl/Critic/Policy/Variables/ProhibitLocalVars.pm` (PERL) | Magnitude: 28.52 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 44), Space Indentation (indent_spaces: 18), Branches & Conditionals (branch: 11), Imports & Includes (import: 7)
- `lib/Perl/Critic/Policy/Documentation/RequirePackageMatchesPodName.pm` (PERL) | Magnitude: 34.58 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 39), Space Indentation (indent_spaces: 27), Regex & String Matching (regex_execution: 12), Branches & Conditionals (branch: 8)
- `lib/Perl/Critic/Policy/ValuesAndExpressions/ProhibitMismatchedOperators.pm` (PERL) | Magnitude: 91.9 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Branches & Conditionals (branch: 28), Short-Circuit Boolean Operators (short_circuit: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `t/01_policy_config.t` (PERL) | Magnitude: 10.1 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 20), Imports & Includes (import: 6)
- `inc/Devel/AssertOS/Solaris.pm` (PERL) | Magnitude: 6.22 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `t/92_memory_leaks.t` (PERL) | Magnitude: 15.6 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 13), Imports & Includes (import: 9), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/Perl/Critic/PolicyParameter/Behavior/Enumeration.pm` (PERL) | Magnitude: 46.34 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 14), Imports & Includes (import: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Perl/Critic/TestUtils.pm` -> **Severity: 1.349** (Bridge: 0.014 * Flux: 96.4687%)
- `lib/Perl/Critic/PolicyFactory.pm` -> **Severity: 0.406** (Bridge: 0.0047 * Flux: 86.6512%)
- `lib/Perl/Critic/Config.pm` -> **Severity: 0.312** (Bridge: 0.0031 * Flux: 99.9325%)
- `lib/Perl/Critic.pm` -> **Severity: 0.301** (Bridge: 0.0059 * Flux: 50.6287%)
- `lib/Perl/Critic/Document.pm` -> **Severity: 0.139** (Bridge: 0.0015 * Flux: 95.9433%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Perl/Critic/Utils.pm` -> **Severity: 34.832** (Embedded: 0.7064 * Error Risk: 49.3102%)
- `lib/Perl/Critic/Utils/PPI.pm` -> **Severity: 18.404** (Embedded: 0.3942 * Error Risk: 46.6837%)
- `lib/Perl/Critic/TestUtils.pm` -> **Severity: 9.793** (Embedded: 0.1828 * Error Risk: 53.575%)
- `lib/Perl/Critic/PolicyFactory.pm` -> **Severity: 7.132** (Embedded: 0.1347 * Error Risk: 52.9534%)
- `lib/Perl/Critic/Config.pm` -> **Severity: 7.038** (Embedded: 0.114 * Error Risk: 61.741%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Perl/Critic/Utils.pm` -> **Severity: 22403.6** (Blast Radius: 224.036 * Doc Risk: 100.0%)
- `lib/Perl/Critic/Utils/PPI.pm` -> **Severity: 10036.9** (Blast Radius: 100.369 * Doc Risk: 100.0%)
- `lib/Perl/Critic/TestUtils.pm` -> **Severity: 3417.3** (Blast Radius: 34.173 * Doc Risk: 100.0%)
- `lib/Perl/Critic/PolicyFactory.pm` -> **Severity: 1466.4** (Blast Radius: 14.664 * Doc Risk: 100.0%)
- `lib/Perl/Critic/UserProfile.pm` -> **Severity: 879.7** (Blast Radius: 8.797 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 126 literal sites + 3 sites through wrappers = 129

- `die_unsupported` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `inc/Devel/CheckOS.pm`
- `_display_version` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/Perl/Critic/Command.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3618 call pairs -- scoped 13.0%, unique 0.0%, ambiguous 1.4%, external 85.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 3618 | 13.0% | 0.0% | 1.4% | 85.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 214 source files by call graph, 0 headers by include count, 65 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/Perl/Critic/Utils/PPI.pm` | 4 | 7 | 7 |
| `lib/Perl/Critic/Utils/POD.pm` | 3 | 5 | 21 |
| `lib/Perl/Critic/Annotation.pm` | 2 | 2 | 0 |
| `lib/Perl/Critic/TestUtils.pm` | 2 | 3 | 2 |
| `lib/Perl/Critic/Utils.pm` | 2 | 4 | 9 |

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
