# ARCHITECTURAL_BRIEF: bugzilla
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/bugzilla/bugzilla` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 667 analyzed artifact(s), 108234 LOC.
- **Load-bearing artifact:** `Bugzilla/Constants.pm` -- 152 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `importxml.pl` -- pulls in 33 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Bugzilla/Bug.pm` at magnitude 3570.78 (structural weight, not risk).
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
| Total Artifacts | 927 |
| Analyzed Artifacts (Scanned) | 667 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 260 |
| Total LOC | 108234 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 72.0% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.301 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2548 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9989 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 18 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 289 | 74583 | 43.3% |
| HTML | 277 | 26861 | 41.5% |
| PLAINTEXT | 32 | 0 | 4.8% |
| JAVASCRIPT | 19 | 2904 | 2.8% |
| CSS | 18 | 2689 | 2.7% |
| MARKDOWN | 9 | 0 | 1.3% |
| SHELL | 7 | 167 | 1.0% |
| CSV | 5 | 138 | 0.7% |
| YAML | 3 | 109 | 0.4% |
| XML | 3 | 0 | 0.4% |
| PYTHON | 2 | 423 | 0.3% |
| DOCKERFILE | 1 | 60 | 0.1% |
| MAKEFILE | 1 | 128 | 0.1% |
| BATCH | 1 | 172 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 667 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 52%, Large Core Modules (3) 13%, Declarative / Non-Code 11%, Compute Cores Files 10%, Parameter Forwarders Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 626 | 93.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 41 | 6.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 260*

**Composition by Extension & Reason:**
- `.rst`: 84x Excluded (Unsupported Extension: '.rst'), 3x Excluded (ignored directory: docs)
- `.js`: 50x Excluded (Saturation: Line 7 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 14 exceeds 500 chars)
- `.png`: 43x Excluded (Explicitly Denied Extension: '.png')
- `.css`: 24x Excluded (Saturation: Line 7 exceeds 500 chars)
- `.gif`: 16x Excluded (Explicitly Denied Extension: '.gif')
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable)
- `.tmpl`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 16 exceeds 500 chars)
- `.conf`: 2x Excluded (Unsupported Extension: '.conf')
- `.cnf`: 2x Excluded (Unsupported Extension: '.cnf')
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.swf`: 2x Excluded (Unsupported Extension: '.swf')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mariadb`: 1x Excluded (Unsupported Extension: '.mariadb')
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.pm`: 1x Excluded (Machine-Generated Source Code Signature: 51 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.1 | 14.9 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.5 | 26.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 34.9 | 12.2 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.7 | 3.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 79.9 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 24.5 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 39.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1265 | 160 | 4 | `Bugzilla/Bug.pm` |
| cleanup | 122 | 62 | 0 | `contrib/extension-convert.pl` |
| guards | 1022 | 356 | 3 | `template/en/default/global/user-error.html.tmpl` |
| danger | 810 | 159 | 4 | `js/yui/grids/grids.css` |
| concurrency | 15 | 10 | 0 | `Bugzilla/JobQueue.pm` |
| connectivity | 3639 | 383 | 14 | `Bugzilla/Bug.pm` |
| io | 1882 | 275 | 8 | `Bugzilla/WebService/Bug.pm` |
| crypto | 0 | 0 | 0 | - |
| ipc | 29 | 20 | 0 | `Bugzilla/Install.pm` |
| time | 151 | 46 | 0 | `Bugzilla/WebService/Bug.pm` |
| serialization | 12 | 3 | 0 | `js/comment-tagging.js` |
| regex | 1760 | 178 | 5 | `Bugzilla/Template.pm` |
| events | 414 | 135 | 2 | `Bugzilla/Migrate/Gnats.pm` |
| tests | 103 | 18 | 0 | `t/002goodperl.t` |
| docs | 371 | 155 | 1 | `Bugzilla/DB/Schema.pm` |
| debt | 4371 | 327 | 14 | `Bugzilla/WebService/Bug.pm` |
| mutation | 19802 | 553 | 72 | `Bugzilla/DB/Schema.pm` |
| dead_code | 393 | 111 | 1 | `extensions/Example/Extension.pm` |
| credential | 51 | 1 | 0 | `docker/startup.sh` |
| threat | 3 | 3 | 0 | `Bugzilla/WebService/Server/XMLRPC.pm` |
| ml_ai | 215 | 36 | 0 | `Bugzilla/WebService/Bug.pm` |
| ui | 709 | 115 | 2 | `template/en/default/global/messages.html.tmpl` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.25**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Bugzilla/WebService/Bug.pm` (Hits: 66)
- `template/en/default/pages/release-notes.html.tmpl` (Hits: 61)
- `template/en/default/bug/edit.html.tmpl` (Hits: 54)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Constants.pm** (`Bugzilla/Constants.pm`) — 152 inbound connections
2. **Error.pm** (`Bugzilla/Error.pm`) — 139 inbound connections
3. **Util.pm** (`Bugzilla/Util.pm`) — 132 inbound connections
4. **User.pm** (`Bugzilla/User.pm`) — 52 inbound connections
5. **Token.pm** (`Bugzilla/Token.pm`) — 40 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **importxml.pl** (`importxml.pl`) — 33 outbound dependencies
2. **User.pm** (`Bugzilla/User.pm`) — 30 outbound dependencies
3. **Bugzilla.pm** (`Bugzilla.pm`) — 29 outbound dependencies
4. **Bug.pm** (`Bugzilla/Bug.pm`) — 28 outbound dependencies
5. **Template.pm** (`Bugzilla/Template.pm`) — 28 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `process_bug` **(Many-Argument Workhorses)** (@ `importxml.pl`) -> Impact: **368.8** | LOC: 864
  * *Intent:* # This subroutine will be called once for each <bug> in the xml file. # It is called as soon as the closing </bug> tag is parsed. # If this bug had an...
