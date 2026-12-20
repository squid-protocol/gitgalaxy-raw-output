# ARCHITECTURAL_BRIEF: racket
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/racket/racket` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 722 analyzed artifact(s), 143949 LOC.
- **Load-bearing artifact:** `racket/collects/racket/private/for.rkt` -- 231 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `racket/collects/setup/setup-core.rkt` -- pulls in 43 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `racket/collects/openssl/test.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 5834 |
| Analyzed Artifacts (Scanned) | 722 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5112 |
| Total LOC | 143949 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 12.4% |
| Dominant Lang | SCHEME |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4187 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1726 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 56.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.5913 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 45 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| SCHEME | 678 | 142269 | 93.9% |
| YAML | 15 | 1317 | 2.1% |
| PLAINTEXT | 13 | 1 | 1.8% |
| MARKDOWN | 10 | 0 | 1.4% |
| SHELL | 4 | 83 | 0.6% |
| DOCKERFILE | 1 | 11 | 0.1% |
| MAKEFILE | 1 | 268 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 721 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules 21%, Declarative / Non-Code 20%, Many-Argument Workhorses Files 17%, Large Core Modules (3) 15%, Data / Markup / Trivial 14%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 699 | 96.8% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 3.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5112*

**Composition by Extension & Reason:**
- `.rkt`: 1893x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 660 LOC)
- `.scrbl`: 517x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Unsupported Extension: '.scrbl')
- `.c`: 515x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ss`: 287x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 218x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.h`: 210x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rktl`: 193x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zuo`: 161x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.zuo)
- `.txt`: 89x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.inc`: 85x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.m4`: 62x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sch`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.s`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rktd`: 55x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 52x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.9 | 9.9 | 8.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 27.5 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 70.3 | 2.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 7.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 93.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.7 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 743 | 176 | 3 | `racket/collects/compiler/private/xform.rkt` |
| cleanup | 140 | 39 | 0 | `racket/collects/racket/port.rkt` |
| guards | 168 | 72 | 0 | `racket/collects/racket/file.rkt` |
| danger | 2829 | 400 | 10 | `racket/collects/racket/private/class-internal.rkt` |
| concurrency | 16 | 13 | 0 | `racket/collects/racket/file.rkt` |
| connectivity | 249 | 83 | 1 | `racket/collects/syntax/parse/private/rep-patterns.rkt` |
| io | 1459 | 253 | 6 | `racket/collects/compiler/private/xform.rkt` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `.github/images/Dockerfile` |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 1 | 0 | `.github/scripts/adjust-sarif-tool.sh` |
| regex | 1 | 1 | 0 | `.github/scripts/test.sh` |
| events | 54 | 20 | 0 | `racket/collects/compiler/private/xform.rkt` |
| tests | 185 | 12 | 0 | `racket/collects/file/private/glob.rkt` |
| docs | 95 | 24 | 0 | `racket/collects/net/uri-codec.rkt` |
| debt | 577 | 150 | 2 | `.github/workflows/ubsan-x86.yml` |
| mutation | 1679 | 202 | 4 | `racket/collects/file/gzip.rkt` |
| dead_code | 110 | 22 | 0 | `Makefile` |
| credential | 3 | 1 | 0 | `racket/collects/compiler/private/xform.rkt` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 176 | 51 | 0 | `racket/collects/racket/math.rkt` |
| ui | 2 | 1 | 0 | `.github/images/Dockerfile` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `racket/collects/compiler/private/xform.rkt` (Hits: 59)
- `racket/collects/launcher/launcher.rkt` (Hits: 40)
- `racket/collects/setup/unpack.rkt` (Hits: 36)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **for.rkt** (`racket/collects/racket/private/for.rkt`) — 231 inbound connections
2. **base.rkt** (`racket/collects/racket/base.rkt`) — 208 inbound connections
3. **elf.rkt** (`racket/collects/compiler/private/elf.rkt`) — 165 inbound connections
4. **kw-file.rkt** (`racket/collects/racket/private/kw-file.rkt`) — 123 inbound connections
5. **list.rkt** (`racket/collects/racket/private/list.rkt`) — 105 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **setup-core.rkt** (`racket/collects/setup/setup-core.rkt`) — 43 outbound dependencies
2. **stage.rkt** (`racket/collects/pkg/private/stage.rkt`) — 36 outbound dependencies
3. **install.rkt** (`racket/collects/pkg/private/install.rkt`) — 35 outbound dependencies
4. **main.rkt** (`racket/collects/racket/main.rkt`) — 31 outbound dependencies
5. **lib.rkt** (`racket/collects/pkg/lib.rkt`) — 30 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `generic-write` **(Many-Argument Workhorses)** (@ `racket/collects/racket/pretty.rkt`) -> Impact: **1090.5** | LOC: 1169
- `install-packages` **(Many-Argument Workhorses)** (@ `racket/collects/pkg/private/install.rkt`) -> Impact: **947.4** | LOC: 681
- `empty-decl?` **(Many-Argument Workhorses)** (@ `racket/collects/compiler/private/xform.rkt`) -> Impact: **840.4** | LOC: 2609
- `create-embedding-executable` **(Many-Argument Workhorses)** (@ `racket/collects/compiler/embed.rkt`) -> Impact: **633.7** | LOC: 455
  * *Intent:* #:mred? mred? #:verbose? verbose? #:modules modules #:literal-files literal-files #:literal-expression literal-expression #:cmdline cmdline #:aux aux ...
- `stage-package/info` **(Many-Argument Workhorses)** (@ `racket/collects/pkg/private/stage.rkt`) -> Impact: **592.6** | LOC: 633
  * *Intent:* ;; Downloads a package (if needed) and unpacks it (if needed) into a ;; temporary directory.
- `compose-class` **(Many-Argument Workhorses)** (@ `racket/collects/racket/private/class-internal.rkt`) -> Impact: **520.0** | LOC: 706
  * *Intent:* ;; compose-class: produces one result if `deserialize-id' is #f, two ;; results if `deserialize-id' is not #f
