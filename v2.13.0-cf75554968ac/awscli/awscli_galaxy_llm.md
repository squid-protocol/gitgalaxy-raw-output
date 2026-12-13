# ARCHITECTURAL_BRIEF: awscli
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
- **Scope:** 231 analyzed artifact(s), 27788 LOC.
- **Load-bearing artifact:** `awscli-1.44.73/awscli/customizations/commands.py` -- 42 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `awscli-1.44.73/awscli/handlers.py` -- pulls in 70 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `awscli-1.44.73/awscli/customizations/s3/subcommands.py` at magnitude 952.64 (structural weight, not risk).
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
| Total Artifacts | 6040 |
| Analyzed Artifacts (Scanned) | 231 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5809 |
| Total LOC | 27788 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 3.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5542 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3852 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5911 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 13 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 219 | 27543 | 94.8% |
| PLAINTEXT | 7 | 0 | 3.0% |
| JSON | 2 | 163 | 0.9% |
| MARKDOWN | 1 | 0 | 0.4% |
| BATCH | 1 | 46 | 0.4% |
| SHELL | 1 | 36 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 231 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 27%, Parameter Forwarders Files 21%, Large Core Modules (3) 15%, Data / Markup / Trivial 15%, Many-Argument Workhorses Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 223 | 96.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 3.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5809*

