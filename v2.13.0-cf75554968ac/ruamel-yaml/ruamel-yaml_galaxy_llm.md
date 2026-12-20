# ARCHITECTURAL_BRIEF: ruamel-yaml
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
- **Scope:** 41 analyzed artifact(s), 11963 LOC.
- **Load-bearing artifact:** `ruamel.yaml-0.19.1/error.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ruamel.yaml-0.19.1/constructor.py` -- pulls in 24 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ruamel.yaml-0.19.1/emitter.py` at magnitude 2686.58 (structural weight, not risk).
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
| Total Artifacts | 48 |
| Analyzed Artifacts (Scanned) | 41 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 11963 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6621 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7419 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 34 | 11963 | 82.9% |
| PLAINTEXT | 6 | 0 | 14.6% |
| MARKDOWN | 1 | 0 | 2.4% |

## 4.1 SOURCE ENCODINGS
All 41 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 34%, Data / Markup / Trivial 20%, Parameter Forwarders Files 17%, Large Core Modules (2) 15%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 34 | 82.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 17.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.9 | 54.3 | 65.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.3 | 81.4 | 86.5 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 47.6 | 37.5 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 45.8 | 80.0 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 65.0 | 12.8 | 8.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 88.1 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 51.4 | 7.1 | 2.9 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 50.0 | 43.1 | 50.0 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 202 | 24 | 18 | `ruamel.yaml-0.19.1/constructor.py` |
| cleanup | 45 | 6 | 3 | `ruamel.yaml-0.19.1/main.py` |
| guards | 834 | 26 | 82 | `ruamel.yaml-0.19.1/main.py` |
| danger | 2259 | 33 | 155 | `ruamel.yaml-0.19.1/main.py` |
| concurrency | 50 | 8 | 1 | `ruamel.yaml-0.19.1/constructor.py` |
| connectivity | 822 | 31 | 73 | `ruamel.yaml-0.19.1/scanner.py` |
| io | 90 | 11 | 6 | `ruamel.yaml-0.19.1/emitter.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `ruamel.yaml-0.19.1/setup.py` |
| time | 16 | 5 | 1 | `ruamel.yaml-0.19.1/util.py` |
| serialization | 1 | 1 | 0 | `ruamel.yaml-0.19.1/util.py` |
| regex | 6 | 4 | 0 | `ruamel.yaml-0.19.1/constructor.py` |
| events | 11 | 2 | 0 | `ruamel.yaml-0.19.1/serializer.py` |
| tests | 0 | 0 | 0 | - |
| docs | 115 | 18 | 4 | `ruamel.yaml-0.19.1/main.py` |
| debt | 92 | 18 | 6 | `ruamel.yaml-0.19.1/comments.py` |
| mutation | 6004 | 33 | 410 | `ruamel.yaml-0.19.1/scanner.py` |
| dead_code | 237 | 27 | 14 | `ruamel.yaml-0.19.1/comments.py` |
| credential | 0 | 0 | 0 | - |
| threat | 2 | 2 | 0 | `ruamel.yaml-0.19.1/emitter.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1515**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ruamel.yaml-0.19.1/emitter.py` (Hits: 26)
- `ruamel.yaml-0.19.1/setup.py` (Hits: 18)
- `ruamel.yaml-0.19.1/main.py` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **error.py** (`ruamel.yaml-0.19.1/error.py`) — 2 inbound connections
2. **representer.py** (`ruamel.yaml-0.19.1/representer.py`) — 2 inbound connections
3. **tokens.py** (`ruamel.yaml-0.19.1/tokens.py`) — 2 inbound connections
4. **comments.py** (`ruamel.yaml-0.19.1/comments.py`) — 1 inbound connections
5. **compat.py** (`ruamel.yaml-0.19.1/compat.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **constructor.py** (`ruamel.yaml-0.19.1/constructor.py`) — 24 outbound dependencies
2. **main.py** (`ruamel.yaml-0.19.1/main.py`) — 24 outbound dependencies
3. **representer.py** (`ruamel.yaml-0.19.1/representer.py`) — 17 outbound dependencies
4. **setup.py** (`ruamel.yaml-0.19.1/setup.py`) — 14 outbound dependencies
5. **comments.py** (`ruamel.yaml-0.19.1/comments.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `analyze_scalar` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/emitter.py`) -> Impact: **104.1** | LOC: 177
  * *Intent:* # Empty scalar is a special case. if not scalar: return ScalarAnalysis( scalar=scalar, empty=True, multiline=False, allow_flow_plain=False, allow_bloc...
- `construct_mapping` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/constructor.py`) -> Impact: **96.8** | LOC: 102
  * *Intent:* # RoundTrip