- `xform` **(Many-Argument Workhorses)** (@ `racket/collects/compiler/private/xform.rkt`) -> Impact: **510.1** | LOC: 1222
- `setup-core` **(I/O & Config Routines)** (@ `racket/collects/setup/setup-core.rkt`) -> Impact: **506.4** | LOC: 2167
- `check-package-dependencies` **(Many-Argument Workhorses)** (@ `racket/collects/setup/private/pkg-deps.rkt`) -> Impact: **386.9** | LOC: 672
- `convert-function-calls` **(Many-Argument Workhorses)** (@ `racket/collects/compiler/private/xform.rkt`) -> Impact: **349.4** | LOC: 509
  * *Intent:* ;; Inspect an expression sequence statement-by-statement to convert ;; function calls with the GC-registration wrappers, expose temps, ;; etc. Some co...

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `racket/collects/racket` | 103 | 10720.68 | 10.13% | 1.24% |
| `racket/collects/racket/private` | 113 | 9513.4 | 11.95% | 1.72% |
| `racket/collects/racket/contract/private` | 54 | 5998.08 | 12.33% | 3.35% |
| `racket/collects/openssl` | 9 | 5898.58 | 6.54% | 1.44% |
| `racket/collects/compiler/private` | 24 | 5732.98 | 8.38% | 0.45% |
| `racket/collects/pkg/private` | 45 | 5237.56 | 8.03% | 0.0% |
| `racket/collects/setup` | 32 | 4495.68 | 8.7% | 1.88% |
| `racket/collects/syntax/parse/private` | 26 | 3414.9 | 15.77% | 23.22% |
| `racket/collects/file` | 14 | 3163.42 | 20.73% | 2.47% |
| `racket/collects/compiler` | 13 | 2582.84 | 9.23% | 5.68% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/ci-push-x86_linux.yml` -> **100.0%** Exposure
- `.github/workflows/ubsan-x86.yml` -> **100.0%** Exposure
- `racket/collects/syntax/parse/private/tree-util.rkt` -> **100.0%** Exposure
- `.github/workflows/ci-push_macos.yml` -> **99.9993%** Exposure
- `Makefile` -> **99.9962%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `racket/collects/file/gzip.rkt` -> **100.0%** Exposure
- `racket/collects/file/gunzip.rkt` -> **99.9991%** Exposure
- `racket/collects/syntax/to-string.rkt` -> **99.7752%** Exposure
- `racket/collects/racket/random.rkt` -> **99.394%** Exposure
- `.github/scripts/run-racket-tests.sh` -> **98.2014%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/workflows/ubsan-x86.yml` -> **0** Orphaned Functions | **40** Duplicates
- `Makefile` -> **34** Orphaned Functions | **0** Duplicates
- `.github/workflows/ci-push-x86_linux.yml` -> **0** Orphaned Functions | **24** Duplicates
- `.github/workflows/ci-push_macos.yml` -> **0** Orphaned Functions | **15** Duplicates
- `racket/collects/racket/private/set.rkt` -> **0** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1652` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `racket/collects/openssl/test.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.414
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `racket/collects/compiler/private/xform.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.774)
- **Top Global Matches:** file_cluster_4: 7.774, file_cluster_6: 11.11, file_cluster_15: 13.295
- **Magnitude:** 3377.6 | **LOC:** 4353 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **3**; blast radius 5.103; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (20.6%), Complexity Load (formerly Cognitive Load) (17.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `empty-decl?` **(Many-Argument Workhorses)** (Impact: 840.4)
  * `xform` **(Many-Argument Workhorses)** (Impact: 510.1)
  * `convert-function-calls` **(Many-Argument Workhorses)** (Impact: 349.4)
    * *Intent:* ;; Inspect an expression sequence statement-by-statement to convert ;; function calls with the GC-re...
  * `convert-body` **(Many-Argument Workhorses)** (Impact: 203.2)
    * *Intent:* ;; body-e is something in {} or (). Convert the body with ;; `convert-function-calls' (which does th...
  * `print-it` **(Many-Argument Workhorses)** (Impact: 184.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 411`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 124`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 54`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 59`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.103
  * `Betweenness (structural):` 0.117066 | `Closeness (structural):` 0.212143
  * `Imports (Out-Degree: 14):` base, list, system
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `racket/collects/racket/pretty.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.491)
- **Top Global Matches:** file_cluster_4: 7.491, file_cluster_15: 10.417, file_cluster_16: 10.958
- **Magnitude:** 2335.7 | **LOC:** 1700 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **5**; blast radius 5.797; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (19.0%), Connectivity (formerly Api Exposure) (14.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generic-write` **(Many-Argument Workhorses)** (Impact: 1090.5)
  * `pp*` **(Many-Argument Workhorses)** (Impact: 289.6)
    * *Intent:* ;; ------------------------------------------------------------ ;; pp: write on (potentially) multip...
  * `wr*` **(Many-Argument Workhorses)** (Impact: 203.0)
    * *Intent:* ;; ------------------------------------------------------------ ;; wr: write on a single line
  * `pr` **(Many-Argument Workhorses)** (Impact: 141.7)
  * `style` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* #f))
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 14`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.797
  * `Betweenness (structural):` 0.006656 | `Closeness (structural):` 0.219324
  * `Imports (Out-Degree: 8):` fixnum, flonum, mutable-treelist, port, treelist
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `racket/collects/racket/private/class-internal.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.757)
- **Top Global Matches:** file_cluster_15: 8.757, file_cluster_10: 9.225, file_cluster_4: 9.381
- **Magnitude:** 1783.74 | **LOC:** 4838 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **23**; blast radius 1.265; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Connectivity (formerly Api Exposure) (25.1%)
- **Documentation Coverage:** 99.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose-class` **(Many-Argument Workhorses)** (Impact: 520.0)
    * *Intent:* ;; compose-class: produces one result if `deserialize-id' is #f, two ;; results if `deserialize-id' ...
  * `main` **(Many-Argument Workhorses)** (Impact: 298.8)
    * *Intent:* ;; -------------------------------------------------------------------------------- ;; Start here:
  * `proc-shape` **(Many-Argument Workhorses)** (Impact: 132.9)
    * *Intent:* ;; expands an expression enough that we can check whether it has ;; the right form for a method; mus...
  * `continue-make-object` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `compose-interface` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* #:inspector insp)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 116`