**Composition by Extension & Reason:**
- `.rst`: 5801x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 6049 LOC)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 90 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.3 | 35.9 | 38.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.9 | 58.4 | 62.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 10.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.0 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 85.0 | 23.6 | 21.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.1 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 80.4 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.6 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 72.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 156 | 57 | 2 | `awscli-1.44.73/awscli/customizations/emr/emrfsutils.py` |
| cleanup | 166 | 61 | 2 | `awscli-1.44.73/awscli/customizations/removals.py` |
| guards | 1767 | 148 | 20 | `awscli-1.44.73/awscli/customizations/s3/results.py` |
| danger | 665 | 125 | 8 | `awscli-1.44.73/awscli/bcdoc/textwriter.py` |
| concurrency | 55 | 18 | 0 | `awscli-1.44.73/awscli/customizations/history/db.py` |
| connectivity | 1935 | 199 | 20 | `awscli-1.44.73/awscli/bcdoc/textwriter.py` |
| io | 640 | 76 | 8 | `awscli-1.44.73/awscli/customizations/codeartifact/login.py` |
| crypto | 5 | 4 | 0 | `awscli-1.44.73/awscli/customizations/ec2/bundleinstance.py` |
| ipc | 43 | 9 | 0 | `awscli-1.44.73/awscli/customizations/codedeploy/systems.py` |
| time | 37 | 19 | 0 | `awscli-1.44.73/awscli/customizations/cloudtrail/validation.py` |
| serialization | 56 | 30 | 1 | `awscli-1.44.73/awscli/customizations/history/show.py` |
| regex | 68 | 16 | 0 | `awscli-1.44.73/awscli/customizations/s3/utils.py` |
| events | 166 | 52 | 2 | `awscli-1.44.73/awscli/bcdoc/docevents.py` |
| tests | 42 | 1 | 0 | `awscli-1.44.73/awscli/testutils.py` |
| docs | 515 | 119 | 7 | `awscli-1.44.73/awscli/customizations/s3/utils.py` |
| debt | 99 | 34 | 1 | `awscli-1.44.73/awscli/clidocs.py` |
| mutation | 11671 | 208 | 121 | `awscli-1.44.73/awscli/customizations/s3/subcommands.py` |
| dead_code | 92 | 29 | 1 | `awscli-1.44.73/awscli/testutils.py` |
| credential | 5 | 1 | 0 | `awscli-1.44.73/awscli/customizations/s3/utils.py` |
| threat | 1 | 1 | 0 | `awscli-1.44.73/awscli/customizations/emr/constants.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 6 | 5 | 0 | `awscli-1.44.73/awscli/help.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `awscli-1.44.73/awscli/customizations/codeartifact/login.py` (Hits: 65)
- `awscli-1.44.73/awscli/clidocs.py` (Hits: 48)
- `awscli-1.44.73/awscli/bcdoc/style.py` (Hits: 36)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **commands.py** (`awscli-1.44.73/awscli/customizations/commands.py`) — 42 inbound connections
2. **compat.py** (`awscli-1.44.73/awscli/compat.py`) — 38 inbound connections
3. **utils.py** (`awscli-1.44.73/awscli/utils.py`) — 38 inbound connections
4. **utils.py** (`awscli-1.44.73/awscli/customizations/utils.py`) — 29 inbound connections
5. **arguments.py** (`awscli-1.44.73/awscli/arguments.py`) — 25 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **handlers.py** (`awscli-1.44.73/awscli/handlers.py`) — 70 outbound dependencies
2. **testutils.py** (`awscli-1.44.73/awscli/testutils.py`) — 25 outbound dependencies
3. **compat.py** (`awscli-1.44.73/awscli/compat.py`) — 23 outbound dependencies
4. **subcommands.py** (`awscli-1.44.73/awscli/customizations/s3/subcommands.py`) — 22 outbound dependencies
5. **clidriver.py** (`awscli-1.44.73/awscli/clidriver.py`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_run_main_command` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/emr/createcluster.py`) -> Impact: **132.1** | LOC: 361
- `_run_main_command` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/emr/modifyclusterattributes.py`) -> Impact: **61.0** | LOC: 61
- `detect_migration_breakage` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/globalargs.py`) -> Impact: **52.9** | LOC: 118
- `call` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/s3/comparator.py`) -> Impact: **46.9** | LOC: 97
  * *Intent:* """ This function performs the actual comparisons. The parameters it takes are the generated files for both the source and the destination. The key co...
- `create_changeset` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/cloudformation/deployer.py`) -> Impact: **41.5** | LOC: 71
- `_linux_distribution` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/compat.py`) -> Impact: **40.2** | LOC: 69
- `_run_main` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/configure/set.py`) -> Impact: **38.8** | LOC: 56
- `_call` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/cloudtrail/subscribe.py`) -> Impact: **37.8** | LOC: 76
  * *Intent:* """ Run the command. Calls various services based on input options and outputs the final CloudTrail configuration. """
- `doc_option_example` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/clidocs.py`) -> Impact: **34.9** | LOC: 61
- `validate_s3_logging_configuration` **(Many-Argument Workhorses)** (@ `awscli-1.44.73/awscli/customizations/emr/emrutils.py`) -> Impact: **34.9** | LOC: 75
  * *Intent:* """ Validates S3LoggingConfiguration policies and LogUri requirements. Validation rules: 1. 'on-customer-s3only' is NOT supported for 'persistent-ui-l...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `awscli-1.44.73/awscli` | 24 | 6307.02 | 52.6% | 33.93% |
| `awscli-1.44.73/awscli/customizations/s3` | 13 | 3394.0 | 42.14% | 10.73% |
| `awscli-1.44.73/awscli/customizations` | 47 | 3391.16 | 36.67% | 2.7% |
| `awscli-1.44.73/awscli/customizations/emr` | 29 | 3018.5 | 38.94% | 17.93% |
| `awscli-1.44.73/awscli/bcdoc` | 6 | 1666.0 | 43.56% | 4.01% |
| `awscli-1.44.73/awscli/customizations/cloudtrail` | 4 | 1147.24 | 21.29% | 0.0% |
| `awscli-1.44.73/awscli/customizations/cloudformation` | 7 | 893.02 | 24.89% | 5.39% |
| `awscli-1.44.73/awscli/customizations/configure` | 7 | 792.32 | 58.2% | 13.59% |
| `awscli-1.44.73/awscli/customizations/datapipeline` | 5 | 698.54 | 34.25% | 21.02% |
| `awscli-1.44.73/awscli/customizations/history` | 7 | 678.72 | 43.92% | 12.49% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `awscli-1.44.73/awscli/customizations/ecs/filehelpers.py` -> **99.9447%** Exposure
- `awscli-1.44.73/awscli/clidocs.py` -> **99.8058%** Exposure
- `awscli-1.44.73/awscli/customizations/emr/configutils.py` -> **99.593%** Exposure
- `awscli-1.44.73/awscli/customizations/emr/emrutils.py` -> **99.4806%** Exposure
- `awscli-1.44.73/awscli/arguments.py` -> **98.8345%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `awscli-1.44.73/awscli/argparser.py` -> **100.0%** Exposure
- `awscli-1.44.73/awscli/arguments.py` -> **100.0%** Exposure
- `awscli-1.44.73/awscli/bcdoc/docstringparser.py` -> **100.0%** Exposure
- `awscli-1.44.73/awscli/bcdoc/restdoc.py` -> **100.0%** Exposure
- `awscli-1.44.73/awscli/clidocs.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `awscli-1.44.73/awscli/testutils.py` -> **24** Orphaned Functions | **0** Duplicates
- `awscli-1.44.73/awscli/customizations/emr/emrutils.py` -> **19** Orphaned Functions | **0** Duplicates
- `awscli-1.44.73/awscli/clidocs.py` -> **0** Orphaned Functions | **15** Duplicates
- `awscli-1.44.73/awscli/clidriver.py` -> **0** Orphaned Functions | **8** Duplicates
- `awscli-1.44.73/awscli/customizations/datapipeline/translator.py` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `609` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `970` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `awscli-1.44.73/awscli/customizations/s3/subcommands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.486)
- **Top Global Matches:** file_cluster_16: 5.486, file_cluster_15: 7.108, file_cluster_12: 7.361
- **Magnitude:** 952.64 | **LOC:** 1652 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 2.467; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (55.0%)
- **Documentation Coverage:** 74.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(I/O & Config Routines)** (Impact: 32.5)
    * *Intent:* """ This function wires together all of the generators and completes the command. First a dictionary...
  * `_validate_path_args` **(Stateful Encapsulated Methods)** (Impact: 20.1)
    * *Intent:* # If we're using a mv command, you can't copy the object onto itself. params = self.parameters if se...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 19.9)
  * `_run_main` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `_display_page` **(Stateful Encapsulated Methods)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 508
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 250`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 26`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.467
  * `Betweenness (structural):` 0.000465 | `Closeness (structural):` 0.005797
  * `Imports (Out-Degree: 15):` awscli.compat, awscli.customizations.commands, awscli.customizations.s3, awscli.customizations.s3.comparator, awscli.customizations.s3.fileformat, awscli.customizations.s3.filegenerator, awscli.customizations.s3.fileinfo, awscli.customizations.s3.fileinfobuilder...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/testutils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.479)