- `expect_node` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/emitter.py`) -> Impact: **94.7** | LOC: 81
  * *Intent:* # Node handlers.
- `scan_block_scalar` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/scanner.py`) -> Impact: **90.2** | LOC: 124
  * *Intent:* # See the specification for details. srp = self.reader.peek if style == '>': folded = True else: folded = False chunks: List[Any] = [] start_mark = se...
- `parse_node` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/parser.py`) -> Impact: **87.9** | LOC: 158
- `write_double_quoted` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/emitter.py`) -> Impact: **87.2** | LOC: 104
  * *Intent:* """ a newline, as written by self.write_indent(), might need to be escaped with a backslash as on reading this will produce a possibly unwanted space....
- `__init__` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/main.py`) -> Impact: **80.7** | LOC: 145
- `represent_mapping` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/representer.py`) -> Impact: **76.4** | LOC: 97
- `represent_scalar_float` **(Compute Cores)** (@ `ruamel.yaml-0.19.1/representer.py`) -> Impact: **69.4** | LOC: 72
  * *Intent:* """ this is way more complicated """
- `construct_yaml_int` **(Many-Argument Workhorses)** (@ `ruamel.yaml-0.19.1/constructor.py`) -> Impact: **67.3** | LOC: 98

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ruamel.yaml-0.19.1` | 35 | 17170.3 | 52.71% | 46.27% |
| `ruamel.yaml-0.19.1/clibz` | 2 | 27.3 | 0.0% | 0.0% |
| `ruamel.yaml-0.19.1/ruamel.yaml.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ruamel.yaml-0.19.1/scalarint.py` -> **100.0%** Exposure
- `ruamel.yaml-0.19.1/mergevalue.py` -> **99.9999%** Exposure
- `ruamel.yaml-0.19.1/scalarstring.py` -> **99.9999%** Exposure
- `ruamel.yaml-0.19.1/timestamp.py` -> **99.9999%** Exposure
- `ruamel.yaml-0.19.1/comments.py` -> **99.9993%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ruamel.yaml-0.19.1/comments.py` -> **100.0%** Exposure
- `ruamel.yaml-0.19.1/compat.py` -> **100.0%** Exposure
- `ruamel.yaml-0.19.1/composer.py` -> **100.0%** Exposure
- `ruamel.yaml-0.19.1/constructor.py` -> **100.0%** Exposure
- `ruamel.yaml-0.19.1/emitter.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ruamel.yaml-0.19.1/comments.py` -> **25** Orphaned Functions | **24** Duplicates
- `ruamel.yaml-0.19.1/scalarint.py` -> **6** Orphaned Functions | **5** Duplicates
- `ruamel.yaml-0.19.1/scalarfloat.py` -> **7** Orphaned Functions | **2** Duplicates
- `ruamel.yaml-0.19.1/scanner.py` -> **6** Orphaned Functions | **3** Duplicates
- `ruamel.yaml-0.19.1/mergevalue.py` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `232` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ruamel.yaml-0.19.1/emitter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.244)
- **Top Global Matches:** file_cluster_6: 10.244, file_cluster_4: 13.917, file_cluster_8: 16.987
- **Magnitude:** 2686.58 | **LOC:** 1803 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 33.227; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Complexity Load (formerly Cognitive Load) (83.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 49.3464% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze_scalar` **(Many-Argument Workhorses)** (Impact: 104.1)
    * *Intent:* # Empty scalar is a special case. if not scalar: return ScalarAnalysis( scalar=scalar, empty=True, m...
  * `expect_node` **(Many-Argument Workhorses)** (Impact: 94.7)
    * *Intent:* # Node handlers.
  * `write_double_quoted` **(Many-Argument Workhorses)** (Impact: 87.2)
    * *Intent:* """ a newline, as written by self.write_indent(), might need to be escaped with a backslash as on re...
  * `write_folded` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `write_single_quoted` **(Many-Argument Workhorses)** (Impact: 67.2)
    * *Intent:* # Scalar streams.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 406 instances
