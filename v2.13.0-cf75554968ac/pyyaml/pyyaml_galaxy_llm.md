# ARCHITECTURAL_BRIEF: pyyaml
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
- **Scope:** 58 analyzed artifact(s), 8765 LOC.
- **Load-bearing artifact:** `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` -- 22 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyyaml-6.0.3/setup.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyyaml-6.0.3/yaml/_yaml.pyx` at magnitude 1935.98 (structural weight, not risk).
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
| Total Artifacts | 638 |
| Analyzed Artifacts (Scanned) | 58 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 580 |
| Total LOC | 8765 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 9.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4236 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.445 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0176 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 49 | 8494 | 84.5% |
| PLAINTEXT | 5 | 0 | 8.6% |
| MAKEFILE | 1 | 36 | 1.7% |
| MARKDOWN | 1 | 0 | 1.7% |
| YAML | 1 | 227 | 1.7% |
| C | 1 | 8 | 1.7% |

## 4.1 SOURCE ENCODINGS
All 58 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 24%, Parameter Forwarders Files 22%, Data / Markup / Trivial 14%, Large Core Modules (3) 14%, Declarative / Non-Code 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 52 | 89.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 10.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 580*

**Composition by Extension & Reason:**
- `.data`: 202x Excluded (Unsupported Extension: '.data')
- `no_extension`: 82x Excluded (Unsupported Extension: '.loader-error'), 16x Excluded (Unsupported Extension: '.emitter-error'), 6x Excluded (Unsupported Extension: '.dumper-error')
- `.canonical`: 91x Excluded (Unsupported Extension: '.canonical')
- `.code`: 55x Excluded (Unsupported Extension: '.code')
- `.structure`: 28x Excluded (Unsupported Extension: '.structure')
- `.tokens`: 28x Excluded (Unsupported Extension: '.tokens')
- `.error`: 13x Excluded (Unsupported Extension: '.error')
- `.detect`: 9x Excluded (Unsupported Extension: '.detect')
- `.skip-ext`: 7x Excluded (Unsupported Extension: '.skip-ext')
- `.empty`: 7x Excluded (Unsupported Extension: '.empty')
- `.events`: 6x Excluded (Unsupported Extension: '.events')
- `.recursive`: 5x Excluded (Unsupported Extension: '.recursive')
- `.unicode`: 3x Excluded (Unsupported Extension: '.unicode')
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.2 | 39.9 | 34.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.9 | 63.6 | 67.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 88.9 | 39.9 | 42.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.2 | 4.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 81.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 101 | 19 | 7 | `pyyaml-6.0.3/lib/yaml/constructor.py` |
| cleanup | 114 | 25 | 5 | `pyyaml-6.0.3/tests/legacy_tests/test_structure.py` |
| guards | 367 | 34 | 18 | `pyyaml-6.0.3/lib/yaml/constructor.py` |
| danger | 385 | 40 | 16 | `pyyaml-6.0.3/yaml/_yaml.pyx` |
| concurrency | 23 | 4 | 0 | `pyyaml-6.0.3/examples/pygments-lexer/yaml.py` |
| connectivity | 646 | 44 | 31 | `pyyaml-6.0.3/lib/yaml/scanner.py` |
| io | 195 | 24 | 8 | `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 3 | 0 | `pyyaml-6.0.3/lib/yaml/constructor.py` |
| serialization | 71 | 15 | 3 | `pyyaml-6.0.3/tests/legacy_tests/test_yaml_ext.py` |
| regex | 14 | 3 | 0 | `pyyaml-6.0.3/lib/yaml/resolver.py` |
| events | 25 | 7 | 1 | `pyyaml-6.0.3/lib/yaml/serializer.py` |
| tests | 106 | 21 | 6 | `pyyaml-6.0.3/tests/legacy_tests/test_yaml_ext.py` |
| docs | 45 | 5 | 0 | `pyyaml-6.0.3/lib/yaml/__init__.py` |
| debt | 166 | 28 | 6 | `pyyaml-6.0.3/tests/legacy_tests/test_structure.py` |
| mutation | 4594 | 48 | 158 | `pyyaml-6.0.3/yaml/_yaml.pyx` |
| dead_code | 86 | 14 | 5 | `pyyaml-6.0.3/yaml/_yaml.pyx` |
| credential | 0 | 0 | 0 | - |
| threat | 2 | 2 | 0 | `pyyaml-6.0.3/lib/yaml/emitter.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.55**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` (Hits: 47)
- `pyyaml-6.0.3/tests/legacy_tests/test_yaml_ext.py` (Hits: 29)
- `pyyaml-6.0.3/lib/yaml/emitter.py` (Hits: 19)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **test_appliance.py** (`pyyaml-6.0.3/tests/legacy_tests/test_appliance.py`) — 22 inbound connections
2. **error.py** (`pyyaml-6.0.3/lib/yaml/error.py`) — 10 inbound connections
3. **constructor.py** (`pyyaml-6.0.3/lib/yaml/constructor.py`) — 7 inbound connections
4. **nodes.py** (`pyyaml-6.0.3/lib/yaml/nodes.py`) — 6 inbound connections
5. **events.py** (`pyyaml-6.0.3/lib/yaml/events.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **setup.py** (`pyyaml-6.0.3/setup.py`) — 19 outbound dependencies
2. **test_yaml.py** (`pyyaml-6.0.3/tests/legacy_tests/test_yaml.py`) — 17 outbound dependencies
3. **test_yaml_ext.py** (`pyyaml-6.0.3/tests/legacy_tests/test_yaml_ext.py`) — 14 outbound dependencies
4. **constructor.py** (`pyyaml-6.0.3/lib/yaml/constructor.py`) — 9 outbound dependencies
5. **__init__.py** (`pyyaml-6.0.3/lib/yaml/__init__.py`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_object_to_event` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/yaml/_yaml.pyx`) -> Impact: **145.1** | LOC: 182
- `_serialize_node` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/yaml/_yaml.pyx`) -> Impact: **109.3** | LOC: 128
- `analyze_scalar` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/emitter.py`) -> Impact: **92.8** | LOC: 159
  * *Intent:* # Empty scalar is a special case. if not scalar: return ScalarAnalysis(scalar=scalar, empty=True, multiline=False, allow_flow_plain=False, allow_block...
- `_event_to_object` **(Compute Cores)** (@ `pyyaml-6.0.3/yaml/_yaml.pyx`) -> Impact: **77.1** | LOC: 122
- `parse_node` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/parser.py`) -> Impact: **71.0** | LOC: 100
- `_token_to_object` **(Compute Cores)** (@ `pyyaml-6.0.3/yaml/_yaml.pyx`) -> Impact: **63.5** | LOC: 93
- `write_single_quoted` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/emitter.py`) -> Impact: **60.6** | LOC: 53
  * *Intent:* # Scalar streams.
- `write_double_quoted` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/emitter.py`) -> Impact: **54.6** | LOC: 53
- `write_plain` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/emitter.py`) -> Impact: **52.9** | LOC: 58
- `add_path_resolver` **(Many-Argument Workhorses)** (@ `pyyaml-6.0.3/lib/yaml/resolver.py`) -> Impact: **49.6** | LOC: 52
  * *Intent:* # Note: `add_path_resolver` is experimental. The API could be changed. # `new_path` is a pattern that is matched against the path from the # root to t...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyyaml-6.0.3/lib/yaml` | 17 | 6936.42 | 59.6% | 30.9% |