- **Top Global Matches:** file_cluster_12: 5.479, file_cluster_15: 7.849, file_cluster_16: 8.548
- **Magnitude:** 909.92 | **LOC:** 1122 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 2.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (91.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aws` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `assert_params_for_cmd` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `create_bucket` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* """ Creates a bucket :returns: the name of the bucket created """
  * `wait` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* """ Wait until the check succeeds the configured number of times :type check: callable :param check:...
  * `_wait_for_key` **(Stateful Encapsulated Methods)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 434
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 212`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 88`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 15`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.03
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` awscli, awscli.clidriver, awscli.compat, awscli.utils, binascii, botocore.awsrequest, botocore.exceptions, botocore.loaders...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `awscli-1.44.73/awscli/bcdoc/textwriter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.099)
- **Top Global Matches:** file_cluster_12: 7.099, file_cluster_15: 7.763, file_cluster_16: 8.864
- **Magnitude:** 900.74 | **LOC:** 800 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.678; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Connectivity (formerly Api Exposure) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `depart_table` **(Compute Cores)** (Impact: 30.2)
  * `end_state` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `visit_productionlist` **(Compute Cores)** (Impact: 11.1)
  * `depart_title` **(Defensive Guards)** (Impact: 9.1)
  * `writerow` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 119`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 186`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.678
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.109958
  * `Imports (Out-Degree: 0):` docutils, os, re, textwrap
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/cloudtrail/validation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.062)
- **Top Global Matches:** file_cluster_16: 6.062, file_cluster_12: 6.558, file_cluster_15: 7.05
- **Magnitude:** 852.46 | **LOC:** 1259 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 2.904; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_traverse_digest_chain` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `_load_and_validate_digest` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `load_all_digest_keys_in_range` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `create_digest_traverser` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `fetch_digest` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* """Loads a digest by key from S3. Returns the JSON decode data and GZIP inflated raw content. For ba...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 443
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 215`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 27`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.904
  * `Betweenness (structural):` 0.000276 | `Closeness (structural):` 0.005797
  * `Imports (Out-Degree: 5):` awscli.compat, awscli.customizations.cloudtrail.utils, awscli.customizations.commands, awscli.schema, awscli.utils, base64, binascii, botocore.exceptions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/clidocs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.533)
- **Top Global Matches:** file_cluster_16: 6.533, file_cluster_12: 6.78, file_cluster_15: 6.819
- **Magnitude:** 761.44 | **LOC:** 818 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 5.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doc_option_example` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `_do_json_example` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `_do_doc_member` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `doc_option` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `doc_synopsis_option` **(Many-Argument Workhorses)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 133`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* File & Network I/O `io: 48`, Public / Exported Surface `api: 60`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.155
  * `Betweenness (structural):` 0.000679 | `Closeness (structural):` 0.144709
  * `Imports (Out-Degree: 5):` awscli, awscli.argprocess, awscli.bcdoc.docevents, awscli.topictags, awscli.utils, botocore.model, botocore.utils, logging...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/s3/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.41)
- **Top Global Matches:** file_cluster_16: 6.41, file_cluster_12: 7.084, file_cluster_15: 7.106
- **Magnitude:** 678.12 | **LOC:** 973 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **13**; blast radius 9.745; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.9%)
- **Documentation Coverage:** 68.5039% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_mrap_buckets` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `list_objects` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `find_dest_path_comp_key` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* """ This is a helper function that determines the destination path and compare key given parameters ...
  * `resolve_underlying_s3_paths` **(Compute Cores)** (Impact: 11.7)
  * `human_readable_to_bytes` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* """Converts a human readable size to bytes. :param value: A string such as "10MB". If a suffix is no...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 127`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 61`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.745
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.037578
  * `Imports (Out-Degree: 1):` argparse, awscli.compat, collections, datetime, dateutil.parser, dateutil.tz, errno, logging...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/codeartifact/login.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.631)