* *State Mutation (weighted view):* 1284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 405`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 107`, State Mutation `state_mutation: 472`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 77`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.227
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.compat, ruamel.yaml.error, ruamel.yaml.events, sys, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/scanner.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.667)
- **Top Global Matches:** file_cluster_7: 10.667, file_cluster_12: 11.109, file_cluster_5: 11.173
- **Magnitude:** 2547.0 | **LOC:** 2391 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 17.961; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%)
- **Documentation Coverage:** 48.927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scan_block_scalar` **(Many-Argument Workhorses)** (Impact: 90.2)
    * *Intent:* # See the specification for details. srp = self.reader.peek if style == '>': folded = True else: fol...
  * `scan_plain` **(Compute Cores)** (Impact: 49.7)
    * *Intent:* # See the specification for details. # We add an additional restriction for the flow context: # plai...
  * `fetch_more_tokens` **(Compute Cores)** (Impact: 47.8)
    * *Intent:* # Eat whitespaces and comments until we reach the next token. comment = self.scan_to_next_token() if...
  * `scan_flow_scalar_non_spaces` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* # See the specification for details. chunks: List[Any] = [] srp = self.reader.peek srf = self.reader...
  * `assign_eol` **(Defensive Guards)** (Impact: 32.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 410 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 197`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 529`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, inspect, ruamel.yaml.compat, ruamel.yaml.docinfo, ruamel.yaml.error, ruamel.yaml.tokens, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/constructor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 14.481)
- **Top Global Matches:** file_cluster_4: 14.481, file_cluster_6: 14.67, file_cluster_5: 15.281
- **Magnitude:** 1921.38 | **LOC:** 1725 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 32.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.8%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_mapping` **(Many-Argument Workhorses)** (Impact: 96.8)
    * *Intent:* # RoundTrip
  * `construct_yaml_int` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `construct_scalar` **(Defensive Guards)** (Impact: 51.4)
  * `construct_setting` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `construct_yaml_object` **(Many-Argument Workhorses)** (Impact: 48.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 265 instances
* *State Mutation (weighted view):* 845
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 222`, State Mutation `state_mutation: 315`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 80`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 32.082
  * `Betweenness (structural):` 0.005128 | `Closeness (structural):` 0.033333
  * `Imports (Out-Degree: 2):` __future__, base64, binascii, collections.abc, dataclasses, datetime, ruamel.yaml.anchor, ruamel.yaml.comments...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/representer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 14.108)
- **Top Global Matches:** file_cluster_7: 14.108, file_cluster_14: 14.154, file_cluster_5: 14.27
- **Magnitude:** 1683.44 | **LOC:** 1140 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 53.837; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.7%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 47.7612% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `represent_mapping` **(Many-Argument Workhorses)** (Impact: 76.4)
  * `represent_scalar_float` **(Compute Cores)** (Impact: 69.4)
    * *Intent:* """ this is way more complicated """
  * `represent_omap` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `represent_sequence` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `represent_object` **(Defensive Guards)** (Impact: 44.8)
    * *Intent:* # We use __reduce__ API to save the data. data.__reduce__ returns # a tuple of length 2-5: # (functi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 287 instances
* *State Mutation (weighted view):* 906
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 153`, State Mutation `state_mutation: 332`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.837
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.066667
  * `Imports (Out-Degree: 0):` __future__, base64, collections, copyreg, datetime, ruamel.yaml.anchor, ruamel.yaml.comments, ruamel.yaml.compat...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/comments.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.064)