| `pyyaml-6.0.3/tests/legacy_tests` | 24 | 2677.22 | 28.65% | 0.0% |
| `pyyaml-6.0.3/yaml` | 4 | 1980.46 | 23.25% | 2.79% |
| `pyyaml-6.0.3/examples/pygments-lexer` | 2 | 308.46 | 19.84% | 0.0% |
| `pyyaml-6.0.3` | 5 | 297.86 | 10.13% | 34.85% |
| `pyyaml-6.0.3/examples/yaml-highlight` | 1 | 197.28 | 77.4% | 0.0% |
| `pyyaml-6.0.3/packaging` | 1 | 39.02 | 94.68% | 0.0% |
| `pyyaml-6.0.3/lib/_yaml` | 1 | 20.36 | 17.36% | 18.24% |
| `pyyaml-6.0.3/lib/PyYAML.egg-info` | 3 | 14.78 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyyaml-6.0.3/lib/yaml/__init__.py` -> **99.9998%** Exposure
- `pyyaml-6.0.3/Makefile` -> **99.9925%** Exposure
- `pyyaml-6.0.3/lib/yaml/loader.py` -> **99.9447%** Exposure
- `pyyaml-6.0.3/lib/yaml/tokens.py` -> **99.9083%** Exposure
- `pyyaml-6.0.3/lib/yaml/dumper.py` -> **99.9027%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyyaml-6.0.3/lib/yaml/composer.py` -> **100.0%** Exposure
- `pyyaml-6.0.3/lib/yaml/constructor.py` -> **100.0%** Exposure
- `pyyaml-6.0.3/lib/yaml/emitter.py` -> **100.0%** Exposure
- `pyyaml-6.0.3/lib/yaml/error.py` -> **100.0%** Exposure
- `pyyaml-6.0.3/lib/yaml/events.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyyaml-6.0.3/lib/yaml/__init__.py` -> **20** Orphaned Functions | **0** Duplicates
- `pyyaml-6.0.3/tests/legacy_tests/test_constructor.py` -> **0** Orphaned Functions | **9** Duplicates
- `pyyaml-6.0.3/tests/legacy_tests/conftest.py` -> **5** Orphaned Functions | **2** Duplicates
- `pyyaml-6.0.3/Makefile` -> **6** Orphaned Functions | **0** Duplicates
- `pyyaml-6.0.3/setup.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `178` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyyaml-6.0.3/yaml/_yaml.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.549)
- **Top Global Matches:** file_cluster_4: 5.549, file_cluster_6: 9.512, file_cluster_15: 11.945
- **Magnitude:** 1935.98 | **LOC:** 1398 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 16.28; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.0%), Guard Balance (formerly Safety Score) (87.3%), Connectivity (formerly Api Exposure) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_object_to_event` **(Many-Argument Workhorses)** (Impact: 145.1)
  * `_serialize_node` **(Many-Argument Workhorses)** (Impact: 109.3)
  * `_event_to_object` **(Compute Cores)** (Impact: 77.1)
  * `_token_to_object` **(Compute Cores)** (Impact: 63.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 352 instances
* *State Mutation (weighted view):* 1134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 311`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 430`, Commented-Out Code `dead_code: 23`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.28
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.053728
  * `Imports (Out-Degree: 0):` yaml
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/emitter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.573)
- **Top Global Matches:** file_cluster_6: 5.573, file_cluster_4: 11.705, file_cluster_8: 13.348
- **Magnitude:** 1927.56 | **LOC:** 1138 | **CtrlFlow:** 42.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 12.735; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.4%), Complexity Load (formerly Cognitive Load) (84.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze_scalar` **(Many-Argument Workhorses)** (Impact: 92.8)
    * *Intent:* # Empty scalar is a special case. if not scalar: return ScalarAnalysis(scalar=scalar, empty=True, mu...
  * `write_single_quoted` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* # Scalar streams.
  * `write_double_quoted` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `write_plain` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `write_folded` **(Compute Cores)** (Impact: 49.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 310 instances
* *State Mutation (weighted view):* 992
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 372`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 62`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.735
  * `Betweenness (structural):` 0.000235 | `Closeness (structural):` 0.035088
  * `Imports (Out-Degree: 2):` .error, .events
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/scanner.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.422)
- **Top Global Matches:** file_cluster_12: 7.422, file_cluster_4: 7.552, file_cluster_15: 8.828
- **Magnitude:** 1406.26 | **LOC:** 1436 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 15.126; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 99.2958% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch_more_tokens` **(Compute Cores)** (Impact: 46.3)
    * *Intent:* # Eat whitespaces and comments until we reach the next token. self.scan_to_next_token() # Remove obs...
  * `scan_flow_scalar_non_spaces` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* # See the specification for details. chunks = [] while True: length = 0 while self.peek(length) not ...
  * `scan_block_scalar` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* # See the specification for details. if style == '>': folded = True else: folded = False chunks = []...
  * `scan_plain_spaces` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* # See the specification for details. # The specification is really confusing about tabs in plain sca...
  * `scan_plain` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* # See the specification for details. # We add an additional restriction for the flow context: # plai...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 706
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 288`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 74`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.126
  * `Betweenness (structural):` 0.000209 | `Closeness (structural):` 0.062657
  * `Imports (Out-Degree: 2):` .error, .tokens
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/constructor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.666)
- **Top Global Matches:** file_cluster_12: 6.666, file_cluster_7: 8.465, file_cluster_5: 9.641
- **Magnitude:** 842.5 | **LOC:** 749 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 33.359; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.7%)
- **Documentation Coverage:** 98.2143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_object` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `set_python_instance_state` **(Defensive Guards)** (Impact: 27.7)
  * `make_python_instance` **(Defensive Guards)** (Impact: 23.4)
  * `flatten_mapping` **(Defensive Guards)** (Impact: 22.5)
  * `construct_yaml_int` **(Type Conversions)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 403
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 159`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.359
  * `Betweenness (structural):` 0.006772 | `Closeness (structural):` 0.149708
  * `Imports (Out-Degree: 2):` .error, .nodes, base64, binascii, collections.abc, datetime, re, sys...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.635)