- **Top Global Matches:** file_cluster_16: 6.631, file_cluster_12: 7.016, file_cluster_15: 7.529
- **Magnitude:** 533.9 | **LOC:** 814 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 3.777; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (59.3%)
- **Documentation Coverage:** 98.3607% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_commands` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* # TODO(ujjwalpa@): We don't really have a command to execute for Twine # as we directly write to the...
  * `login` **(Defensive Guards)** (Impact: 12.6)
  * `_get_source_name` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `_get_source_to_url_dict` **(Stateful Encapsulated Methods)** (Impact: 10.3)
    * *Intent:* """ Parses the output of the nuget sources list command. A dict is created where the keys are the so...
  * `_update_netrc_entry` **(Stateful Encapsulated Methods)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 122`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 65`, Public / Exported Surface `api: 27`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.777
  * `Betweenness (structural):` 0.000494 | `Closeness (structural):` 0.005797
  * `Imports (Out-Degree: 3):` awscli.compat, awscli.customizations, awscli.customizations.commands, awscli.customizations.utils, botocore.utils, datetime, dateutil.relativedelta, dateutil.tz...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.999)
- **Top Global Matches:** file_cluster_12: 5.999, file_cluster_16: 8.006, file_cluster_15: 8.456
- **Magnitude:** 524.04 | **LOC:** 479 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 3.991; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.7%), Guard Balance (formerly Safety Score) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculate_column_widths` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* # postcondition: sum(widths) == max_width unscaled_widths = [w + padding for w in self._max_widths] ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.0)
  * `_render_rows` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `_render_column_titles` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `align_left` **(Many-Argument Workhorses)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 31`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.991
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.098166
  * `Imports (Out-Degree: 1):` awscli.utils, colorama, fcntl, struct, sys, termios, unicodedata
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/clidriver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.056)
- **Top Global Matches:** file_cluster_16: 6.056, file_cluster_12: 7.017, file_cluster_15: 7.728
- **Magnitude:** 490.06 | **LOC:** 773 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **19**; blast radius 20.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%)
- **Documentation Coverage:** 93.5065% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_detect_binary_file_migration_change` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* # Once we know we're trying to call a particular operation # of a service we can go ahead and load t...
  * `_handle_top_level_args` **(Stateful Encapsulated Methods)** (Impact: 11.5)
  * `_make_client_call` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.8)
    * *Intent:* # The cli_name is the name the user types, the name we show # in doc, etc. # The service_name is the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 120`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 22`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.594
  * `Betweenness (structural):` 0.014649 | `Closeness (structural):` 0.178261
  * `Imports (Out-Degree: 11):` awscli, awscli.alias, awscli.argparser, awscli.argprocess, awscli.arguments, awscli.commands, awscli.compat, awscli.formatter...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/s3/results.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.373)
- **Top Global Matches:** file_cluster_16: 6.373, file_cluster_12: 6.573, file_cluster_15: 8.059
- **Magnitude:** 480.74 | **LOC:** 677 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.491; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (68.2%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_print_progress` **(Stateful Encapsulated Methods)** (Impact: 9.2)
    * *Intent:* # Get all of the statistics in the correct form. remaining_files = self._get_expected_total( str(sel...
  * `_on_failure` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 8.4)
    * *Intent:* """Prints status of ongoing transfer :type result_recorder: ResultRecorder :param result_recorder: T...
  * `_update_ongoing_transfer_size_if_unknown` **(Stateful Encapsulated Methods)** (Impact: 8.2)
    * *Intent:* # This is a special case when the transfer size was previous not # known but was provided in a progr...
  * `run` **(Stateful Encapsulated Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 143`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.491
  * `Betweenness (structural):` 3.8e-05 | `Closeness (structural):` 0.006957
  * `Imports (Out-Degree: 3):` __future__, awscli.compat, awscli.customizations.s3.utils, awscli.customizations.utils, collections, logging, s3transfer.exceptions, s3transfer.subscribers...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/emr/createcluster.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.654)
- **Top Global Matches:** file_cluster_4: 5.654, file_cluster_6: 10.244, file_cluster_16: 11.28
- **Magnitude:** 464.88 | **LOC:** 888 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 2.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_run_main_command` **(Many-Argument Workhorses)** (Impact: 132.1)
  * `_build_ec2_attributes` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `_build_bootstrap_actions` **(Many-Argument Workhorses)** (Impact: 16.3)
  * `_get_missing_applications_for_steps` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `_filter_configurations_in_special_cases` **(Stateful Encapsulated Methods)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 72`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.176
  * `Betweenness (structural):` 0.000297 | `Closeness (structural):` 0.005797
  * `Imports (Out-Degree: 13):` awscli.customizations.commands, awscli.customizations.emr, awscli.customizations.emr.command, awscli.customizations.emr.constants, botocore.compat, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/argprocess.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.545)