- **Top Global Matches:** file_cluster_14: 9.064, file_cluster_7: 11.245, file_cluster_5: 11.296
- **Magnitude:** 1389.56 | **LOC:** 1209 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 31.596; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (94.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 43.4978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yaml_set_comment_before_after_key` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `__contains__` **(Compute Cores)** (Impact: 27.0)
    * *Intent:* # test if a substring is in any of the attached comments if self.comment: if self.comment[0] and x i...
  * `insert` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* """insert key value into given position, as defined by source YAML attach comment if provided """
  * `dump_comments` **(Defensive Guards)** (Impact: 25.5)
    * *Intent:* """ recursively dump comments, all but the toplevel preceded by the path in dotted form x.0.a """
  * `_yaml_get_column` **(Stateful Encapsulated Methods)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 569
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 275`, State Mutation `state_mutation: 221`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 73`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.596
  * `Betweenness (structural):` 0.003846 | `Closeness (structural):` 0.0375
  * `Imports (Out-Degree: 2):` .error, .tokens, __future__, collections.abc, copy, ruamel.yaml.anchor, ruamel.yaml.compat, ruamel.yaml.error...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.28)
- **Top Global Matches:** file_cluster_14: 10.28, file_cluster_5: 10.677, file_cluster_7: 11.902
- **Magnitude:** 1210.54 | **LOC:** 1519 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 25.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.7%)
- **Documentation Coverage:** 34.8168% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 80.7)
  * `Xdump_all` **(Many-Argument Workhorses)** (Impact: 33.7)
    * *Intent:* """ Serialize a sequence of Python objects into a YAML stream. """
  * `add_implicit_resolver` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* # Loader/Dumper are no longer composites, to get to the associated # Resolver()/Representer(), etc.,...
  * `add_path_resolver` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* # this code currently not tested
  * `add_multi_constructor` **(Defensive Guards)** (Impact: 23.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 463
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 280`, State Mutation `state_mutation: 197`, Commented-Out Code `dead_code: 20`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 80`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.594
  * `Betweenness (structural):` 0.000641 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 1):` __future__, _ruamel_yaml, glob, importlib, inspect, os, pathlib, ruamel.yaml...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.725)