- `create` **(Many-Argument Workhorses)** (@ `Bugzilla/Template.pm`) -> Impact: **324.7** | LOC: 499
  * *Intent:* # Construct the Template object # Note that all of the failure cases here can't use templateable errors, # since we won't have a template to use...
- `bz_setup_database` **(Compute Cores)** (@ `Bugzilla/DB/MariaDB.pm`) -> Impact: **154.5** | LOC: 545
- `bz_setup_database` **(Compute Cores)** (@ `Bugzilla/DB/Mysql.pm`) -> Impact: **154.5** | LOC: 545
- `update` **(Many-Argument Workhorses)** (@ `Bugzilla/Bug.pm`) -> Impact: **138.0** | LOC: 336
- `Send` **(Many-Argument Workhorses)** (@ `Bugzilla/BugMail.pm`) -> Impact: **133.4** | LOC: 268
  * *Intent:* # changer, owner, qa, reporter, cc # Optional hash contains values of people which will be forced to those # roles when the email is sent. # All the n...
- `notify` **(Many-Argument Workhorses)** (@ `Bugzilla/Flag.pm`) -> Impact: **111.2** | LOC: 117
- `match_field` **(Many-Argument Workhorses)** (@ `Bugzilla/User.pm`) -> Impact: **108.3** | LOC: 206
- `get_activity` **(Many-Argument Workhorses)** (@ `Bugzilla/Bug.pm`) -> Impact: **95.7** | LOC: 169
  * *Intent:* # Get the activity of a bug, starting from $starttime (if given). # This routine assumes Bugzilla::Bug->check has been previously called.