- **Top Global Matches:** file_cluster_4: 7.545, file_cluster_12: 7.77, file_cluster_16: 7.979
- **Magnitude:** 446.42 | **LOC:** 573 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 26.294; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%), Complexity Load (formerly Cognitive Load) (58.4%)
- **Documentation Coverage:** 75.6757% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_detect_shape_structure` **(Stateful Encapsulated Methods)** (Impact: 31.0)
  * `_handle_special_cases` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `_handle_special_cases` **(Stateful Encapsulated Methods)** (Impact: 25.8)
  * `_unpack_complex_cli_arg` **(Stateful Encapsulated Methods)** (Impact: 25.5)
  * `unpack_scalar_cli_arg` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* # Note the cli_name is used strictly for error reporting. It's # not required to use unpack_scalar_c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.294
  * `Betweenness (structural):` 0.005504 | `Closeness (structural):` 0.219916
  * `Imports (Out-Degree: 3):` awscli, awscli.utils, botocore.compat, botocore.utils, logging, os
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/cloudformation/artifact_exporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.622)
- **Top Global Matches:** file_cluster_15: 5.622, file_cluster_12: 7.903, file_cluster_16: 7.927
- **Magnitude:** 439.44 | **LOC:** 684 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 3.104; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.5%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `export` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `parse_s3_url` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `do_export` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* """ If the nested stack template is valid, this method will export on the nested template, upload th...
  * `include_transform_export_handler` **(Compute Cores)** (Impact: 15.1)
  * `upload_local_artifacts` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 143`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 45`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.104
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.012077
  * `Imports (Out-Degree: 3):` awscli.compat, awscli.customizations.cloudformation, awscli.customizations.cloudformation.yamlhelper, botocore.utils, contextlib, jmespath, logging, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.224)
- **Top Global Matches:** file_cluster_12: 6.224, file_cluster_15: 7.483, file_cluster_16: 8.262
- **Magnitude:** 416.3 | **LOC:** 516 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **23**; blast radius 110.756; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Connectivity (formerly Api Exposure) (65.6%)
- **Documentation Coverage:** 63.4146% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_linux_distribution` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_dist_try_harder` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* """Tries some special tricks to get the distribution information in case the default method fails. C...
  * `_windows_shell_quote` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* """Return a Windows shell-escaped version of the string *s* Windows has potentially bizarre rules de...
  * `_parse_release_file` **(Stateful Encapsulated Methods)** (Impact: 8.3)
    * *Intent:* # Default to empty 'version' and 'id' strings. Both defaults are used # when 'firstline' is empty. '...
  * `bytes_print` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """ This function is used to write raw bytes to stdout. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 85`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 19`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 110.756
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.284405
  * `Imports (Out-Degree: 0):` botocore.compat, collections.abc, configparser, contextlib, datetime, functools, io, locale...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/shorthand.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.306)
- **Top Global Matches:** file_cluster_12: 6.306, file_cluster_16: 6.872, file_cluster_15: 8.634
- **Magnitude:** 402.3 | **LOC:** 504 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 9.48; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 95.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_visit_scalar` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `_csv_value` **(Stateful Encapsulated Methods)** (Impact: 12.2)
    * *Intent:* # Supports either: # foo=bar -> 'bar' # ^ # foo=bar,baz -> ['bar', 'baz'] # ^ first_value = self._fi...
  * `_expect` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `_visit_list` **(Stateful Encapsulated Methods)** (Impact: 10.3)
  * `_visit_structure` **(Stateful Encapsulated Methods)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 85`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.48
  * `Betweenness (structural):` 0.002088 | `Closeness (structural):` 0.152344
  * `Imports (Out-Degree: 2):` awscli.paramfile, awscli.utils, re, string
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/arguments.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_16: 7.118, file_cluster_13: 7.235, file_cluster_15: 7.696
- **Magnitude:** 371.3 | **LOC:** 605 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **5**; blast radius 36.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%)
- **Documentation Coverage:** 85.1064% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 23.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `add_to_parser` **(Compute Cores)** (Impact: 15.0)
    * *Intent:* """ See the ``BaseCLIArgument.add_to_parser`` docs for more information. """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `cli_type_name` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.155
  * `Betweenness (structural):` 0.003232 | `Closeness (structural):` 0.230455
  * `Imports (Out-Degree: 2):` awscli.argprocess, awscli.schema, botocore, botocore.hooks, logging
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/bcdoc/style.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.412)
- **Top Global Matches:** file_cluster_15: 5.412, file_cluster_16: 6.82, file_cluster_11: 7.65
- **Magnitude:** 371.02 | **LOC:** 419 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 3.168; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.9%), Complexity Load (formerly Cognitive Load) (64.8%)
- **Documentation Coverage:** 98.6395% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `end_a` **(Compute Cores)** (Impact: 11.0)
  * `tocitem` **(Compute Cores)** (Impact: 10.4)
  * `start_a` **(Compute Cores)** (Impact: 9.3)
  * `sphinx_reference_label` **(Compute Cores)** (Impact: 8.3)
  * `table_of_contents` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 36`, Public / Exported Surface `api: 73`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0863
  * `Imports (Out-Degree: 0):` logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/commands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_12: 6.619, file_cluster_16: 7.621, file_cluster_15: 8.246