- **Top Global Matches:** file_cluster_4: 9.725, file_cluster_12: 11.629, file_cluster_7: 12.717
- **Magnitude:** 1006.28 | **LOC:** 919 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 32.5843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `literal_eval` **(Defensive Guards)** (Impact: 44.5)
    * *Intent:* """ Safely evaluate an expression node or a string containing a Python expression. The string or nod...
  * `_convert` **(Defensive Guards)** (Impact: 39.3)
  * `check` **(Compute Cores)** (Impact: 32.1)
    * *Intent:* # https://github.com/pypa/setuptools/issues/2355#issuecomment-685159580 InstallationError = Exceptio...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.6)
  * `_package_data` **(Stateful Encapsulated Methods)** (Impact: 22.1)
    * *Intent:* # parses python ( "= dict( )" ) or ( "= {" )
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 166 instances
* *State Mutation (weighted view):* 526
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 194`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 41`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` _ast, ast, datetime, os, pip, platform, setuptools, setuptools.command...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.987)
- **Top Global Matches:** file_cluster_7: 8.987, file_cluster_5: 9.372, file_cluster_12: 9.926
- **Magnitude:** 939.48 | **LOC:** 863 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 17.961; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_node` **(Many-Argument Workhorses)** (Impact: 87.9)
  * `process_directives` **(Compute Cores)** (Impact: 23.4)
  * `distribute_comment` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* # ToDo, look at indentation of the comment to determine attachment if comment is None: return None i...
  * `parse_flow_mapping_key` **(Compute Cores)** (Impact: 20.9)
  * `parse_block_mapping_value` **(Compute Cores)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 164 instances
* *State Mutation (weighted view):* 541
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 213`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, ruamel.yaml.comments, ruamel.yaml.compat, ruamel.yaml.error, ruamel.yaml.events, ruamel.yaml.scanner, ruamel.yaml.tag, ruamel.yaml.tokens...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/resolver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 15.782)
- **Top Global Matches:** file_cluster_6: 15.782, file_cluster_14: 15.823, file_cluster_4: 15.939
- **Magnitude:** 456.34 | **LOC:** 393 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.6%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_path_resolver` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* # @classmethod # def add_implicit_resolver(cls, tag, regexp, first): # Note: `add_path_resolver` is ...
  * `check_resolver_prefix` **(Defensive Guards)** (Impact: 43.5)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `descend_resolver` **(Compute Cores)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 63`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, re, ruamel.yaml.compat, ruamel.yaml.error, ruamel.yaml.nodes, ruamel.yaml.tag, ruamel.yaml.util, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/tokens.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.517)
- **Top Global Matches:** file_cluster_14: 8.517, file_cluster_7: 10.19, file_cluster_5: 12.166
- **Magnitude:** 359.78 | **LOC:** 385 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 46.654; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.7%)
- **Documentation Coverage:** 40.4255% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `move_old_comment` **(Defensive Guards)** (Impact: 29.6)
    * *Intent:* """move a comment from this token to target (normally next token) used to combine e.g. comments befo...
  * `move_new_comment` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* """move a comment from this token to target (normally next token) used to combine e.g. comments befo...
  * `add_comment_eol` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `__repr__` **(Type Conversions)** (Impact: 8.0)
    * *Intent:* # attributes = [key for key in self.__slots__ if not key.endswith('_mark') and # hasattr('self', key...
  * `add_comment_pre` **(Stateful Encapsulated Methods)** (Impact: 7.3)
    * *Intent:* # new style
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 71`, State Mutation `state_mutation: 94`, Commented-Out Code `dead_code: 6`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.654
  * `Betweenness (structural):` 0.000641 | `Closeness (structural):` 0.056818
  * `Imports (Out-Degree: 1):` .error, __future__, ruamel.yaml.compat, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 15.099)
- **Top Global Matches:** file_cluster_14: 15.099, file_cluster_4: 15.1, file_cluster_7: 15.318
- **Magnitude:** 345.92 | **LOC:** 265 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 17.961; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 40.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_timestamp` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `load_yaml_guess_indent` **(Compute Cores)** (Impact: 37.6)
    * *Intent:* # originally as comment # https://github.com/pre-commit/pre-commit/pull/211#issuecomment-186466605 #...
  * `_walk_section` **(Stateful Encapsulated Methods)** (Impact: 18.8)
  * `configobj_walker` **(Defensive Guards)** (Impact: 10.7)
    * *Intent:* """ walks over a ConfigObj (INI file with comments) generating corresponding YAML output (including ...
  * `leading_spaces` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* # load a YAML document, guess the indentation, if you use TABs you are on your own
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 68`, Commented-Out Code `dead_code: 9`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .compat, .main, __future__, configobj, datetime, functools, re, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/reader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.526)
- **Top Global Matches:** file_cluster_5: 8.526, file_cluster_7: 9.022, file_cluster_14: 10.074
- **Magnitude:** 338.0 | **LOC:** 278 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 33.227; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.6%), Guard Balance (formerly Safety Score) (90.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Defensive Guards)** (Impact: 18.8)
  * `forward_1_1` **(Compute Cores)** (Impact: 12.9)
  * `forward` **(Compute Cores)** (Impact: 12.8)
  * `determine_encoding` **(Defensive Guards)** (Impact: 12.0)
  * `stream` **(Stateful Encapsulated Methods)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 78`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.227
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, codecs, ruamel.yaml.error, ruamel.yaml.util, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/error.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.084)
- **Top Global Matches:** file_cluster_14: 9.084, file_cluster_7: 9.653, file_cluster_5: 9.673
- **Magnitude:** 294.78 | **LOC:** 329 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 71.045; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.3%), Guard Balance (formerly Safety Score) (89.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_snippet` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `__str__` **(Type Conversions)** (Impact: 15.4)
  * `__str__` **(Type Conversions)** (Impact: 15.4)
  * `__str__` **(Type Conversions)** (Impact: 15.2)
    * *Intent:* # warn is ignored
  * `__eq__` **(Compute Cores)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 6`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.045
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.069231
  * `Imports (Out-Degree: 0):` __future__, textwrap, typing, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/events.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.109)