- `extract_flags_from_cgi` **(Many-Argument Workhorses)** (@ `Bugzilla/Flag.pm`) -> Impact: **95.3** | LOC: 142

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Bugzilla` | 45 | 17384.7 | 28.79% | 46.33% |
| `__monolith__` | 71 | 8092.88 | 40.49% | 30.48% |
| `Bugzilla/DB` | 7 | 2545.92 | 28.81% | 37.3% |
| `js` | 14 | 2541.12 | 56.15% | 72.37% |
| `Bugzilla/Install` | 6 | 2360.72 | 25.94% | 19.15% |
| `template/en/default/bug` | 20 | 2324.28 | 2.2% | 74.44% |
| `Bugzilla/WebService` | 13 | 2198.62 | 19.29% | 31.09% |
| `template/en/default/search` | 12 | 1637.23 | 5.0% | 22.66% |
| `Bugzilla/DB/Schema` | 5 | 1115.06 | 54.12% | 18.55% |
| `template/en/default/attachment` | 14 | 964.99 | 0.88% | 72.94% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Bugzilla/BugUrl/Bugzilla/Local.pm` -> **100.0%** Exposure
- `Bugzilla/BugUrl/Launchpad.pm` -> **100.0%** Exposure
- `Bugzilla/Field/ChoiceInterface.pm` -> **100.0%** Exposure
- `Bugzilla/Flag.pm` -> **100.0%** Exposure
- `Bugzilla/WebService/Bug.pm` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Bugzilla/Chart.pm` -> **100.0%** Exposure
- `Bugzilla/DB/Schema/Oracle.pm` -> **100.0%** Exposure
- `Bugzilla/User/Setting/Skin.pm` -> **100.0%** Exposure
- `Bugzilla/User/Setting/Timezone.pm` -> **100.0%** Exposure
- `Bugzilla/WebService/Util.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `extensions/Example/Extension.pm` -> **68** Orphaned Functions | **0** Duplicates
- `js/field.js` -> **20** Orphaned Functions | **0** Duplicates
- `extensions/Voting/Extension.pm` -> **17** Orphaned Functions | **0** Duplicates
- `js/attachment.js` -> **15** Orphaned Functions | **0** Duplicates
- `Bugzilla/DB/Schema.pm` -> **14** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `docker/startup.sh` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `54` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2500` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Bugzilla/Bug.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_4: 6.907, file_cluster_15: 9.922, file_cluster_16: 11.059
- **Magnitude:** 3570.78 | **LOC:** 5124 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **28**; blast radius 6.517; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 138.0)
  * `get_activity` **(Many-Argument Workhorses)** (Impact: 95.7)
    * *Intent:* # Get the activity of a bug, starting from $starttime (if given). # This routine assumes Bugzilla::B...
  * `_set_product` **(Many-Argument Workhorses)** (Impact: 71.8)
    * *Intent:* # For security reasons, you have to use set_all to change the product. # See the strict_isolation ch...
  * `_check_bug_status` **(Many-Argument Workhorses)** (Impact: 69.9)
  * `check_can_change_field` **(Compute Cores)** (Impact: 66.2)
    * *Intent:* # can add code here for site-specific policy changes, according to the # instructions given in the B...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 393 instances
* *Manual Memory Allocation (weighted view):* 83
* *State Mutation (weighted view):* 1252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 647`, Structural Keywords (return/def/void/export) `structural_boundaries: 1512`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 466`, FIXME / HACK Markers `fragile_debt: 209`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 138`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.517
  * `Betweenness (structural):` 0.002971 | `Closeness (structural):` 0.090221
  * `Imports (Out-Degree: 20):` Bugzilla::Attachment, Bugzilla::BugMail, Bugzilla::BugUrl, Bugzilla::BugUserLastVisit, Bugzilla::Comment, Bugzilla::Component, Bugzilla::Constants, Bugzilla::Error...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `Bugzilla/Search.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.506)
- **Top Global Matches:** file_cluster_15: 6.506, file_cluster_4: 7.054, file_cluster_16: 8.5
- **Magnitude:** 1839.28 | **LOC:** 3562 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **25**; blast radius 2.249; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (53.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_multiselect_isempty` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* # We can't use the normal operator_functions to build isempty queries which # join to different tabl...
  * `_user_nonchanged` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* # For all the "user" fields--assigned_to, reporter, qa_contact, # cc, commenter, requestee, etc.
  * `SqlifyDate` **(Compute Cores)** (Impact: 33.2)
  * `_multiselect_table` **(Compute Cores)** (Impact: 32.5)
  * `_special_parse_chfield` **(Compute Cores)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 768
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 1076`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 304`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 20`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 17`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.249
  * `Betweenness (structural):` 0.001466 | `Closeness (structural):` 0.061898
  * `Imports (Out-Degree: 12):` Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field, Bugzilla::Group, Bugzilla::Keyword, Bugzilla::Search::Clause, Bugzilla::Search::ClauseGroup, Bugzilla::Search::Condition...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `Bugzilla/User.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.844)
- **Top Global Matches:** file_cluster_4: 6.844, file_cluster_15: 8.479, file_cluster_11: 9.949
- **Magnitude:** 1716.2 | **LOC:** 3408 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **30**; blast radius 12.563; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (65.8%), Guard Balance (formerly Safety Score) (60.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_field` **(Many-Argument Workhorses)** (Impact: 108.3)
  * `wants_bug_mail` **(Many-Argument Workhorses)** (Impact: 66.4)
    * *Intent:* # Returns true if the user wants mail for a given bug change.
  * `_update_groups` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `can_enter_product` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `match` **(Many-Argument Workhorses)** (Impact: 38.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 475`, Structural Keywords (return/def/void/export) `structural_boundaries: 787`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 182`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 49`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 105`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.563
  * `Betweenness (structural):` 0.007917 | `Closeness (structural):` 0.112849
  * `Imports (Out-Degree: 19):` Bugzilla::Auth, Bugzilla::BugMail, Bugzilla::BugUserLastVisit, Bugzilla::Classification, Bugzilla::Component, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `importxml.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.256)
- **Top Global Matches:** file_cluster_8: 9.256, file_cluster_3: 15.936, file_cluster_6: 21.235
- **Magnitude:** 1360.3 | **LOC:** 1399 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.4%), Complexity Load (formerly Cognitive Load) (91.1%), Guard Balance (formerly Safety Score) (81.6%)
- **Documentation Coverage:** 65.9205% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_bug` **(Many-Argument Workhorses)** (Impact: 368.8)
    * *Intent:* # This subroutine will be called once for each <bug> in the xml file. # It is called as soon as the ...
  * `flag_handler` **(Many-Argument Workhorses)** (Impact: 84.9)
    * *Intent:* # This subroutine handles flags for process_bug. It is generic in that # it can handle both attachme...
  * `process_attachment` **(Compute Cores)** (Impact: 32.9)
    * *Intent:* # Parse attachments. # # This subroutine is called once for each attachment in the xml file. # It is...
  * `init` **(Compute Cores)** (Impact: 11.5)
    * *Intent:* ############################################################################### # XML Handlers # ###...
  * `MailMessage` **(Parameter Forwarders)** (Impact: 6.8)
    * *Intent:* ############################################################################### # Helper sub routine...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 261 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 813
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 291`, FIXME / HACK Markers `fragile_debt: 55`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` Bugzilla, Bugzilla::Attachment, Bugzilla::Bug, Bugzilla::BugMail, Bugzilla::Component, Bugzilla::Constants, Bugzilla::Field, Bugzilla::FlagType...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `template/en/default/bug/edit.html.tmpl` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.136)
- **Top Global Matches:** file_cluster_2: 5.136, file_cluster_13: 5.645, file_cluster_17: 6.238
- **Magnitude:** 1204.35 | **LOC:** 1253 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (13.4%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, FIXME / HACK Markers `fragile_debt: 220`
* *Architecture:* File & Network I/O `io: 54`, Public / Exported Surface `api: 100`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/Install/DB.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.912)
- **Top Global Matches:** file_cluster_4: 6.912, file_cluster_15: 9.486, file_cluster_11: 9.811
- **Magnitude:** 1154.96 | **LOC:** 4300 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.932; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.8%), Mutation Surface (formerly State Flux) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_convert_groups_system_from_groupset` **(I/O & Config Routines)** (Impact: 46.5)
  * `_initialize_workflow_for_upgrade` **(Compute Cores)** (Impact: 44.0)
  * `update_table_definitions` **(I/O & Config Routines)** (Impact: 41.9)
    * *Intent:* # absolutely necessary. # # The subroutines should have long, descriptive names, so that you # can e...
  * `_copy_old_charts_into_database` **(I/O & Config Routines)** (Impact: 30.1)
  * `_convert_attachment_statuses_to_flags` **(I/O & Config Routines)** (Impact: 27.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 112 instances
* *Manual Memory Allocation (weighted view):* 49
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 367`, Structural Keywords (return/def/void/export) `structural_boundaries: 830`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 135`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 124`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.932
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.001499
  * `Imports (Out-Degree: 8):` Bugzilla::BugUrl, Bugzilla::Constants, Bugzilla::Field, Bugzilla::Hook, Bugzilla::Install, Bugzilla::Install::Util, Bugzilla::Series, Bugzilla::Util...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Bugzilla/WebService/Bug.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.421)