- **Magnitude:** 370.94 | **LOC:** 445 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **14**; blast radius 29.125; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doc_synopsis_option` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 23.2)
    * *Intent:* # args is the remaining unparsed args. # We might be able to parse these args so we need to create #...
  * `_get_doc_contents` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `__init__` **(Compute Cores)** (Impact: 8.8)
    * *Intent:* """ ``**kwargs`` can contain a ``root_module`` argument that contains the root module where the file...
  * `doc_synopsis_end` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 29.125
  * `Betweenness (structural):` 0.023656 | `Closeness (structural):` 0.208122
  * `Imports (Out-Degree: 10):` awscli, awscli.argparser, awscli.argprocess, awscli.arguments, awscli.bcdoc, awscli.clidocs, awscli.clidriver, awscli.help...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/s3/s3handler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.353)
- **Top Global Matches:** file_cluster_16: 5.353, file_cluster_12: 6.834, file_cluster_15: 7.052
- **Magnitude:** 367.6 | **LOC:** 571 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 2.17; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_add_result_printer` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `_do_submit` **(Stateful Encapsulated Methods)** (Impact: 11.4)
  * `call` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* """Process iterable of FileInfos for transfer :type fileinfos: iterable of FileInfos param fileinfos...
  * `_warn_glacier` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `_add_additional_subscribers` **(Stateful Encapsulated Methods)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 21`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.17
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.006522
  * `Imports (Out-Degree: 4):` awscli.compat, awscli.customizations.s3.results, awscli.customizations.s3.transferconfig, awscli.customizations.s3.utils, logging, os, s3transfer.manager
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/datapipeline/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.981)
- **Top Global Matches:** file_cluster_12: 5.981, file_cluster_16: 6.722, file_cluster_15: 7.044
- **Magnitude:** 316.32 | **LOC:** 434 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 2.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (60.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_to_params` **(Defensive Guards)** (Impact: 17.6)
  * `_parse_type_args` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* # TODO: give good error messages! # Parse the start/schedule times. # Parse the status csv. if parse...
  * `add_to_params` **(Compute Cores)** (Impact: 12.8)
  * `build_query` **(Compute Cores)** (Impact: 9.9)
  * `convert_described_objects` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* # We need to take a field list that looks like this: # {u'key': u'@sphere', u'stringValue': u'INSTAN...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 79`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.055
  * `Betweenness (structural):` 8.7e-05 | `Closeness (structural):` 0.004348
  * `Imports (Out-Degree: 6):` CreateDefaultRoles, ListRunsFormatter, awscli.arguments, awscli.compat, awscli.customizations.commands, awscli.customizations.datapipeline, awscli.formatter, awscli.utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/emr/emrutils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_12: 7.125, file_cluster_7: 9.008, file_cluster_4: 9.269
- **Magnitude:** 315.9 | **LOC:** 385 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **6**; blast radius 10.305; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 89.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_s3_logging_configuration` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* """ Validates S3LoggingConfiguration policies and LogUri requirements. Validation rules: 1. 'on-cust...
  * `apply_boolean_options` **(Many-Argument Workhorses)** (Impact: 12.0)
  * `join` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* """ Helper method to print a list of values [1,2,3] -> '1, 2 and 3' """
  * `parse_key_value_string` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* # raw_key_value_string is a list of key value pairs separated by comma. # Examples: "k1=v1,k2='v 2',...
  * `build_step` **(Many-Argument Workhorses)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.305
  * `Betweenness (structural):` 0.005031 | `Closeness (structural):` 0.068242
  * `Imports (Out-Degree: 3):` awscli.clidriver, awscli.customizations.emr, botocore.exceptions, json, logging, os
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/s3/filegenerator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.858)
- **Top Global Matches:** file_cluster_12: 5.858, file_cluster_15: 8.524, file_cluster_16: 8.771
- **Magnitude:** 305.98 | **LOC:** 376 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 2.17; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_files` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* """ This function yields the appropriate local file or local files under a directory depending on if...
  * `list_objects` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* """ This function yields the appropriate object or objects under a common prefix depending if the op...
  * `should_ignore_file` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* """ This function checks whether a file should be ignored in the file generation process. This inclu...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `triggers_warning` **(Compute Cores)** (Impact: 8.2)
    * *Intent:* """ This function checks the specific types and properties of a file. If the file would cause troubl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 75`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 12`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.17
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006522
  * `Imports (Out-Degree: 2):` awscli.compat, awscli.customizations.s3.utils, botocore.exceptions, dateutil.parser, dateutil.tz, os, stat, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/cloudtrail/subscribe.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.303)
- **Top Global Matches:** file_cluster_4: 8.303, file_cluster_6: 9.581, file_cluster_12: 13.204
- **Magnitude:** 269.5 | **LOC:** 357 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 2.904; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 31.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_call` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* """ Run the command. Calls various services based on input options and outputs the final CloudTrail ...
  * `setup_new_bucket` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* """ Creates a new S3 bucket with an appropriate policy to let CloudTrail write to the prefix path. "...
  * `upsert_cloudtrail_config` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* """ Either create or update the CloudTrail configuration depending on whether this command is a crea...
  * `setup_new_topic` **(Many-Argument Workhorses)** (Impact: 14.9)
    * *Intent:* """ Creates a new SNS topic with an appropriate policy to let CloudTrail post messages to the topic....
  * `setup_services` **(Many-Argument Workhorses)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 63`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.904
  * `Betweenness (structural):` 0.000256 | `Closeness (structural):` 0.005797
  * `Imports (Out-Degree: 4):` .utils, awscli.customizations.commands, awscli.customizations.utils, awscli.utils, botocore.exceptions, json, logging, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/customizations/paginate.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.721)
- **Top Global Matches:** file_cluster_16: 6.721, file_cluster_12: 6.723, file_cluster_15: 7.223
- **Magnitude:** 262.72 | **LOC:** 372 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 2.055; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (62.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_should_enable_pagination_call_parameters` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `check_should_enable_pagination` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `ensure_paging_params_not_set` **(Compute Cores)** (Impact: 12.7)
  * `unify_paging_params` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* % queries)
  * `add_paging_description` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* # This customization is only applied to the description of # Operations, so we must filter out all o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 18`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.055
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.004348
  * `Imports (Out-Degree: 3):` awscli.arguments, awscli.customizations.utils, awscli.utils, botocore, botocore.exceptions, functools, logging, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `awscli-1.44.73/awscli/utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.221)
- **Top Global Matches:** file_cluster_12: 6.221, file_cluster_16: 8.267, file_cluster_15: 8.462
- **Magnitude:** 256.28 | **LOC:** 345 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **10**; blast radius 65.649; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.0%), Connectivity (formerly Api Exposure) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 66.1017% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_split_with_quotes` **(Stateful Encapsulated Methods)** (Impact: 16.3)
  * `split_on_commas` **(Type Conversions)** (Impact: 9.0)
  * `_eat_items` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* """ Eat items from an iterator, optionally replacing characters with a blank and stopping when the e...
  * `is_document_type_container` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* """Check if the shape is a document type or wraps document types This is helpful to determine if a s...
  * `resolve_v2_debug_mode` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* # Resolve whether v2-debug mode is enabled, # following the correct precedence order. if args is Non...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 27`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 65.649
  * `Betweenness (structural):` 0.000821 | `Closeness (structural):` 0.25964
  * `Imports (Out-Degree: 1):` awscli.compat, base64, botocore.utils, contextlib, csv, datetime, os, signal...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `awscli-1.44.73/awscli/customizations/cloudformation/deployer.py` (PYTHON) | Magnitude: 165.62 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 37), State Mutation (state_mutation: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `awscli-1.44.73/awscli/customizations/emr/command.py` (PYTHON) | Magnitude: 91.96 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `awscli-1.44.73/awscli/customizations/codecommit.py` (PYTHON) | Magnitude: 119.76 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), State Mutation (state_mutation: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Variable Declarations (core_var_decl: 40)
- `awscli-1.44.73/awscli/handlers.py` (PYTHON) | Magnitude: 8.74 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 150), Space Indentation (indent_spaces: 105), Imports & Includes (import: 70), Calls & Signatures With Arguments (args: 1)
- `awscli-1.44.73/awscli/customizations/eks/ordered_yaml.py` (PYTHON) | Magnitude: 12.2 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `awscli-1.44.73/awscli/customizations/paginate.py` (PYTHON) | Magnitude: 262.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 54), State Mutation (state_mutation: 51), Variable Declarations (core_var_decl: 47)
- `awscli-1.44.73/awscli/customizations/sessionmanager.py` (PYTHON) | Magnitude: 109.9 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 32), snake_case Names (design_snake_case: 31)
- `awscli-1.44.73/awscli/customizations/s3uploader.py` (PYTHON) | Magnitude: 172.34 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 45), State Mutation (state_mutation: 43), Variable Declarations (core_var_decl: 30)
- `awscli-1.44.73/awscli/customizations/s3errormsg.py` (PYTHON) | Magnitude: 49.28 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 6)
- `awscli-1.44.73/awscli/customizations/gamelift/getlog.py` (PYTHON) | Magnitude: 15.2 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 11), File & Network I/O (io: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `awscli-1.44.73/awscli/customizations/rekognition.py` (PYTHON) | Magnitude: 13.86 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 7), State Mutation (state_mutation: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `awscli-1.44.73/awscli/customizations/emr/instancefleetsutils.py` (PYTHON) | Magnitude: 81.4 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `awscli-1.44.73/awscli/customizations/flatten.py` (PYTHON) | Magnitude: 167.04 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), State Mutation (state_mutation: 33), Branches & Conditionals (branch: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 25)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `awscli-1.44.73/awscli/customizations/commands.py` -> **Severity: 2.366** (Bridge: 0.0237 * Flux: 100.0%)
- `awscli-1.44.73/awscli/clidriver.py` -> **Severity: 1.465** (Bridge: 0.0146 * Flux: 100.0%)
- `awscli-1.44.73/awscli/help.py` -> **Severity: 0.797** (Bridge: 0.008 * Flux: 100.0%)
- `awscli-1.44.73/awscli/argprocess.py` -> **Severity: 0.55** (Bridge: 0.0055 * Flux: 99.9997%)
- `awscli-1.44.73/awscli/customizations/emr/emrutils.py` -> **Severity: 0.503** (Bridge: 0.005 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `awscli-1.44.73/awscli/compat.py` -> **Severity: 22.478** (Embedded: 0.2844 * Error Risk: 79.0341%)
- `awscli-1.44.73/awscli/utils.py` -> **Severity: 17.914** (Embedded: 0.2596 * Error Risk: 68.9974%)
- `awscli-1.44.73/awscli/schema.py` -> **Severity: 16.25** (Embedded: 0.1951 * Error Risk: 83.3145%)
- `awscli-1.44.73/awscli/arguments.py` -> **Severity: 16.022** (Embedded: 0.2305 * Error Risk: 69.5252%)
- `awscli-1.44.73/awscli/customizations/commands.py` -> **Severity: 16.0** (Embedded: 0.2081 * Error Risk: 76.8773%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `awscli-1.44.73/awscli/compat.py` -> **Severity: 7023.547** (Blast Radius: 110.756 * Doc Risk: 63.4146%)
- `awscli-1.44.73/awscli/utils.py` -> **Severity: 4339.511** (Blast Radius: 65.649 * Doc Risk: 66.1017%)
- `awscli-1.44.73/awscli/arguments.py` -> **Severity: 3077.022** (Blast Radius: 36.155 * Doc Risk: 85.1064%)
- `awscli-1.44.73/awscli/customizations/commands.py` -> **Severity: 2780.112** (Blast Radius: 29.125 * Doc Risk: 95.4545%)
- `awscli-1.44.73/awscli/argprocess.py` -> **Severity: 1989.817** (Blast Radius: 26.294 * Doc Risk: 75.6757%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 365 literal sites + 14 sites through wrappers = 379

- `parse_date` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `awscli-1.44.73/awscli/customizations/cloudtrail/validation.py`
- `_unpack_json_cli_arg` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `awscli-1.44.73/awscli/argprocess.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6072 call pairs -- scoped 40.8%, unique 0.0%, ambiguous 11.2%, external 48.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6060 | 40.8% | 0.0% | 11.2% | 47.9% |
| shell | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 200 source files by call graph, 0 headers by include count, 31 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `awscli-1.44.73/awscli/customizations/s3/fileformat.py` | 37 | 87 | 123 |
| `awscli-1.44.73/awscli/utils.py` | 37 | 60 | 65 |
| `awscli-1.44.73/awscli/customizations/utils.py` | 28 | 51 | 27 |
| `awscli-1.44.73/awscli/compat.py` | 24 | 26 | 31 |
| `awscli-1.44.73/awscli/bcdoc/restdoc.py` | 14 | 49 | 48 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| botocore | 57 | 93 | 0 |
| s3transfer | 6 | 8 | 0 |
| dateutil | 5 | 9 | 0 |
| yaml | 4 | 5 | 0 |
| docutils | 3 | 4 | 0 |
| jmespath | 3 | 3 | 0 |
| rsa | 3 | 3 | 0 |
| GenerateBaseCommand | 2 | 2 | 0 |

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