* *Risk/State:* State Mutation `state_mutation: 43`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.265
  * `Betweenness (structural):` 0.025855 | `Closeness (structural):` 0.179813
  * `Imports (Out-Degree: 35):` base.rkt, combinator.rkt, region.rkt, class-struct.rkt, class-undef.rkt, classidmap.rkt, intdef-util.rkt, serialize-structs.rkt...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `racket/collects/setup/setup-core.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.304)
- **Top Global Matches:** file_cluster_4: 8.304, file_cluster_6: 9.885, file_cluster_15: 14.583
- **Magnitude:** 1726.92 | **LOC:** 2244 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **43**; blast radius 0.701; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.5%), Mutation Surface (formerly State Flux) (14.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup-core` **(I/O & Config Routines)** (Impact: 506.4)
  * `make-copy/move-step` **(Many-Argument Workhorses)** (Impact: 166.4)
    * *Intent:* ;; ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; ;; Foreign Libraries and Man Pages ;; ;; ;;;;;;;...
  * `make-launcher` **(Many-Argument Workhorses)** (Impact: 136.6)
  * `get-info-ht` **(Many-Argument Workhorses)** (Impact: 72.0)
  * `make-info-domain-step` **(I/O & Config Routines)** (Impact: 68.0)
    * *Intent:* ;; ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; ;; Info-Domain Cache ;; ;; ;;;;;;;;;;;;;;;;;;;;;...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 88`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.701
  * `Betweenness (structural):` 0.1078 | `Closeness (structural):` 0.123436
  * `Imports (Out-Degree: 63):` collection-name.rkt, dirs.rkt, getinfo.rkt, link.rkt, main-collects.rkt, matching-platform.rkt, option.rkt, parallel-build.rkt...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `racket/collects/pkg/private/install.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.293)
- **Top Global Matches:** file_cluster_6: 7.293, file_cluster_4: 13.098, file_cluster_8: 13.325
- **Magnitude:** 1677.9 | **LOC:** 1482 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **35**; blast radius 0.453; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install-packages` **(Many-Argument Workhorses)** (Impact: 947.4)
  * `install-package/outer` **(Many-Argument Workhorses)** (Impact: 278.1)
  * `pkg-update` **(Many-Argument Workhorses)** (Impact: 160.5)
  * `pkg-install` **(Many-Argument Workhorses)** (Impact: 124.8)
  * `checksum-for-pkg-source` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* ;; A [prefetch-shared] annotation means that a hash table is shared ;; with prefetch threads. If a p...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.453
  * `Betweenness (structural):` 0.006648 | `Closeness (structural):` 0.092629
  * `Imports (Out-Degree: 45):` name.rkt, path.rkt, addl-installs.rkt, catalog.rkt, check-will-exist.rkt, clone-path.rkt, collects.rkt, dep.rkt...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `racket/collects/compiler/embed.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.157)
- **Top Global Matches:** file_cluster_4: 7.157, file_cluster_6: 11.489, file_cluster_15: 11.67
- **Magnitude:** 1572.78 | **LOC:** 2041 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **29**; blast radius 1.759; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.3%), Complexity Load (formerly Cognitive Load) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create-embedding-executable` **(Many-Argument Workhorses)** (Impact: 633.7)
    * *Intent:* #:mred? mred? #:verbose? verbose? #:modules modules #:literal-files literal-files #:literal-expressi...
  * `get-code` **(Many-Argument Workhorses)** (Impact: 258.4)
    * *Intent:* ;; Loads module code, using .zo if there, compiling from .scm if not
  * `do-write-module-bundle` **(Many-Argument Workhorses)** (Impact: 193.8)
    * *Intent:* ;; Write a module bundle that can be loaded with 'load' (do not embed it ;; into an executable). The...
  * `make-module-name-resolver` **(Compute Cores)** (Impact: 164.9)
  * `prepare-macosx-mred` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* ;; ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 58`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 33`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.759
  * `Betweenness (structural):` 0.038699 | `Closeness (structural):` 0.156352
  * `Imports (Out-Degree: 45):` find-exe.rkt, cm-minimal.rkt, collects-path.rkt, configdir.rkt, elf.rkt, macfw.rkt, mach-o.rkt, pe-rsrc.rkt...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `racket/collects/racket/port.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_4: 7.266, file_cluster_6: 10.554, file_cluster_10: 12.792