- **Top Global Matches:** file_cluster_6: 7.421, file_cluster_8: 12.256, file_cluster_4: 14.047
- **Magnitude:** 953.06 | **LOC:** 4693 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 1.277; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (95.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_bug_to_hash` **(Many-Argument Workhorses)** (Impact: 79.5)
    * *Intent:* ############################## # Private Helper Subroutines # ############################## # A hel...
  * `search` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `_legal_field_values` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `update_attachment` **(I/O & Config Routines)** (Impact: 29.8)
  * `update_comment_tags` **(Compute Cores)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 130 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 414
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 428`, Structural Keywords (return/def/void/export) `structural_boundaries: 642`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 154`, FIXME / HACK Markers `fragile_debt: 435`
* *Architecture:* File & Network I/O `io: 66`, Public / Exported Surface `api: 19`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.277
  * `Betweenness (structural):` 0.000185 | `Closeness (structural):` 0.002249
  * `Imports (Out-Degree: 18):` Bugzilla::Bug, Bugzilla::BugMail, Bugzilla::Comment, Bugzilla::Comment::TagWeights, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field, Bugzilla::FlagType...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Bugzilla/Flag.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.491)
- **Top Global Matches:** file_cluster_6: 7.491, file_cluster_4: 7.878, file_cluster_15: 14.779
- **Magnitude:** 885.42 | **LOC:** 1310 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **16**; blast radius 3.175; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.0%)
- **Documentation Coverage:** 68.1159% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notify` **(Many-Argument Workhorses)** (Impact: 111.2)
  * `extract_flags_from_cgi` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `set_flag` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* ###################################################################### # Creating and Modifying ####...
  * `_check_requestee` **(Many-Argument Workhorses)** (Impact: 68.3)
  * `multi_extract_flags_from_cgi` **(Many-Argument Workhorses)** (Impact: 61.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 61 instances
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 70`, FIXME / HACK Markers `fragile_debt: 78`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.175
  * `Betweenness (structural):` 0.001001 | `Closeness (structural):` 0.087303
  * `Imports (Out-Degree: 10):` Bugzilla::Attachment, Bugzilla::Bug, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field, Bugzilla::FlagType, Bugzilla::Hook, Bugzilla::Mailer...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `Bugzilla/Template.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_4: 7.488, file_cluster_6: 10.833, file_cluster_9: 12.145
- **Magnitude:** 793.12 | **LOC:** 1439 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **28**; blast radius 1.345; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Debt Markers (formerly Tech Debt) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 324.7)
    * *Intent:* # Construct the Template object # Note that all of the failure cases here can't use templateable err...
  * `quoteUrls` **(Many-Argument Workhorses)** (Impact: 63.8)
    * *Intent:* # This routine quoteUrls contains inspirations from the HTML::FromText CPAN # module by Gareth Rees ...
  * `get_attachment_link` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* # Creates a link to an attachment, including its title.
  * `get_format` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `_concatenate_js` **(Compute Cores)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 34`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.345
  * `Betweenness (structural):` 0.000155 | `Closeness (structural):` 0.004498
  * `Imports (Out-Degree: 13):` Bugzilla::Bug, Bugzilla::Classification, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Hook, Bugzilla::Install::Requirements, Bugzilla::Install::Util, Bugzilla::Keyword...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `template/en/default/bug/create/create.html.tmpl` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.43)
- **Top Global Matches:** file_cluster_2: 4.43, file_cluster_13: 5.027, file_cluster_17: 5.586
- **Magnitude:** 764.44 | **LOC:** 673 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (49.3%), Mutation Surface (formerly State Flux) (13.4%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, FIXME / HACK Markers `fragile_debt: 51`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/DB.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.985)
- **Top Global Matches:** file_cluster_15: 4.985, file_cluster_11: 7.37, file_cluster_16: 7.773
- **Magnitude:** 736.4 | **LOC:** 3011 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 1.158; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (68.0%), Guard Balance (formerly Safety Score) (53.5%), Debt Markers (formerly Tech Debt) (15.3%)
- **Documentation Coverage:** 97.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bz_check_server_version` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `bz_add_column` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* ##################################################################### # Schema Modification Methods ...
  * `_check_references` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* # This is used before adding a foreign key to a column, to make sure # that the database won't fail ...
  * `bz_add_fks` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `bz_alter_column` **(Many-Argument Workhorses)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 515`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 52`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 61`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.158
  * `Betweenness (structural):` 0.000123 | `Closeness (structural):` 0.004498
  * `Imports (Out-Degree: 10):` Bugzilla::Constants, Bugzilla::DB::QuoteIdentifier, Bugzilla::DB::Schema, Bugzilla::Error, Bugzilla::Install::Localconfig, Bugzilla::Install::Requirements, Bugzilla::Install::Util, Bugzilla::Mailer...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `template/en/default/search/form.html.tmpl` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.544)
- **Top Global Matches:** file_cluster_13: 5.544, file_cluster_2: 5.644, file_cluster_17: 6.503
- **Magnitude:** 722.38 | **LOC:** 340 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Debt Markers (formerly Tech Debt) (36.0%), Mutation Surface (formerly State Flux) (20.2%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 36`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/field.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_15: 6.515, file_cluster_11: 8.336, file_cluster_10: 8.395
- **Magnitude:** 701.68 | **LOC:** 1117 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.4%), Complexity Load (formerly Cognitive Load) (58.5%), Debt Markers (formerly Tech Debt) (49.3%)
- **Documentation Coverage:** 85.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `showEditableField` **(Compute Cores)** (Impact: 26.2)
    * *Intent:* /* showEditableField (e, ContainerInputArray) * Function hides the (edit) link and the text and disp...
  * `validateEnterBug` **(Compute Cores)** (Impact: 23.0)
  * `setFieldFromCalendar` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* /* This is the selectEvent for our Calendar objects on our custom * DateTime fields. */
  * `showHideStatusItems` **(Compute Cores)** (Impact: 21.2)
  * `handleVisControllerValueChange` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* /** * Called by showFieldWhen when a field's visibility controller * changes values. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 54`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/DB/Schema.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.07)
- **Top Global Matches:** file_cluster_4: 7.07, file_cluster_15: 7.102, file_cluster_16: 8.899
- **Magnitude:** 637.16 | **LOC:** 3189 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 1.351; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.4%), Guard Balance (formerly Safety Score) (52.8%), Debt Markers (formerly Tech Debt) (29.4%)
- **Documentation Coverage:** 72.2892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_alter_column_ddl` **(Many-Argument Workhorses)** (Impact: 83.3)
  * `_set_nulls_sql` **(Many-Argument Workhorses)** (Impact: 30.4)
    * *Intent:* # Helps handle any fields that were NULL before, if we have a default, # when doing an ALTER COLUMN.
  * `get_type_ddl` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* #--------------------------------------------------------------------------
  * `get_fk_ddl` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `get_table_ddl` **(Compute Cores)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 37`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.351
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.004685
  * `Imports (Out-Degree: 4):` Bugzilla::Constants, Bugzilla::Error, Bugzilla::Hook, Bugzilla::Util, Carp, Data::Dumper, Digest::MD5, Hash::Util...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Bugzilla/Object.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_4: 6.772, file_cluster_15: 8.31, file_cluster_9: 9.609
- **Magnitude:** 613.68 | **LOC:** 1595 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.926; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (28.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match` **(Compute Cores)** (Impact: 41.7)
    * *Intent:* # * Add a MATCH_JOIN constant so that we can join against # certain other tables for the WHERE crite...
  * `_do_list_select` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `update` **(Compute Cores)** (Impact: 33.2)
  * `_load_from_db` **(Compute Cores)** (Impact: 25.7)
    * *Intent:* # Bugzilla::Object, make sure that you modify bz_setup_database # in Bugzilla::DB::Pg appropriately,...
  * `new` **(Compute Cores)** (Impact: 24.6)
    * *Intent:* ############################### #### Initialization #### ###############################
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 46 instances
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 539`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 56`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 26`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.926
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001499
  * `Imports (Out-Degree: 4):` Bugzilla::Constants, Bugzilla::Error, Bugzilla::Hook, Bugzilla::Util, Date::Parse, List::MoreUtils, Scalar::Util, constant...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `xt/lib/Bugzilla/Test/Search.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_15: 7.185, file_cluster_4: 7.2, file_cluster_11: 8.894
- **Magnitude:** 580.42 | **LOC:** 1032 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 1.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.3%), Complexity Load (formerly Cognitive Load) (30.9%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_create_one_bug` **(Many-Argument Workhorses)** (Impact: 48.3)
    * *Intent:* ################ # Bug Creation # ################
  * `_create_field_values` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* ######################## # Field Value Creation # ########################
  * `_get_attach_values` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* # Attachments
  * `_get_flag_values` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `_set_bug_id_fields` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 253
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 101`, FIXME / HACK Markers `fragile_debt: 95`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.253
  * `Betweenness (structural):` 0.000131 | `Closeness (structural):` 0.001499
  * `Imports (Out-Degree: 14):` Bugzilla::Attachment, Bugzilla::Bug, Bugzilla::Constants, Bugzilla::Field, Bugzilla::Field::Choice, Bugzilla::FlagType, Bugzilla::Group, Bugzilla::Install...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Bugzilla/Util.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.809)
- **Top Global Matches:** file_cluster_15: 6.809, file_cluster_11: 8.368, file_cluster_4: 8.556
- **Magnitude:** 561.96 | **LOC:** 1361 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **132** in-repo importer(s); it depends on **21**; blast radius 51.741; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.4%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diff_arrays` **(Compute Cores)** (Impact: 32.0)
  * `is_ipv6` **(Compute Cores)** (Impact: 27.1)
    * *Intent:* # Copied from Data::Validate::IP::is_ipv6().
  * `join_activity_entries` **(Compute Cores)** (Impact: 25.6)
  * `datetime_from` **(Compute Cores)** (Impact: 24.2)
  * `format_time` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 59`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 43`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 51.741
  * `Betweenness (structural):` 0.000644 | `Closeness (structural):` 0.225978
  * `Imports (Out-Degree: 3):` Bugzilla::Constants, Bugzilla::Error, Bugzilla::RNG, Carp, Date::Format, Date::Parse, DateTime, Digest...
  * `Imported By (In-Degree: 132):` (Excluded from Brief to save tokens)

### `Bugzilla/DB/MariaDB.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.741)
- **Top Global Matches:** file_cluster_15: 6.741, file_cluster_4: 7.729, file_cluster_16: 8.709
- **Magnitude:** 560.54 | **LOC:** 1301 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (61.2%), Guard Balance (formerly Safety Score) (59.6%)
- **Documentation Coverage:** 90.1639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bz_setup_database` **(Compute Cores)** (Impact: 154.5)
  * `_fix_defaults` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* # When you import a MySQL 3/4 mysqldump into MySQL 5, columns that # aren't supposed to have default...
  * `BUILDARGS` **(Compute Cores)** (Impact: 20.4)
  * `sql_fulltext_search` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `bz_index_info_real` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 53`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 28`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Bugzilla::Config, Bugzilla::Constants, Bugzilla::DB::Schema::MariaDB, Bugzilla::Error, Bugzilla::Install::Util, Bugzilla::Util, Carp, List::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/DB/Mysql.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.656)
- **Top Global Matches:** file_cluster_15: 6.656, file_cluster_4: 7.758, file_cluster_16: 8.667
- **Magnitude:** 558.84 | **LOC:** 1301 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (61.2%), Guard Balance (formerly Safety Score) (59.6%)
- **Documentation Coverage:** 90.1639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bz_setup_database` **(Compute Cores)** (Impact: 154.5)
  * `_fix_defaults` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* # When you import a MySQL 3/4 mysqldump into MySQL 5, columns that # aren't supposed to have default...
  * `BUILDARGS` **(Compute Cores)** (Impact: 20.4)
  * `sql_fulltext_search` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `bz_index_info_real` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 53`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 28`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Bugzilla::Config, Bugzilla::Constants, Bugzilla::DB::Schema::Mysql, Bugzilla::Error, Bugzilla::Install::Util, Bugzilla::Util, Carp, List::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/Migrate.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_4: 6.983, file_cluster_15: 7.784, file_cluster_11: 9.345
- **Magnitude:** 521.26 | **LOC:** 1249 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 1.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insert_bugs` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `create_legal_values` **(Compute Cores)** (Impact: 39.5)
  * `translate_value` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `_generate_description` **(Compute Cores)** (Impact: 14.7)
  * `translate_bug` **(Compute Cores)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 62`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 71`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 32`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.626
  * `Betweenness (structural):` 0.00011 | `Closeness (structural):` 0.001499
  * `Imports (Out-Degree: 12):` Bugzilla::Attachment, Bugzilla::Bug, Bugzilla::Component, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Install::Requirements, Bugzilla::Install::Util, Bugzilla::Product...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `extensions/Example/Extension.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.379)
- **Top Global Matches:** file_cluster_15: 5.379, file_cluster_11: 7.543, file_cluster_16: 8.173
- **Magnitude:** 507.66 | **LOC:** 1117 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.3%), Complexity Load (formerly Cognitive Load) (25.7%), Connectivity (formerly Api Exposure) (12.1%), Dead Code Surface (formerly Dead Code) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bug_check_can_change_field` **(Compute Cores)** (Impact: 22.8)
  * `bug_start_of_update` **(Compute Cores)** (Impact: 13.9)
  * `bug_end_of_update` **(Compute Cores)** (Impact: 13.9)
  * `email_in_after_parse` **(Compute Cores)** (Impact: 13.7)
  * `flag_end_of_update` **(Defensive Guards)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 366`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 55`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 36`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Bugzilla::Constants, Bugzilla::Error, Bugzilla::Extension::Example::Util, Bugzilla::Group, Bugzilla::Install::Filesystem, Bugzilla::Status, Bugzilla::User, Bugzilla::User::Setting...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/Product.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_4: 6.735, file_cluster_15: 7.947, file_cluster_11: 8.991
- **Magnitude:** 479.58 | **LOC:** 1186 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **19**; blast radius 5.763; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (60.8%), Guard Balance (formerly Safety Score) (57.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 41.5)
  * `set_group_controls` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `flag_types` **(Compute Cores)** (Impact: 23.3)
  * `remove_from_db` **(Compute Cores)** (Impact: 18.8)
  * `group_controls` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 32`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.763
  * `Betweenness (structural):` 0.00205 | `Closeness (structural):` 0.095369
  * `Imports (Out-Degree: 14):` Bugzilla::Bug, Bugzilla::Component, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field, Bugzilla::FlagType, Bugzilla::Group, Bugzilla::Hook...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `Bugzilla/BugMail.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.703)
- **Top Global Matches:** file_cluster_3: 9.703, file_cluster_8: 15.129, file_cluster_6: 27.871
- **Magnitude:** 468.42 | **LOC:** 659 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **18**; blast radius 3.826; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Send` **(Many-Argument Workhorses)** (Impact: 133.4)
    * *Intent:* # changer, owner, qa, reporter, cc # Optional hash contains values of people which will be forced to...
  * `_get_diffs` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `_get_new_bugmail_fields` **(Compute Cores)** (Impact: 34.7)
  * `sendMail` **(Compute Cores)** (Impact: 32.7)
  * `_generate_bugmail` **(Compute Cores)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 67`, FIXME / HACK Markers `fragile_debt: 49`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.826
  * `Betweenness (structural):` 0.000981 | `Closeness (structural):` 0.083363
  * `Imports (Out-Degree: 9):` Bugzilla::Bug, Bugzilla::Comment, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Hook, Bugzilla::MIME, Bugzilla::Mailer, Bugzilla::User...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `buglist.cgi` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.131)
- **Top Global Matches:** file_cluster_15: 6.131, file_cluster_11: 7.401, file_cluster_16: 8.094
- **Magnitude:** 460.88 | **LOC:** 1166 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (74.8%), Guard Balance (formerly Safety Score) (74.4%)
- **Documentation Coverage:** 65.9205% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetGroups` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* # Return groups available for at least one product of the buglist.
  * `InsertNamedQuery` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* # query_name - A string that names the new Named Query, or the name # of an old Named Query to updat...
  * `_get_common_flag_types` **(Compute Cores)** (Impact: 8.6)
  * `LookupNamedQuery` **(Compute Cores)** (Impact: 7.6)
  * `DiffDate` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* ################################################################################ # Utilities #######...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 388
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 140`, FIXME / HACK Markers `fragile_debt: 62`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` Apache2::RequestUtil, Bugzilla, Bugzilla::Bug, Bugzilla::Constants, Bugzilla::Error, Bugzilla::Field, Bugzilla::Product, Bugzilla::Search...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bugzilla/DB/Schema/Oracle.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.061)
- **Top Global Matches:** file_cluster_4: 6.061, file_cluster_6: 8.946, file_cluster_15: 11.953
- **Magnitude:** 458.84 | **LOC:** 563 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_alter_column_ddl` **(Many-Argument Workhorses)** (Impact: 94.5)
  * `_get_alter_type_sql` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `get_add_column_ddl` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `get_rename_table_sql` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `get_rename_column_ddl` **(Many-Argument Workhorses)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 68`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Bugzilla::Util, Carp, Moo, constant
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/Support/Files.pm` (PERL) | Magnitude: 23.02 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 17), Branches & Conditionals (branch: 9), Global State (globals: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `template/en/default/account/prefs/apikey.html.tmpl` (HTML) | Magnitude: 85.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19), Calls & Signatures With Arguments (args: 12)
- `template/en/default/bug/navigate.html.tmpl` (HTML) | Magnitude: 16.26 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 20), File & Network I/O (io: 18)
- `template/en/default/admin/milestones/confirm-delete.html.tmpl` (HTML) | Magnitude: 22.44 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Calls & Signatures With Arguments (args: 23), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `template/en/default/admin/params/editparams.html.tmpl` (HTML) | Magnitude: 23.8 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 32), Calls & Signatures With Arguments (args: 16)
- `template/en/default/list/change-columns.html.tmpl` (HTML) | Magnitude: 44.4 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 48), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `contrib/cmdline/buglist` (SHELL) | Magnitude: 0.14 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `xt/lib/Bugzilla/Test/Search/InjectionTest.pm` (PERL) | Magnitude: 44.06 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Space Indentation (indent_spaces: 30), Function Declarations (func_start: 8), Branches & Conditionals (branch: 7)
- `xt/lib/Bugzilla/Test/Search.pm` (PERL) | Magnitude: 580.42 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 603), Structural Keywords (return/def/void/export) (structural_boundaries: 375), State Mutation (state_mutation: 101), Branches & Conditionals (branch: 99)
- `template/en/default/account/prefs/saved-searches.html.tmpl` (HTML) | Magnitude: 19.04 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Calls & Signatures With Arguments (args: 41), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40)
- `template/en/default/attachment/list.html.tmpl` (HTML) | Magnitude: 29.02 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `Bugzilla.pm` (PERL) | Magnitude: 442.7 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 377), Structural Keywords (return/def/void/export) (structural_boundaries: 341), Branches & Conditionals (branch: 139), Imports & Includes (import: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `template/en/default/admin/classifications/edit.html.tmpl` (HTML) | Magnitude: 19.86 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 14), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `template/en/default/list/edit-multiple.html.tmpl` (HTML) | Magnitude: 69.66 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Variable Declarations (core_var_decl: 170), snake_case Names (design_snake_case: 169), Calls & Signatures With Arguments (args: 97)
- `template/en/default/admin/sudo.html.tmpl` (HTML) | Magnitude: 25.62 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Calls & Signatures With Arguments (args: 25), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25)
- `template/en/default/global/confirm-action.html.tmpl` (HTML) | Magnitude: 19.88 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Calls & Signatures With Arguments (args: 12), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `template/en/default/bug/field.html.tmpl` (HTML) | Magnitude: 372.96 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 255), Calls & Signatures With Arguments (args: 100), Variable Declarations (core_var_decl: 91), snake_case Names (design_snake_case: 91)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Bugzilla/DB/Schema.pm` (PERL) | Magnitude: 637.16 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1884), Variable Declarations (core_var_decl: 982), snake_case Names (design_snake_case: 545), UPPER_CASE Names (design_upper_case: 437)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `skins/standard/admin.css` (CSS) | Magnitude: 0.98 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Class / Struct Declarations (class_start: 102), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7), Immutability (const/readonly/final) (immutability_locks: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Bugzilla/User.pm` -> **Severity: 0.789** (Bridge: 0.0079 * Flux: 99.6616%)
- `Bugzilla/Group.pm` -> **Severity: 0.309** (Bridge: 0.0033 * Flux: 95.0439%)
- `Bugzilla/Bug.pm` -> **Severity: 0.297** (Bridge: 0.003 * Flux: 99.9992%)
- `Bugzilla/Product.pm` -> **Severity: 0.2** (Bridge: 0.0021 * Flux: 97.6776%)
- `Bugzilla/Search/Saved.pm` -> **Severity: 0.152** (Bridge: 0.0016 * Flux: 94.3608%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Bugzilla/Error.pm` -> **Severity: 14.216** (Embedded: 0.2132 * Error Risk: 66.6708%)
- `Bugzilla/Constants.pm` -> **Severity: 13.317** (Embedded: 0.256 * Error Risk: 52.0308%)
- `Bugzilla/Util.pm` -> **Severity: 13.189** (Embedded: 0.226 * Error Risk: 58.3641%)
- `Bugzilla/Hook.pm` -> **Severity: 8.005** (Embedded: 0.1577 * Error Risk: 50.7664%)
- `Bugzilla/RNG.pm` -> **Severity: 7.156** (Embedded: 0.1336 * Error Risk: 53.5697%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Bugzilla/Constants.pm` -> **Severity: 9254.2** (Blast Radius: 92.542 * Doc Risk: 100.0%)
- `Bugzilla/Error.pm` -> **Severity: 5899.4** (Blast Radius: 58.994 * Doc Risk: 100.0%)
- `Bugzilla/Util.pm` -> **Severity: 5174.1** (Blast Radius: 51.741 * Doc Risk: 100.0%)
- `Bugzilla/Hook.pm` -> **Severity: 3891.6** (Blast Radius: 38.916 * Doc Risk: 100.0%)
- `Bugzilla/WebService/Constants.pm` -> **Severity: 1809.8** (Blast Radius: 18.098 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 364 literal sites + 23 sites through wrappers = 387

- `error` (function, panics_and_aborts, primitive): 22 call sites in 1 files -- `contrib/bugzilla-submit/bugzilla-submit`
- `read_file` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `testserver.pl`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 14832 call pairs -- scoped 15.0%, unique 0.0%, ambiguous 2.7%, external 82.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 13948 | 14.9% | 0.0% | 2.7% | 82.4% |
| javascript | 620 | 17.6% | 0.0% | 4.0% | 78.4% |
| html | 136 | 2.2% | 2.2% | 0.0% | 95.6% |
| python | 113 | 23.0% | 0.0% | 0.0% | 77.0% |
| shell | 15 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 262 source files by call graph, 0 headers by include count, 405 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Bugzilla/Error.pm` | 86 | 352 | 430 |
| `Bugzilla/Util.pm` | 74 (+7 possible) | 198 | 133 |
| `Bugzilla/Install/Util.pm` | 15 (+27 possible) | 50 | 69 |
| `Bugzilla/Token.pm` | 15 | 26 | 25 |
| `Bugzilla/User.pm` | 15 (+15 possible) | 23 | 21 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| MySQLdb | 1 | 1 | 0 |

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