- **Top Global Matches:** file_cluster_12: 6.635, file_cluster_15: 7.994, file_cluster_4: 8.094
- **Magnitude:** 729.04 | **LOC:** 590 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 14.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_node` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `process_directives` **(Compute Cores)** (Impact: 17.1)
  * `parse_flow_mapping_key` **(Compute Cores)** (Impact: 16.9)
  * `parse_flow_sequence_entry` **(Compute Cores)** (Impact: 13.4)
  * `check_event` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* # Check the type of the next event. if self.current_event is None: if self.state: self.current_event...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 453
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 187`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.755
  * `Betweenness (structural):` 0.005712 | `Closeness (structural):` 0.071053
  * `Imports (Out-Degree: 4):` .error, .events, .scanner, .tokens
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/representer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_12: 7.347, file_cluster_7: 8.552, file_cluster_5: 9.878
- **Magnitude:** 518.66 | **LOC:** 390 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 14.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `represent_object` **(Defensive Guards)** (Impact: 44.6)
    * *Intent:* # We use __reduce__ API to save the data. data.__reduce__ returns # a tuple of length 2-5: # (functi...
  * `represent_mapping` **(Defensive Guards)** (Impact: 28.2)
  * `represent_data` **(Compute Cores)** (Impact: 24.1)
  * `represent_sequence` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `represent_float` **(Compute Cores)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 98`, Commented-Out Code `dead_code: 8`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.52
  * `Betweenness (structural):` 0.000339 | `Closeness (structural):` 0.052632
  * `Imports (Out-Degree: 2):` .error, .nodes, base64, collections, copyreg, datetime, types
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/canonical.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.923)
- **Top Global Matches:** file_cluster_15: 6.923, file_cluster_12: 7.248, file_cluster_4: 7.565
- **Magnitude:** 504.58 | **LOC:** 362 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 17.259; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (84.9%), Connectivity (formerly Api Exposure) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scan` **(Compute Cores)** (Impact: 27.6)
  * `scan_scalar` **(Compute Cores)** (Impact: 17.5)
  * `parse_node` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* # node: ALIAS | ANCHOR? TAG? (SCALAR|sequence|mapping)
  * `check_token` **(Defensive Guards)** (Impact: 10.9)
  * `check_event` **(Defensive Guards)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 289
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 109`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.259
  * `Betweenness (structural):` 0.006266 | `Closeness (structural):` 0.059095
  * `Imports (Out-Degree: 3):` yaml, yaml.composer, yaml.constructor, yaml.resolver
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/test_constructor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.926)
- **Top Global Matches:** file_cluster_12: 6.926, file_cluster_15: 7.635, file_cluster_16: 8.285
- **Magnitude:** 321.16 | **LOC:** 305 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 17.599; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (73.2%), Guard Balance (formerly Safety Score) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_make_objects` **(C Struct Operations)** (Impact: 25.9)
  * `_serialize_value` **(Stateful Encapsulated Methods)** (Impact: 12.2)
  * `test_constructor_types` **(Defensive Guards)** (Impact: 11.4)
  * `test_subclass_blacklist_types` **(Defensive Guards)** (Impact: 5.7)
  * `__eq__` **(Defensive Guards)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 72`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 36`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.599
  * `Betweenness (structural):` 0.005169 | `Closeness (structural):` 0.071637
  * `Imports (Out-Degree: 3):` datetime, pprint, signal, sys, test_appliance, test_constructor, yaml, yaml.tokens
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/resolver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.907)
- **Top Global Matches:** file_cluster_8: 9.907, file_cluster_6: 14.933, file_cluster_4: 22.922
- **Magnitude:** 294.26 | **LOC:** 228 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 20.297; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_path_resolver` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* # Note: `add_path_resolver` is experimental. The API could be changed. # `new_path` is a pattern tha...
  * `check_resolver_prefix` **(Defensive Guards)** (Impact: 43.4)
  * `resolve` **(Compute Cores)** (Impact: 30.2)
  * `descend_resolver` **(Compute Cores)** (Impact: 23.1)
  * `add_implicit_resolver` **(Many-Argument Workhorses)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.297
  * `Betweenness (structural):` 0.000914 | `Closeness (structural):` 0.089846
  * `Imports (Out-Degree: 2):` .error, .nodes, re
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/test_yaml_ext.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.499)
- **Top Global Matches:** file_cluster_12: 7.499, file_cluster_15: 8.305, file_cluster_16: 9.122
- **Magnitude:** 292.84 | **LOC:** 295 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 18.108; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.5%), Connectivity (formerly Api Exposure) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compare_emitters` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `_compare_scanners` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `wrap_ext` **(Defensive Guards)** (Impact: 12.0)
  * `_compare_parsers` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `test_large_file` **(Type Conversions)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 100`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 24`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.108
  * `Betweenness (structural):` 0.010135 | `Closeness (structural):` 0.039474
  * `Imports (Out-Degree: 7):` _yaml, os, pprint, sys, tempfile, test_appliance, test_constructor, test_errors...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/examples/pygments-lexer/yaml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.592)