- **Top Global Matches:** file_cluster_14: 8.109, file_cluster_7: 9.284, file_cluster_5: 10.354
- **Magnitude:** 270.8 | **LOC:** 267 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__repr__` **(Defensive Guards)** (Impact: 18.5)
  * `compact_repr` **(Compute Cores)** (Impact: 7.8)
  * `compact_repr` **(Compute Cores)** (Impact: 5.9)
  * `compact_repr` **(Compute Cores)** (Impact: 5.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 70`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.tag, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/composer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.15)
- **Top Global Matches:** file_cluster_7: 8.15, file_cluster_14: 8.874, file_cluster_5: 9.652
- **Magnitude:** 242.46 | **LOC:** 247 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose_node` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `compose_sequence_node` **(Defensive Guards)** (Impact: 15.5)
  * `compose_mapping_node` **(Defensive Guards)** (Impact: 13.8)
  * `check_end_doc_comment` **(Defensive Guards)** (Impact: 8.5)
  * `compose_scalar_node` **(Defensive Guards)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 50`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.compat, ruamel.yaml.error, ruamel.yaml.events, ruamel.yaml.nodes, typing, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/serializer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 13.531)
- **Top Global Matches:** file_cluster_7: 13.531, file_cluster_5: 13.655, file_cluster_14: 13.684
- **Magnitude:** 242.46 | **LOC:** 234 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize_node` **(Many-Argument Workhorses)** (Impact: 44.4)
  * `anchor_node` **(Defensive Guards)** (Impact: 16.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `serialize` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* # def __del__(self): # self.close()
  * `open` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.compat, ruamel.yaml.error, ruamel.yaml.events, ruamel.yaml.nodes, ruamel.yaml.util, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.601)
- **Top Global Matches:** file_cluster_14: 8.601, file_cluster_7: 10.428, file_cluster_5: 10.607
- **Magnitude:** 232.76 | **LOC:** 237 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 25.594; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.7%)
- **Documentation Coverage:** 43.9394% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__setitem__` **(Defensive Guards)** (Impact: 19.1)
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `insert` **(Compute Cores)** (Impact: 11.8)
  * `check_namespace_char` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* # char checkers following production rules
  * `dbg` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* # used from yaml util when testing
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.594
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, abc, collections, collections.abc, io, ordereddict, os, ruamel.yaml...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/scalarfloat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.384)
- **Top Global Matches:** file_cluster_14: 7.384, file_cluster_7: 11.459, file_cluster_5: 14.289
- **Magnitude:** 142.72 | **LOC:** 106 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (97.9%), Complexity Load (formerly Cognitive Load) (91.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yaml_anchor` **(Defensive Guards)** (Impact: 7.2)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 5.1)
  * `__iadd__` **(Type Conversions)** (Impact: 3.8)
  * `__ifloordiv__` **(Type Conversions)** (Impact: 3.8)
  * `__imul__` **(Type Conversions)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 46`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.anchor, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/scalarint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.723)