- **Magnitude:** 1556.74 | **LOC:** 2096 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **4**; blast radius 1.601; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (37.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reencode-output-port` **(Many-Argument Workhorses)** (Impact: 171.1)
    * *Intent:* ;; --------------------------------------------------
  * `make-input-port/read-to-peek` **(I/O & Config Routines)** (Impact: 79.5)
    * *Intent:* ;; Not kill-safe. ;; If the `read' proc returns an event, the event must produce ;; 0 always (which ...
  * `make-pipe-with-specials` **(I/O & Config Routines)** (Impact: 60.1)
    * *Intent:* ;; Not kill-safe.
  * `read-at-least-bytes!-evt` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `bytes-convert/post-nl` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* ;; -------------------------------------------------- ;; Helper for reencode-input-port: simulate th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 114`
* *Risk/State:* State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.601
  * `Betweenness (structural):` 0.002962 | `Closeness (structural):` 0.176004
  * `Imports (Out-Degree: 11):` port.rkt, portlines.rkt, base, base
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `racket/collects/file/gzip.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.175)
- **Top Global Matches:** file_cluster_4: 8.175, file_cluster_15: 8.576, file_cluster_16: 9.205
- **Magnitude:** 1105.78 | **LOC:** 2219 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 0.631; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `code` **(I/O & Config Routines)** (Impact: 225.8)
    * *Intent:* #x026d930a #x9c0906a9 #xeb0e363f #x72076785 #x05005713 #x95bf4a82 #xe2b87a14 #x7bb12bae #x0cb61b38 #...
  * `do-deflate` **(I/O & Config Routines)** (Impact: 23.9)
    * *Intent:* ;; /* =========================================================================== ;; * Same as above...
  * `gen_bitlen` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* ;; /* =========================================================================== ;; * Compute the o...
  * `compress_block` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* ;; /* =========================================================================== ;; * Send the bloc...
  * `send_tree` **(Many-Argument Workhorses)** (Impact: 16.4)
    * *Intent:* ;; /* =========================================================================== ;; * Send a litera...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 518
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 56`
* *Risk/State:* State Mutation `state_mutation: 240`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.631
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.107413
  * `Imports (Out-Degree: 3):` base
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `racket/collects/compiler/private/cm-minimal.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_6: 7.645, file_cluster_4: 7.788, file_cluster_15: 14.8
- **Magnitude:** 1055.52 | **LOC:** 1218 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 0.968; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.4%), Complexity Load (formerly Cognitive Load) (16.1%), Mutation Surface (formerly State Flux) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe-compile-zo` **(Many-Argument Workhorses)** (Impact: 239.6)
    * *Intent:* ;; concurrent builder is defintely done building; in other words, ;; never return a #f unless the lo...
  * `compile-root` **(Many-Argument Workhorses)** (Impact: 187.3)
    * *Intent:* ;; The `compile-root` function implements the "optimistic" path. It's ;; a wrapper on `maybe-compile...
  * `compile-zo*` **(Many-Argument Workhorses)** (Impact: 156.9)
    * *Intent:* ;; Compiles one file in one compilation mode
  * `build` **(Many-Argument Workhorses)** (Impact: 82.9)
    * *Intent:* ;; Called when `tryng-sha1?` is #f and this process (or some process) ;; needs to compile, recompile...
  * `do-check` **(I/O & Config Routines)** (Impact: 56.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.968
  * `Betweenness (structural):` 0.012084 | `Closeness (structural):` 0.14898
  * `Imports (Out-Degree: 24):` cm-dep.rkt, cm-file.rkt, cm-hash.rkt, cm-log.rkt, cm-path.rkt, cm-security.rkt, cm-util.rkt, recompile-cache.rkt...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `racket/collects/ffi/unsafe/com.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.051)
- **Top Global Matches:** file_cluster_15: 8.051, file_cluster_4: 8.658, file_cluster_10: 8.711
- **Magnitude:** 916.64 | **LOC:** 2355 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.766; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Connectivity (formerly Api Exposure) (23.6%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to-ctype` **(Many-Argument Workhorses)** (Impact: 73.7)
  * `do-com-invoke` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `ok-argument?` **(Compute Cores)** (Impact: 45.4)
  * `to-vt` **(Compute Cores)** (Impact: 38.3)
  * `type-desc-from-type-info` **(Many-Argument Workhorses)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 132`
* *Risk/State:* State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.766
  * `Betweenness (structural):` 0.000915 | `Closeness (structural):` 0.001387
  * `Imports (Out-Degree: 16):` win32.rkt, file, unsafe, alloc, atomic, custodian, winapi, base...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `racket/collects/pkg/private/stage.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.878)
- **Top Global Matches:** file_cluster_4: 6.878, file_cluster_6: 11.056, file_cluster_15: 11.62
- **Magnitude:** 890.76 | **LOC:** 1066 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **36**; blast radius 0.539; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Mutation Surface (formerly State Flux) (14.4%), Complexity Load (formerly Cognitive Load) (12.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stage-package/info` **(Many-Argument Workhorses)** (Impact: 592.6)
    * *Intent:* ;; Downloads a package (if needed) and unpacks it (if needed) into a ;; temporary directory.
  * `package-url->checksum` **(Many-Argument Workhorses)** (Impact: 98.5)
    * *Intent:* ;; ----------------------------------------
  * `remote-package-checksum` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `get-package-checksum-by-download` **(Many-Argument Workhorses)** (Impact: 15.7)
    * *Intent:* ;; caches checksums based on etags server
  * `normalize-url` **(Many-Argument Workhorses)** (Impact: 13.2)
    * *Intent:* ;; ---------------------------------------- ;; Disambiguate `str` as needed to ensure that it will b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 13`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.539
  * `Betweenness (structural):` 0.014579 | `Closeness (structural):` 0.093058
  * `Imports (Out-Degree: 43):` name.rkt, strip.rkt, addl-installs.rkt, catalog.rkt, checkout-credentials.rkt, desc.rkt, dirs.rkt, download.rkt...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `racket/collects/openssl/mzssl.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.014)
- **Top Global Matches:** file_cluster_4: 7.014, file_cluster_15: 8.917, file_cluster_16: 9.813
- **Magnitude:** 802.16 | **LOC:** 1794 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 1.401; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Mutation Surface (formerly State Flux) (19.5%), Complexity Load (formerly Cognitive Load) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap-ports` **(Many-Argument Workhorses)** (Impact: 80.0)
  * `make-ssl-output-port` **(Compute Cores)** (Impact: 54.4)
  * `encrypt->method` **(Compute Cores)** (Impact: 36.8)
  * `make-ssl-input-port` **(Compute Cores)** (Impact: 35.1)
  * `ssl-channel-binding` **(Many-Argument Workhorses)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`
* *Risk/State:* State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.401
  * `Betweenness (structural):` 0.013604 | `Closeness (structural):` 0.106248
  * `Imports (Out-Degree: 26):` libcrypto.rkt, libssl.rkt, ffi.rkt, file, unsafe, atomic, custodian, global...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `racket/collects/ffi/unsafe.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.518)
- **Top Global Matches:** file_cluster_4: 7.518, file_cluster_15: 10.087, file_cluster_10: 10.334
- **Magnitude:** 792.64 | **LOC:** 2317 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **9**; blast radius 7.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.2%), Mutation Surface (formerly State Flux) (34.1%), Complexity Load (formerly Cognitive Load) (30.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make-syntax` **(Many-Argument Workhorses)** (Impact: 119.2)
  * `get-ffi-lib` **(Many-Argument Workhorses)** (Impact: 81.9)
  * `do-fun` **(I/O & Config Routines)** (Impact: 48.9)
  * `cast` **(Many-Argument Workhorses)** (Impact: 37.7)
  * `_bitmask/named` **(Many-Argument Workhorses)** (Impact: 31.0)
    * *Intent:* ;; Call this with a name (symbol) and a list of (symbol int) or symbols like ;; the above with '= --...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 79`
* *Risk/State:* State Mutation `state_mutation: 38`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 12`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.12
  * `Betweenness (structural):` 0.039231 | `Closeness (structural):` 0.233526
  * `Imports (Out-Degree: 11):` base, list, for, struct-info, syntax, ops, dirs, stx...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `racket/collects/json/main.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.358)
- **Top Global Matches:** file_cluster_4: 7.358, file_cluster_6: 9.387, file_cluster_15: 13.375
- **Magnitude:** 759.94 | **LOC:** 680 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.425; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Complexity Load (formerly Cognitive Load) (11.6%), Mutation Surface (formerly State Flux) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read-json*` **(Many-Argument Workhorses)** (Impact: 269.9)
    * *Intent:* #:replace-malformed-surrogate? replace-malformed-surrogate? #:null jsnull #:make-object make-immutab...
  * `write-json*` **(Many-Argument Workhorses)** (Impact: 148.6)
    * *Intent:* #:null jsnull #:encode enc #:indent indent #:object-rep? hash? #:object-rep->hash values #:list-rep?...
  * `read-escape` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `read-number` **(I/O & Config Routines)** (Impact: 34.5)
    * *Intent:* ;;
  * `read-a-string` **(I/O & Config Routines)** (Impact: 30.6)
    * *Intent:* ;; ;; Reading a string *could* have been nearly trivial using the racket ;; reader, except that it w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`
* *Risk/State:* State Mutation `state_mutation: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.003075 | `Closeness (structural):` 0.08262
  * `Imports (Out-Degree: 10):` base, symbol, readerr
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `racket/collects/syntax/parse/private/rep.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.688)
- **Top Global Matches:** file_cluster_15: 6.688, file_cluster_2: 8.153, file_cluster_16: 8.214
- **Magnitude:** 726.2 | **LOC:** 1973 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 0.916; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Connectivity (formerly Api Exposure) (19.7%), Complexity Load (formerly Cognitive Load) (11.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse-*-pattern` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* ;; parse-*-pattern : Stx DeclEnv Boolean Boolean -> Pattern
  * `fixup-pattern` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `parse-kw-formals` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* ;; parse-kw-formals : Stx -> Arity
  * `parse-whole-pattern` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* ;; parse-whole-pattern : Stx DeclEnv Boolean -> Pattern ;; kind is either 'main or 'with, indicates ...
  * `parse-stxclass-use*` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* ;; ----
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 143`
* *Risk/State:* State Mutation `state_mutation: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.916
  * `Betweenness (structural):` 0.022309 | `Closeness (structural):` 0.168778
  * `Imports (Out-Degree: 24):` keywords.rkt, kws.rkt, minimatch.rkt, rep-attrs.rkt, rep-data.rkt, rep-patterns.rkt, residual.rkt, runtime.rkt...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `racket/collects/racket/private/for.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.05)
- **Top Global Matches:** file_cluster_10: 8.05, file_cluster_15: 8.549, file_cluster_16: 9.28
- **Magnitude:** 702.46 | **LOC:** 2823 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **231** in-repo importer(s); blast radius 70.537; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%), Complexity Load (formerly Cognitive Load) (17.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand-clause` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `check-ranges` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* ;; Vector-like sequences -------------------------------------------------- ;; (: check-ranges (Symb...
  * `in-parallel-values` **(Compute Cores)** (Impact: 29.2)
  * `parse-bindings+options` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `in-vector-like` **(I/O & Config Routines)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 88`
* *Risk/State:* State Mutation `state_mutation: 30`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 70.537
  * `Betweenness (structural):` 0.083599 | `Closeness (structural):` 0.437894
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 231):` (Excluded from Brief to save tokens)

### `racket/collects/racket/treelist.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.276)
- **Top Global Matches:** file_cluster_15: 7.276, file_cluster_2: 8.549, file_cluster_16: 8.567
- **Magnitude:** 701.76 | **LOC:** 1718 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 1.206; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Connectivity (formerly Api Exposure) (23.8%), Complexity Load (formerly Cognitive Load) (8.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check-chaperone-arguments` **(Many-Argument Workhorses)** (Impact: 71.3)
    * *Intent:* #:authentic #:sealed)
  * `treelist-print` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `check-treelist-bound-index` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `treelist-equal?` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `make-treelist` **(Many-Argument Workhorses)** (Impact: 17.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 113`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.206
  * `Betweenness (structural):` 0.002689 | `Closeness (structural):` 0.174081
  * `Imports (Out-Degree: 10):` for.rkt, serialize-structs.rkt, sort.rkt, base, hash-code, for-body, vector-copy
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `racket/collects/launcher/launcher.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.562)
- **Top Global Matches:** file_cluster_4: 7.562, file_cluster_15: 8.798, file_cluster_10: 9.735
- **Magnitude:** 658.86 | **LOC:** 1117 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 1.746; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (14.3%), Debt Markers (formerly Tech Debt) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make-unix-launcher` **(Many-Argument Workhorses)** (Impact: 101.6)
  * `program-launcher-path` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `make-windows-launcher` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `extract-aux-from-path` **(Compute Cores)** (Impact: 30.6)
  * `check-desktop` **(Compute Cores)** (Impact: 30.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 83`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 40`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.746
  * `Betweenness (structural):` 0.07052 | `Closeness (structural):` 0.175359
  * `Imports (Out-Degree: 16):` embed, winutf16, file, list, path, string, cross-system, dirs...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `racket/collects/net/git-checkout.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.728)
- **Top Global Matches:** file_cluster_15: 7.728, file_cluster_16: 8.529, file_cluster_2: 8.688
- **Magnitude:** 649.36 | **LOC:** 1306 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 0.692; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.3%), Mutation Surface (formerly State Flux) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `git-checkout` **(Many-Argument Workhorses)** (Impact: 186.0)
    * *Intent:* ;; Like `git clone`, but producing just the checkout
  * `read-dumb-loose-objects` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* ;; read-dumb-loose-objects : (listof string) (hash-of string object) ;; (mutable-hash-of string #t) ...
  * `select-commits` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* ;; drop parent references #f] ;; select-commits : (or/c string 'head) (listof (list bytes string)) ....
  * `head->ref` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* ;; converts 'head to a branch/tag/commit ref
  * `initial-connect` **(Many-Argument Workhorses)** (Impact: 23.2)
    * *Intent:* ;; initial-connect: transport-sym string bool natural string status-proc string string ;; -> (values...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 56`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.692
  * `Betweenness (structural):` 0.05471 | `Closeness (structural):` 0.142909
  * `Imports (Out-Degree: 26):` gunzip, check-path, base64, head, http-client, url, url-connect, sha1...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `racket/collects/setup/private/pkg-deps.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_4: 6.802, file_cluster_6: 10.448, file_cluster_15: 12.145
- **Magnitude:** 631.72 | **LOC:** 788 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.424; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.5%), Mutation Surface (formerly State Flux) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check-package-dependencies` **(Many-Argument Workhorses)** (Impact: 386.9)
  * `get-immediate-pkg-info!` **(Many-Argument Workhorses)** (Impact: 42.9)
    * *Intent:* #hash())))) ;; ---------------------------------------- ;; Get a package's info, returning its deps ...
  * `check-bytecode-deps` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* ;; ----------------------------------------
  * `fix-info-deps-definition` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `register-or-check-docs` **(Many-Argument Workhorses)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 18`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.424
  * `Betweenness (structural):` 0.002629 | `Closeness (structural):` 0.105573
  * `Imports (Out-Degree: 34):` time.rkt, imports, cross, dep, lib, name, file, list...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `racket/collects/racket/file.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.228)
- **Top Global Matches:** file_cluster_4: 8.228, file_cluster_15: 8.808, file_cluster_10: 8.93
- **Magnitude:** 623.46 | **LOC:** 1190 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **6**; blast radius 2.89; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.3%), Mutation Surface (formerly State Flux) (11.6%), Complexity Load (formerly Cognitive Load) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call-with-file-lock/timeout` **(Many-Argument Workhorses)** (Impact: 65.2)
  * `get-prefs` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `call-with-atomic-output-file` **(Many-Argument Workhorses)** (Impact: 48.1)
    * *Intent:* #`(#%app do-make-temporary-file/directory:bytes-append #,(infer-temporary-file-context-bytes stx) #,...
  * `put-preferences` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `pathlist-closure` **(Many-Argument Workhorses)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 52`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.89
  * `Betweenness (structural):` 0.014817 | `Closeness (structural):` 0.187209
  * `Imports (Out-Degree: 12):` path.rkt, portlines.rkt, base, cross-system, dirs, path-to-relative
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `racket/collects/racket/list.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_15: 7.219, file_cluster_16: 8.256, file_cluster_2: 8.63
- **Magnitude:** 607.28 | **LOC:** 956 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **98** in-repo importer(s); it depends on **2**; blast radius 11.225; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.4%), Mutation Surface (formerly State Flux) (22.0%), Complexity Load (formerly Cognitive Load) (19.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove-duplicates` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `add-between` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* ;; General note: many non-tail recursive, which are just as fast in racket
  * `check-duplicates` **(Many-Argument Workhorses)** (Impact: 27.8)
    * *Intent:* ;; check-duplicates : (listof X) ;; [(K K -> bool)] ;; #:key (X -> K) ;; -> X or #f...
  * `swap+flip` **(Compute Cores)** (Impact: 24.9)
    * *Intent:* ;; (permutations (reverse l))) is a list of lexicographically-ordered ;; permutations (but of course...
  * `in-combinations` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* ;; Generate combinations of the list `l`. ;; - If `k` is a natural number, generate all combinations...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 65`
* *Risk/State:* State Mutation `state_mutation: 9`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.225
  * `Betweenness (structural):` 0.038764 | `Closeness (structural):` 0.297033
  * `Imports (Out-Degree: 9):` base, list-predicates
  * `Imported By (In-Degree: 98):` (Excluded from Brief to save tokens)

### `racket/collects/pkg/strip.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.561)
- **Top Global Matches:** file_cluster_4: 7.561, file_cluster_6: 9.455, file_cluster_9: 13.48
- **Magnitude:** 580.38 | **LOC:** 540 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **13**; blast radius 0.92; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (11.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate-stripped-directory` **(Many-Argument Workhorses)** (Impact: 210.1)
  * `explore` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `add-drop+keeps` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `check-strip-compatible` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `fixup-info` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* ;; Used in binary[-lib] mode for collection level, all modes for package level:
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.92
  * `Betweenness (structural):` 0.107768 | `Closeness (structural):` 0.170661
  * `Imports (Out-Degree: 22):` cm, file, format, list, match, path, set, cross-system...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `racket/collects/file/gunzip.rkt` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.44)
- **Top Global Matches:** file_cluster_6: 8.44, file_cluster_4: 8.542, file_cluster_10: 15.039
- **Magnitude:** 569.28 | **LOC:** 955 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **1**; blast radius 1.452; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate` **(Many-Argument Workhorses)** (Impact: 138.4)
  * `huft_build` **(Many-Argument Workhorses)** (Impact: 87.5)
  * `do-gunzip` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `inflate_codes` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `inflate_dynamic` **(I/O & Config Routines)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 78`, Commented-Out Code `dead_code: 4`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.452
  * `Betweenness (structural):` 0.00019 | `Closeness (structural):` 0.165132
  * `Imports (Out-Degree: 4):` base
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `racket/collects/syntax/kerncase.rkt` (SCHEME) | Magnitude: 18.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 10), Preprocessor Directives & Macros (macros: 10), Closures & Lambdas (closures: 8)
- `racket/collects/racket/private/custom-hash.rkt` (SCHEME) | Magnitude: 172.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), Calls & Signatures With Arguments (args: 60), Function Declarations (func_start: 60), Global State (globals: 38)
- `racket/collects/pkg/private/lock.rkt` (SCHEME) | Magnitude: 25.74 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Branches & Conditionals (branch: 6), Closures & Lambdas (closures: 5), Short-Circuit Boolean Operators (short_circuit: 4)
- `racket/collects/racket/private/kw-file.rkt` (SCHEME) | Magnitude: 213.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Branches & Conditionals (branch: 40), Error Exits (raise/throw/abort) (panics_and_aborts: 40), Function Declarations (func_start: 14)
- `racket/collects/racket/generic.rkt` (SCHEME) | Magnitude: 69.22 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 310), Branches & Conditionals (branch: 23), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 20), Preprocessor Directives & Macros (macros: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `racket/collects/pkg/private/path.rkt` (SCHEME) | Magnitude: 36.04 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Branches & Conditionals (branch: 9), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `racket/collects/racket/contract/region.rkt` (SCHEME) | Magnitude: 95.42 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 736), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Branches & Conditionals (branch: 51), Closures & Lambdas (closures: 26)
- `racket/collects/openssl/sha1.rkt` (SCHEME) | Magnitude: 10.22 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Branches & Conditionals (branch: 4), Short-Circuit Boolean Operators (short_circuit: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `racket/collects/syntax/parse/private/rep-data.rkt` (SCHEME) | Magnitude: 66.12 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Calls & Signatures With Arguments (args: 14), Function Declarations (func_start: 14), Branches & Conditionals (branch: 8)
- `racket/collects/syntax/readerr.rkt` (SCHEME) | Magnitude: 44.74 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Branches & Conditionals (branch: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `racket/collects/racket/contract/private/in.rkt` (SCHEME) | Magnitude: 16.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Comprehensions & Collection Pipelines (comprehensions: 4), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 4), Preprocessor Directives & Macros (macros: 4)
- `racket/collects/syntax/parse/experimental/template.rkt` (SCHEME) | Magnitude: 15.6 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Branches & Conditionals (branch: 3), Closures & Lambdas (closures: 3), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3)
- `racket/collects/racket/bool.rkt` (SCHEME) | Magnitude: 21.86 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Branches & Conditionals (branch: 7), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Preprocessor Directives & Macros (macros: 6)
- `racket/collects/racket/shared.rkt` (SCHEME) | Magnitude: 15.2 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Closures & Lambdas (closures: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Imports & Includes (import: 1)
- `racket/collects/syntax/parse/private/parse.rkt` (SCHEME) | Magnitude: 34.36 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 28), Preprocessor Directives & Macros (macros: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `racket/collects/racket/match/runtime.rkt` (SCHEME) | Magnitude: 33.86 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 11), Branches & Conditionals (branch: 10)
- `racket/collects/syntax/macro-testing.rkt` (SCHEME) | Magnitude: 10.42 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5), Preprocessor Directives & Macros (macros: 5), Branches & Conditionals (branch: 4)
- `racket/collects/ffi/unsafe/private/win32.rkt` (SCHEME) | Magnitude: 46.24 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Global State (globals: 122), Branches & Conditionals (branch: 9), Calls & Signatures With Arguments (args: 9)
- `racket/collects/racket/dict.rkt` (SCHEME) | Magnitude: 37.02 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 11), Branches & Conditionals (branch: 8)
- `racket/collects/version/check.rkt` (SCHEME) | Magnitude: 34.24 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Branches & Conditionals (branch: 13), Function Declarations (func_start: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `racket/collects/racket/private/generic.rkt` (SCHEME) | Magnitude: 224.48 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 554), Branches & Conditionals (branch: 60), Calls & Signatures With Arguments (args: 26), Function Declarations (func_start: 26)
- `racket/collects/xml/private/reader.rkt` (SCHEME) | Magnitude: 196.44 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 351), Branches & Conditionals (branch: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 35), File & Network I/O (io: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `racket/collects/file/gunzip.rkt` (SCHEME) | Magnitude: 569.28 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 188), State Mutation (state_mutation: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Tab Indentation (indent_tabs: 74)
- `racket/collects/compiler/private/cm-minimal.rkt` (SCHEME) | Magnitude: 1055.52 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 901), Short-Circuit Boolean Operators (short_circuit: 121), Branches & Conditionals (branch: 89), Function Declarations (func_start: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `racket/collects/syntax/template.rkt` (SCHEME) | Magnitude: 68.2 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Short-Circuit Boolean Operators (short_circuit: 12), Branches & Conditionals (branch: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/ci-pr.yml` -> Churn: **77.95%** | Cog Load: 0.0% | Debt: 99.8937%
- `.github/workflows/ci-push-x86_linux.yml` -> Churn: **77.95%** | Cog Load: 6.244% | Debt: 100.0%
- `.github/workflows/ci-push_macos.yml` -> Churn: **77.95%** | Cog Load: 4.8722% | Debt: 99.9993%
- `Makefile` -> Churn: **50.91%** | Cog Load: 3.4625% | Debt: 99.9962%
- `.github/workflows/ubsan-x86.yml` -> Churn: **50.02%** | Cog Load: 4.9177% | Debt: 100.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `racket/collects/setup/setup-core.rkt` -> **Matthew Flatt** (100.0% isolated ownership) | Magnitude: 1726.92
- `racket/collects/compiler/embed.rkt` -> **Matthew Flatt** (100.0% isolated ownership) | Magnitude: 1572.78
- `racket/collects/ffi/unsafe.rkt` -> **Matthew Flatt** (100.0% isolated ownership) | Magnitude: 792.64
- `racket/collects/net/git-checkout.rkt` -> **Matthew Flatt** (100.0% isolated ownership) | Magnitude: 649.36
- `racket/collects/setup/private/pkg-deps.rkt` -> **Matthew Flatt** (100.0% isolated ownership) | Magnitude: 631.72

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `racket/collects/compiler/cm.rkt` -> **Severity: 2.546** (Bridge: 0.0813 * Flux: 31.3103%)
- `racket/collects/compiler/private/xform.rkt` -> **Severity: 2.411** (Bridge: 0.1171 * Flux: 20.5971%)
- `racket/collects/setup/setup-core.rkt` -> **Severity: 1.592** (Bridge: 0.1078 * Flux: 14.7692%)
- `racket/collects/racket/private/for.rkt` -> **Severity: 1.39** (Bridge: 0.0836 * Flux: 16.6246%)
- `racket/collects/ffi/unsafe.rkt` -> **Severity: 1.339** (Bridge: 0.0392 * Flux: 34.1375%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `racket/collects/racket/private/for.rkt` -> **Severity: 22.251** (Embedded: 0.4379 * Error Risk: 50.8136%)
- `racket/collects/racket/private/list.rkt` -> **Severity: 18.096** (Embedded: 0.3566 * Error Risk: 50.7444%)
- `racket/collects/racket/list.rkt` -> **Severity: 15.262** (Embedded: 0.297 * Error Risk: 51.383%)
- `racket/collects/racket/fasl.rkt` -> **Severity: 14.114** (Embedded: 0.2778 * Error Risk: 50.8017%)
- `racket/collects/racket/private/sort.rkt` -> **Severity: 14.001** (Embedded: 0.2468 * Error Risk: 56.7354%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `racket/collects/racket/private/for.rkt` -> **Severity: 7053.7** (Blast Radius: 70.537 * Doc Risk: 100.0%)
- `racket/collects/compiler/private/elf.rkt` -> **Severity: 6074.9** (Blast Radius: 60.749 * Doc Risk: 100.0%)
- `racket/collects/racket/private/list.rkt` -> **Severity: 4044.1** (Blast Radius: 40.441 * Doc Risk: 100.0%)
- `racket/collects/racket/private/kw-file.rkt` -> **Severity: 3823.4** (Blast Radius: 38.234 * Doc Risk: 100.0%)
- `racket/collects/racket/fasl.rkt` -> **Severity: 1490.5** (Blast Radius: 14.905 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 276 literal sites + 1 sites through wrappers = 277
- **`panics_and_aborts`:** 2751 literal sites + 6 sites through wrappers = 2757

- `bad` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `racket/collects/racket/private/class-internal.rkt`
- `clean` (function, debug_prints, primitive): 1 call sites in 1 files -- `Makefile`
- `clean` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `Makefile`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 49627 call pairs -- scoped 18.0%, unique 5.9%, ambiguous 2.5%, external 73.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| scheme | 49613 | 18.0% | 5.9% | 2.5% | 73.6% |
| shell | 14 | 21.4% | 0.0% | 0.0% | 78.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 499 source files by call graph, 0 headers by include count, 223 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `racket/collects/racket/private/for.rkt` | 230 | 749 | 821 |
| `racket/collects/racket/private/kw-file.rkt` | 123 | 336 | 347 |
| `racket/collects/racket/private/list.rkt` | 105 | 164 | 206 |
| `racket/collects/racket/list.rkt` | 49 (+19 possible) | 86 | 115 |
| `racket/collects/racket/contract/private/blame.rkt` | 42 | 142 | 213 |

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