- **Top Global Matches:** file_cluster_15: 5.592, file_cluster_12: 6.897, file_cluster_16: 7.881
- **Magnitude:** 288.92 | **LOC:** 432 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.902; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.8%), Guard Balance (formerly Safety Score) (71.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.1%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `callback` **(Compute Cores)** (Impact: 16.9)
  * `save_indent` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* """Save a possible indentation level."""
  * `callback` **(Compute Cores)** (Impact: 12.8)
  * `callback` **(Compute Cores)** (Impact: 10.7)
  * `parse_block_scalar_empty_line` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """Process an empty line in a block scalar."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pygments.lexer, pygments.token
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyyaml-6.0.3/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.353)
- **Top Global Matches:** file_cluster_12: 6.353, file_cluster_15: 8.9, file_cluster_7: 9.125
- **Magnitude:** 270.88 | **LOC:** 360 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 9.902; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.2%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 70.918% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `run` **(Defensive Guards)** (Impact: 11.0)
  * `get_source_files` **(Compute Cores)** (Impact: 10.6)
  * `finalize_options` **(Compute Cores)** (Impact: 9.7)
  * `ext_status` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 71`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 16`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Cython.Distutils, Cython.Distutils.extension, Cython.Distutils.old_build_ext, _pyyaml_pep517, distutils, distutils.errors, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyyaml-6.0.3/lib/yaml/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_12: 6.259, file_cluster_7: 8.414, file_cluster_5: 9.267
- **Magnitude:** 262.46 | **LOC:** 391 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 9.902; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 19.2982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump_all` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `serialize_all` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `__init__` **(Defensive Guards)** (Impact: 13.9)
  * `emit` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `add_implicit_resolver` **(Many-Argument Workhorses)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 30`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` .cyaml, .dumper, .error, .events, .loader, .nodes, .tokens, io
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyyaml-6.0.3/lib/yaml/reader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.544)
- **Top Global Matches:** file_cluster_15: 5.544, file_cluster_16: 7.924, file_cluster_2: 8.342
- **Magnitude:** 258.22 | **LOC:** 186 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 15.983; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Defensive Guards)** (Impact: 17.1)
  * `forward` **(Compute Cores)** (Impact: 12.8)
  * `determine_encoding` **(Defensive Guards)** (Impact: 12.0)
  * `__init__` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* # Reader: # - determines the data encoding and converts it to a unicode string, # - checks if charac...
  * `update_raw` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 64`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.983
  * `Betweenness (structural):` 0.000569 | `Closeness (structural):` 0.053728
  * `Imports (Out-Degree: 1):` .error, codecs, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.163)
- **Top Global Matches:** file_cluster_8: 11.163, file_cluster_6: 19.579, file_cluster_3: 21.59
- **Magnitude:** 252.98 | **LOC:** 149 | **CtrlFlow:** 38.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **7**; blast radius 149.656; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.1%), Connectivity (formerly Api Exposure) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `display` **(Compute Cores)** (Impact: 29.7)
  * `run` **(Compute Cores)** (Impact: 29.2)
  * `execute` **(Defensive Guards)** (Impact: 17.2)
  * `parse_arguments` **(Compute Cores)** (Impact: 12.4)
  * `find_test_functions` **(Defensive Guards)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 47`
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 149.656
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.386696
  * `Imports (Out-Degree: 0):` os, os.path, pathlib, pprint, sys, traceback, types
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/examples/yaml-highlight/yaml_hl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.224)
- **Top Global Matches:** file_cluster_8: 9.224, file_cluster_6: 10.724, file_cluster_4: 18.66
- **Magnitude:** 197.28 | **LOC:** 115 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.902; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (90.9%), Complexity Load (formerly Cognitive Load) (77.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `highlight` **(Compute Cores)** (Impact: 25.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `__init__` **(Compute Cores)** (Impact: 9.2)
  * `__setstate__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` codecs, optparse, os.path, sys, yaml
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyyaml-6.0.3/tests/legacy_tests/test_structure.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.527)
- **Top Global Matches:** file_cluster_12: 7.527, file_cluster_16: 9.274, file_cluster_15: 9.673
- **Magnitude:** 193.94 | **LOC:** 200 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 13.006; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.7%), Connectivity (formerly Api Exposure) (43.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compare_events` **(Stateful Encapsulated Methods)** (Impact: 18.6)
  * `_convert_structure` **(Stateful Encapsulated Methods)** (Impact: 18.4)
  * `test_structure` **(Defensive Guards)** (Impact: 11.2)
  * `_compare_nodes` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `test_composer` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 39`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.006
  * `Betweenness (structural):` 0.012239 | `Closeness (structural):` 0.057416
  * `Imports (Out-Degree: 4):` canonical, pprint, test_appliance, yaml
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/composer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.129)
- **Top Global Matches:** file_cluster_12: 6.129, file_cluster_7: 7.282, file_cluster_5: 9.11
- **Magnitude:** 173.84 | **LOC:** 140 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 16.881; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose_node` **(Compute Cores)** (Impact: 17.2)
  * `compose_mapping_node` **(Compute Cores)** (Impact: 9.8)
  * `compose_sequence_node` **(Compute Cores)** (Impact: 9.5)
  * `compose_scalar_node` **(Compute Cores)** (Impact: 7.4)
  * `get_single_node` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* # Drop the STREAM-START event. self.get_event() # Compose a document if the stream is not empty. doc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.881
  * `Betweenness (structural):` 0.001358 | `Closeness (structural):` 0.07076
  * `Imports (Out-Degree: 3):` .error, .events, .nodes
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/test_schema.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.524)
- **Top Global Matches:** file_cluster_6: 6.524, file_cluster_4: 10.724, file_cluster_8: 15.399
- **Magnitude:** 153.08 | **LOC:** 153 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 10.807; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.8%), Connectivity (formerly Api Exposure) (33.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_implicit_resolver` **(Many-Argument Workhorses)** (Impact: 46.6)
    * *Intent:* # The tests/data/yaml11.schema file is copied from # https://github.com/perlpunk/yaml-test-schema/bl...
  * `check_float` **(Compute Cores)** (Impact: 16.4)
  * `check_bool` **(Compute Cores)** (Impact: 9.1)
  * `check_int` **(Type Conversions)** (Impact: 3.8)
  * `check_str` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 22`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035088
  * `Imports (Out-Degree: 1):` math, pprint, sys, test_appliance, yaml
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/test_input_output.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.959)
- **Top Global Matches:** file_cluster_9: 7.959, file_cluster_15: 10.107, file_cluster_16: 10.529
- **Magnitude:** 146.24 | **LOC:** 142 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 10.807; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (41.1%), Complexity Load (formerly Cognitive Load) (33.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_unicode_output` **(Defensive Guards)** (Impact: 17.2)
  * `test_unicode_transfer` **(Defensive Guards)** (Impact: 13.1)
  * `test_unicode_input_errors` **(Defensive Guards)** (Impact: 11.5)
  * `test_unicode_input` **(Defensive Guards)** (Impact: 6.1)
  * `test_file_output` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035088
  * `Imports (Out-Degree: 1):` codecs, io, os, os.path, tempfile, test_appliance, yaml
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/tests/legacy_tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.751)
- **Top Global Matches:** file_cluster_12: 6.751, file_cluster_15: 8.912, file_cluster_16: 9.462
- **Magnitude:** 142.44 | **LOC:** 133 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.902; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.5%), Connectivity (formerly Api Exposure) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect` **(Compute Cores)** (Impact: 16.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 15.6)
  * `pytest_ignore_collect` **(Compute Cores)** (Impact: 10.7)
  * `pytest_pycollect_makeitem` **(Compute Cores)** (Impact: 8.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` os, pathlib, pytest, test_appliance, warnings, yaml
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyyaml-6.0.3/tests/legacy_tests/test_emitter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.959)
- **Top Global Matches:** file_cluster_12: 8.959, file_cluster_9: 10.13, file_cluster_16: 11.253
- **Magnitude:** 135.1 | **LOC:** 105 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 16.335; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.6%), Complexity Load (formerly Cognitive Load) (39.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_emitter_styles` **(Defensive Guards)** (Impact: 19.2)
  * `construct_event` **(Defensive Guards)** (Impact: 13.0)
  * `_compare_events` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `test_emitter_on_canonical` **(Type Conversions)** (Impact: 5.7)
  * `test_emitter_on_data` **(Type Conversions)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.335
  * `Betweenness (structural):` 0.001812 | `Closeness (structural):` 0.061404
  * `Imports (Out-Degree: 2):` test_appliance, yaml
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/serializer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.985)
- **Top Global Matches:** file_cluster_12: 7.985, file_cluster_7: 8.409, file_cluster_5: 10.028
- **Magnitude:** 119.4 | **LOC:** 112 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 14.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%), Complexity Load (formerly Cognitive Load) (70.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize_node` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `anchor_node` **(Defensive Guards)** (Impact: 14.5)
  * `open` **(Compute Cores)** (Impact: 6.1)
  * `serialize` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* #def __del__(self): # self.close()
  * `close` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 28`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.52
  * `Betweenness (structural):` 0.000809 | `Closeness (structural):` 0.052632
  * `Imports (Out-Degree: 3):` .error, .events, .nodes
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/error.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.393)
- **Top Global Matches:** file_cluster_12: 7.393, file_cluster_15: 8.004, file_cluster_9: 8.928
- **Magnitude:** 119.2 | **LOC:** 76 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 76.937; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Complexity Load (formerly Cognitive Load) (75.2%), Connectivity (formerly Api Exposure) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_snippet` **(Compute Cores)** (Impact: 17.1)
  * `__str__` **(Type Conversions)** (Impact: 16.4)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.2)
  * `__str__` **(Parameter Forwarders)** (Impact: 3.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 76.937
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.220508
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `pyyaml-6.0.3/lib/yaml/tokens.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.294)
- **Top Global Matches:** file_cluster_15: 5.294, file_cluster_11: 7.419, file_cluster_2: 7.512
- **Magnitude:** 97.98 | **LOC:** 105 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 25.054; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (90.5%), Connectivity (formerly Api Exposure) (88.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__repr__` **(Compute Cores)** (Impact: 6.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* State Mutation `state_mutation: 45`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.054
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.109812
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pyyaml-6.0.3/lib/yaml/scanner.py` (PYTHON) | Magnitude: 1406.26 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 872), State Mutation (state_mutation: 288), Branches & Conditionals (branch: 206), Variable Declarations (core_var_decl: 178)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pyyaml-6.0.3/tests/legacy_tests/test_dump_load.py` (PYTHON) | Magnitude: 16.08 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 6), Defensive Checks (assert/try/guards) (safety: 5)
- `pyyaml-6.0.3/tests/legacy_tests/test_sort_keys.py` (PYTHON) | Magnitude: 19.5 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyyaml-6.0.3/lib/yaml/constructor.py` -> **Severity: 0.677** (Bridge: 0.0068 * Flux: 100.0%)
- `pyyaml-6.0.3/lib/yaml/parser.py` -> **Severity: 0.571** (Bridge: 0.0057 * Flux: 100.0%)
- `pyyaml-6.0.3/lib/yaml/composer.py` -> **Severity: 0.136** (Bridge: 0.0014 * Flux: 100.0%)
- `pyyaml-6.0.3/lib/yaml/resolver.py` -> **Severity: 0.091** (Bridge: 0.0009 * Flux: 100.0%)
- `pyyaml-6.0.3/lib/yaml/serializer.py` -> **Severity: 0.081** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` -> **Severity: 33.296** (Embedded: 0.3867 * Error Risk: 86.1033%)
- `pyyaml-6.0.3/lib/yaml/error.py` -> **Severity: 18.695** (Embedded: 0.2205 * Error Risk: 84.7826%)
- `pyyaml-6.0.3/lib/yaml/constructor.py` -> **Severity: 11.586** (Embedded: 0.1497 * Error Risk: 77.3928%)
- `pyyaml-6.0.3/lib/yaml/nodes.py` -> **Severity: 10.328** (Embedded: 0.1633 * Error Risk: 63.2477%)
- `pyyaml-6.0.3/lib/yaml/events.py` -> **Severity: 8.422** (Embedded: 0.1237 * Error Risk: 68.1054%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyyaml-6.0.3/tests/legacy_tests/test_appliance.py` -> **Severity: 14965.6** (Blast Radius: 149.656 * Doc Risk: 100.0%)
- `pyyaml-6.0.3/lib/yaml/error.py` -> **Severity: 7693.7** (Blast Radius: 76.937 * Doc Risk: 100.0%)
- `pyyaml-6.0.3/lib/yaml/nodes.py` -> **Severity: 4837.5** (Blast Radius: 48.375 * Doc Risk: 100.0%)
- `pyyaml-6.0.3/lib/yaml/constructor.py` -> **Severity: 3276.331** (Blast Radius: 33.359 * Doc Risk: 98.2143%)
- `pyyaml-6.0.3/lib/yaml/events.py` -> **Severity: 2794.8** (Blast Radius: 27.948 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 134 literal sites + 5 sites through wrappers = 139

- `_fail` (function, debug_prints, primitive): 5 call sites in 1 files -- `pyyaml-6.0.3/tests/legacy_tests/test_schema.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2189 call pairs -- scoped 34.3%, unique 0.0%, ambiguous 11.9%, external 53.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2189 | 34.3% | 0.0% | 11.9% | 53.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 44 source files by call graph, 1 headers by include count, 13 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyyaml-6.0.3/lib/yaml/reader.py` | 4 (+1 possible) | 52 | 80 |
| `pyyaml-6.0.3/lib/yaml/constructor.py` | 3 (+2 possible) | 7 | 35 |
| `pyyaml-6.0.3/lib/yaml/events.py` | 3 | 10 | 13 |
| `pyyaml-6.0.3/lib/yaml/nodes.py` | 3 | 4 | 17 |
| `pyyaml-6.0.3/lib/yaml/resolver.py` | 3 (+3 possible) | 10 | 12 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| setuptools | 2 | 3 | 0 |
| Cython | 1 | 3 | 0 |
| pygments | 1 | 2 | 0 |
| pytest | 1 | 1 | 0 |
| test_load | 1 | 1 | 0 |
| wheel | 1 | 1 | 0 |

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