- **Top Global Matches:** file_cluster_14: 7.723, file_cluster_7: 13.397, file_cluster_5: 16.29
- **Magnitude:** 129.6 | **LOC:** 125 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (99.3%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yaml_anchor` **(Defensive Guards)** (Impact: 7.2)
  * `__new__` **(Compute Cores)** (Impact: 4.5)
  * `__iadd__` **(Parameter Forwarders)** (Impact: 3.8)
  * `__ifloordiv__` **(Parameter Forwarders)** (Impact: 3.8)
  * `__imul__` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.anchor, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/scalarstring.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.662)
- **Top Global Matches:** file_cluster_14: 7.662, file_cluster_7: 9.28, file_cluster_5: 12.22
- **Magnitude:** 106.78 | **LOC:** 143 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.7%), Guard Balance (formerly Safety Score) (84.3%)
- **Documentation Coverage:** 46.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `walk_tree` **(Defensive Guards)** (Impact: 26.1)
    * *Intent:* """ the routine here walks over a simple yaml tree (recursing in dict values and list items) and con...
  * `yaml_anchor` **(Defensive Guards)** (Impact: 7.2)
  * `__new__` **(Parameter Forwarders)** (Impact: 4.3)
  * `anchor` **(Defensive Guards)** (Impact: 3.0)
  * `replace` **(Parameter Forwarders)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, collections.abc, ruamel.yaml.anchor, ruamel.yaml.compat, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/nodes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.448)
- **Top Global Matches:** file_cluster_14: 7.448, file_cluster_7: 10.367, file_cluster_5: 11.824
- **Magnitude:** 104.3 | **LOC:** 150 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.8%), Complexity Load (formerly Cognitive Load) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump` **(Defensive Guards)** (Impact: 16.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.5)
  * `tag` **(Defensive Guards)** (Impact: 3.7)
  * `__repr__` **(Compute Cores)** (Impact: 3.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 24`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, ruamel.yaml.tag, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/tag.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_5: 7.645, file_cluster_7: 8.808, file_cluster_12: 9.641
- **Magnitude:** 92.68 | **LOC:** 127 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 33.227; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 43.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `trval` **(Stateful Encapsulated Methods)** (Impact: 10.1)
  * `uri_decoded_suffix` **(Stateful Encapsulated Methods)** (Impact: 8.1)
  * `__eq__` **(Type Conversions)** (Impact: 3.7)
    * *Intent:* # other should not be a string, but the serializer sometimes provides these if isinstance(other, str...
  * `startswith` **(Parameter Forwarders)** (Impact: 3.7)
  * `check_handle` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.227
  * `Betweenness (structural):` 0.000641 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 1):` __future__, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/timestamp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.622)
- **Top Global Matches:** file_cluster_14: 7.622, file_cluster_7: 11.488, file_cluster_5: 12.989
- **Magnitude:** 81.78 | **LOC:** 64 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 17.961; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (96.9%), Guard Balance (formerly Safety Score) (93.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replace` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `__str__` **(Parameter Forwarders)** (Impact: 2.9)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
  * `__new__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__deepcopy__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.961
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, copy, datetime, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruamel.yaml-0.19.1/docinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.54)
- **Top Global Matches:** file_cluster_5: 6.54, file_cluster_12: 8.747, file_cluster_7: 9.41
- **Magnitude:** 78.88 | **LOC:** 131 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 46.203; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `version` **(Defensive Guards)** (Impact: 7.8)
  * `__lt__` **(Compute Cores)** (Impact: 5.5)
  * `__le__` **(Compute Cores)** (Impact: 5.5)
  * `__gt__` **(Compute Cores)** (Impact: 5.5)
  * `__ge__` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.033333
  * `Imports (Out-Degree: 0):` __future__, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruamel.yaml-0.19.1/cyaml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.563)
- **Top Global Matches:** file_cluster_14: 9.563, file_cluster_5: 10.855, file_cluster_7: 11.522
- **Magnitude:** 57.2 | **LOC:** 205 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 33.227; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.9%), Guard Balance (formerly Safety Score) (83.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.7)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.227
  * `Betweenness (structural):` 0.003846 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 2):` __future__, _ruamel_yaml, _ruamel_yaml_clibz, ruamel.yaml.compat, ruamel.yaml.constructor, ruamel.yaml.representer, ruamel.yaml.resolver, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `ruamel.yaml-0.19.1/util.py` (PYTHON) | Magnitude: 345.92 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), State Mutation (state_mutation: 68), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 59)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `ruamel.yaml-0.19.1/constructor.py` (PYTHON) | Magnitude: 1921.38 | Delta: **0.189** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1375), Branches & Conditionals (branch: 347), State Mutation (state_mutation: 315), Variable Declarations (core_var_decl: 288)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ruamel.yaml-0.19.1/resolver.py` (PYTHON) | Magnitude: 456.34 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), Branches & Conditionals (branch: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 70), State Mutation (state_mutation: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `ruamel.yaml-0.19.1/representer.py` (PYTHON) | Magnitude: 1683.44 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 834), State Mutation (state_mutation: 332), Variable Declarations (core_var_decl: 275), snake_case Names (design_snake_case: 259)
- `ruamel.yaml-0.19.1/serializer.py` (PYTHON) | Magnitude: 242.46 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), State Mutation (state_mutation: 47), Variable Declarations (core_var_decl: 39), Branches & Conditionals (branch: 38)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `ruamel.yaml-0.19.1/constructor.py` -> **Severity: 0.513** (Bridge: 0.0051 * Flux: 100.0%)
- `ruamel.yaml-0.19.1/comments.py` -> **Severity: 0.385** (Bridge: 0.0038 * Flux: 100.0%)
- `ruamel.yaml-0.19.1/cyaml.py` -> **Severity: 0.35** (Bridge: 0.0038 * Flux: 90.9363%)
- `ruamel.yaml-0.19.1/main.py` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 100.0%)
- `ruamel.yaml-0.19.1/tag.py` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ruamel.yaml-0.19.1/error.py` -> **Severity: 6.226** (Embedded: 0.0692 * Error Risk: 89.9255%)
- `ruamel.yaml-0.19.1/representer.py` -> **Severity: 6.182** (Embedded: 0.0667 * Error Risk: 92.7299%)
- `ruamel.yaml-0.19.1/tokens.py` -> **Severity: 5.233** (Embedded: 0.0568 * Error Risk: 92.0961%)
- `ruamel.yaml-0.19.1/comments.py` -> **Severity: 3.535** (Embedded: 0.0375 * Error Risk: 94.2771%)
- `ruamel.yaml-0.19.1/mergevalue.py` -> **Severity: 3.074** (Embedded: 0.0375 * Error Risk: 81.9695%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ruamel.yaml-0.19.1/error.py` -> **Severity: 3552.25** (Blast Radius: 71.045 * Doc Risk: 50.0%)
- `ruamel.yaml-0.19.1/representer.py` -> **Severity: 2571.32** (Blast Radius: 53.837 * Doc Risk: 47.7612%)
- `ruamel.yaml-0.19.1/docinfo.py` -> **Severity: 2310.15** (Blast Radius: 46.203 * Doc Risk: 50.0%)
- `ruamel.yaml-0.19.1/tokens.py` -> **Severity: 1886.011** (Blast Radius: 46.654 * Doc Risk: 40.4255%)
- `ruamel.yaml-0.19.1/cyaml.py` -> **Severity: 1661.35** (Blast Radius: 33.227 * Doc Risk: 50.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2860 call pairs -- scoped 36.2%, unique 0.0%, ambiguous 26.6%, external 37.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2860 | 36.2% | 0.0% | 26.6% | 37.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 31 source files by call graph, 0 headers by include count, 10 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `ruamel.yaml-0.19.1/comments.py` | 10 | 65 | 122 |
| `ruamel.yaml-0.19.1/tag.py` | 8 | 21 | 39 |
| `ruamel.yaml-0.19.1/setup.py` | 7 | 13 | 32 |
| `ruamel.yaml-0.19.1/anchor.py` | 6 | 6 | 0 |
| `ruamel.yaml-0.19.1/compat.py` | 5 | 5 | 6 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| ruamel | 24 | 101 | 0 |
| _ruamel_yaml | 2 | 2 | 0 |
| setuptools | 2 | 4 | 0 |
| _ast | 1 | 1 | 0 |
| _ruamel_yaml_clibz | 1 | 1 | 0 |
| configobj | 1 | 1 | 0 |
| ordereddict | 1 | 1 | 0 |
| pip | 1 | 1 | 0 |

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
