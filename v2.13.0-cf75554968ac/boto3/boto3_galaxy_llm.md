# ARCHITECTURAL_BRIEF: boto3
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
- **Scope:** 53 analyzed artifact(s), 6299 LOC.
- **Load-bearing artifact:** `boto3-1.42.83/boto3/docs/utils.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `boto3-1.42.83/boto3/s3/transfer.py` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `boto3-1.42.83/boto3/resources/model.py` at magnitude 380.48 (structural weight, not risk).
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
| Total Artifacts | 71 |
| Analyzed Artifacts (Scanned) | 53 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 18 |
| Total LOC | 6299 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 74.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5385 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3872 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4337 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 40 | 4480 | 75.5% |
| PLAINTEXT | 7 | 0 | 13.2% |
| JSON | 6 | 1819 | 11.3% |

## 4.1 SOURCE ENCODINGS
All 53 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Many-Argument Workhorses Files 19%, Parameter Forwarders Files 17%, Encapsulated Accessors Files 13%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 46 | 86.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 13.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 18*

**Composition by Extension & Reason:**
- `.json`: 3x Excluded (Static Asset Blob without Intent: 2290 LOC), 3x Excluded (Massive Static Asset Blob: 2568 LOC), 1x Excluded (Massive Static Asset Blob: 2583 LOC)
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 56.0 | 25.9 | 31.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.2 | 48.3 | 60.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 11.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 26.1 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 76.5 | 20.6 | 20.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 67.9 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 71.0 | 100.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.6 | 65.6 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24 | 8 | 1 | `boto3-1.42.83/boto3/resources/factory.py` |
| cleanup | 13 | 8 | 1 | `boto3-1.42.83/boto3/s3/inject.py` |
| guards | 269 | 26 | 17 | `boto3-1.42.83/boto3/dynamodb/types.py` |
| danger | 95 | 26 | 5 | `boto3-1.42.83/boto3/resources/model.py` |
| concurrency | 8 | 3 | 0 | `boto3-1.42.83/boto3/crt.py` |
| connectivity | 305 | 35 | 15 | `boto3-1.42.83/boto3/dynamodb/conditions.py` |
| io | 72 | 15 | 4 | `boto3-1.42.83/boto3/s3/inject.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 6 | 3 | 0 | `boto3-1.42.83/boto3/dynamodb/conditions.py` |
| events | 20 | 8 | 2 | `boto3-1.42.83/boto3/resources/action.py` |
| tests | 0 | 0 | 0 | - |
| docs | 197 | 30 | 14 | `boto3-1.42.83/boto3/resources/model.py` |
| debt | 17 | 7 | 1 | `boto3-1.42.83/boto3/s3/inject.py` |
| mutation | 2105 | 34 | 120 | `boto3-1.42.83/boto3/resources/factory.py` |
| dead_code | 18 | 5 | 0 | `boto3-1.42.83/boto3/dynamodb/table.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `boto3-1.42.83/boto3/s3/inject.py` (Hits: 17)
- `boto3-1.42.83/boto3/docs/resource.py` (Hits: 14)
- `boto3-1.42.83/boto3/docs/service.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **utils.py** (`boto3-1.42.83/boto3/docs/utils.py`) — 7 inbound connections
2. **exceptions.py** (`boto3-1.42.83/boto3/exceptions.py`) — 7 inbound connections
3. **compat.py** (`boto3-1.42.83/boto3/compat.py`) — 6 inbound connections
4. **base.py** (`boto3-1.42.83/boto3/docs/base.py`) — 5 inbound connections
5. **utils.py** (`boto3-1.42.83/boto3/utils.py`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **transfer.py** (`boto3-1.42.83/boto3/s3/transfer.py`) — 15 outbound dependencies
2. **resource.py** (`boto3-1.42.83/boto3/docs/resource.py`) — 11 outbound dependencies
3. **action.py** (`boto3-1.42.83/boto3/docs/action.py`) — 9 outbound dependencies
4. **factory.py** (`boto3-1.42.83/boto3/resources/factory.py`) — 9 outbound dependencies
5. **inject.py** (`boto3-1.42.83/boto3/s3/inject.py`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `build_param_structure` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/params.py`) -> Impact: **41.4** | LOC: 68
  * *Intent:* """ This method provides a basic reverse JMESPath implementation that lets you go from a JMESPath-like string to a possibly deeply nested object. The ...
- `__init__` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/session.py`) -> Impact: **35.6** | LOC: 53
- `__call__` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/response.py`) -> Impact: **26.5** | LOC: 83
  * *Intent:* """ :type parent: ServiceResource :param parent: The resource instance to which this action is attached. :type params: dict :param params: Request par...
- `load_rename_map` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/model.py`) -> Impact: **26.4** | LOC: 77
  * *Intent:* """ Load a name translation map given a shape. This will set up renamed values for any collisions, e.g. if the shape, an action, and a subresource all...
- `resource` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/session.py`) -> Impact: **25.7** | LOC: 167
- `__init__` **(Stateful Encapsulated Methods)** (@ `boto3-1.42.83/boto3/s3/transfer.py`) -> Impact: **23.0** | LOC: 19
- `_get_dynamodb_type` **(Stateful Encapsulated Methods)** (@ `boto3-1.42.83/boto3/dynamodb/types.py`) -> Impact: **22.7** | LOC: 38
- `_load_attributes` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/factory.py`) -> Impact: **20.4** | LOC: 37
- `build_empty_response` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/response.py`) -> Impact: **20.4** | LOC: 47
  * *Intent:* """ Creates an appropriate empty response for the type that is expected, based on the service model's shape type. For example, a value that is normall...
- `create_request_parameters` **(Many-Argument Workhorses)** (@ `boto3-1.42.83/boto3/resources/params.py`) -> Impact: **20.2** | LOC: 47
  * *Intent:* """ Handle request parameters that can be filled in from identifiers, resource data members or constants. By passing ``params``, you can invoke this m...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `boto3-1.42.83/boto3/resources` | 8 | 1465.28 | 35.93% | 11.64% |
| `boto3-1.42.83/boto3/docs` | 13 | 1008.92 | 35.52% | 0.0% |
| `boto3-1.42.83/boto3/dynamodb` | 5 | 797.86 | 34.85% | 42.42% |
| `boto3-1.42.83/boto3/s3` | 4 | 495.56 | 18.49% | 19.95% |
| `boto3-1.42.83/boto3` | 6 | 464.84 | 26.89% | 7.84% |
| `boto3-1.42.83/boto3/ec2` | 3 | 47.08 | 11.48% | 25.17% |
| `boto3-1.42.83/boto3/data/glacier/2012-06-01` | 1 | 26.62 | 0.0% | 0.0% |
| `boto3-1.42.83/boto3/data/cloudwatch/2010-08-01` | 1 | 21.68 | 0.0% | 0.0% |
| `boto3-1.42.83/boto3/data/sns/2010-03-31` | 1 | 21.54 | 0.0% | 0.0% |
| `boto3-1.42.83/boto3/data/sqs/2012-11-05` | 1 | 19.64 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `boto3-1.42.83/boto3/dynamodb/table.py` -> **99.6345%** Exposure
- `boto3-1.42.83/boto3/s3/inject.py` -> **70.6035%** Exposure
- `boto3-1.42.83/boto3/dynamodb/conditions.py` -> **61.6848%** Exposure
- `boto3-1.42.83/boto3/dynamodb/transform.py` -> **50.7911%** Exposure
- `boto3-1.42.83/boto3/exceptions.py` -> **47.0273%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `boto3-1.42.83/boto3/compat.py` -> **100.0%** Exposure
- `boto3-1.42.83/boto3/crt.py` -> **100.0%** Exposure
- `boto3-1.42.83/boto3/docs/base.py` -> **100.0%** Exposure
- `boto3-1.42.83/boto3/docs/resource.py` -> **100.0%** Exposure
- `boto3-1.42.83/boto3/docs/subresource.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `boto3-1.42.83/boto3/dynamodb/table.py` -> **6** Orphaned Functions | **0** Duplicates
- `boto3-1.42.83/boto3/dynamodb/transform.py` -> **6** Orphaned Functions | **0** Duplicates
- `boto3-1.42.83/boto3/s3/inject.py` -> **4** Orphaned Functions | **0** Duplicates
- `boto3-1.42.83/boto3/dynamodb/conditions.py` -> **0** Orphaned Functions | **3** Duplicates
- `boto3-1.42.83/boto3/resources/collection.py` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `153` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `boto3-1.42.83/boto3/resources/model.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.343)
- **Top Global Matches:** file_cluster_12: 7.343, file_cluster_7: 7.858, file_cluster_5: 8.795
- **Magnitude:** 380.48 | **LOC:** 631 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 17.257; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_rename_map` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* """ Load a name translation map given a shape. This will set up renamed values for any collisions, e...
  * `_get_related_resources` **(Stateful Encapsulated Methods)** (Impact: 18.8)
    * *Intent:* """ Get a list of sub-resources or references. :type subresources: bool :param subresources: ``True`...
  * `_get_has_definition` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* """ Get a ``has`` relationship definition from a model, where the service resource model is treated ...
  * `_load_name_with_category` **(Stateful Encapsulated Methods)** (Impact: 11.4)
    * *Intent:* """ Load a name with a given category, possibly renaming it if that name is already in use. The name...
  * `get_attributes` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* """ Get a dictionary of attribute names to original name and shape models that represent the attribu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 82`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.257
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.070804
  * `Imports (Out-Degree: 0):` botocore, logging
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/resources/factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.942)
- **Top Global Matches:** file_cluster_16: 5.942, file_cluster_15: 6.135, file_cluster_12: 7.65
- **Magnitude:** 312.82 | **LOC:** 602 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 17.393; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load_attributes` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `load_from_definition` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `_create_reference` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `_create_action` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `_create_autoload_property` **(Many-Argument Workhorses)** (Impact: 12.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 17.393
  * `Betweenness (structural):` 0.027149 | `Closeness (structural):` 0.046154
  * `Imports (Out-Degree: 8):` ..docs, ..exceptions, .action, .base, .collection, .model, .response, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/dynamodb/conditions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.95)
- **Top Global Matches:** file_cluster_12: 5.95, file_cluster_16: 8.084, file_cluster_15: 8.166
- **Magnitude:** 260.84 | **LOC:** 462 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.577; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%), Debt Markers (formerly Tech Debt) (61.7%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_expression_component` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `_build_value_placeholder` **(Stateful Encapsulated Methods)** (Impact: 10.1)
  * `_build_expression` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `build_expression` **(Many-Argument Workhorses)** (Impact: 5.7)
    * *Intent:* """Builds the condition expression and the dictionary of placeholders. :type condition: ConditionBas...
  * `__eq__` **(Defensive Guards)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.577
  * `Betweenness (structural):` 0.000189 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 1):` boto3.exceptions, collections, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/resource.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.276)
- **Top Global Matches:** file_cluster_12: 6.276, file_cluster_16: 6.839, file_cluster_15: 8.533
- **Magnitude:** 246.96 | **LOC:** 355 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 15.306; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%), Complexity Load (formerly Cognitive Load) (52.6%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_add_attributes` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `_add_identifiers` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `_add_references` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `_add_intro` **(Stateful Encapsulated Methods)** (Impact: 6.6)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 67`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.306
  * `Betweenness (structural):` 0.006033 | `Closeness (structural):` 0.039263
  * `Imports (Out-Degree: 7):` boto3.docs.action, boto3.docs.attr, boto3.docs.base, boto3.docs.collection, boto3.docs.subresource, boto3.docs.utils, boto3.docs.waiter, botocore...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/s3/inject.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.883)
- **Top Global Matches:** file_cluster_15: 5.883, file_cluster_13: 7.375, file_cluster_12: 7.751
- **Magnitude:** 242.42 | **LOC:** 959 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 11.197; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.6%), Guard Balance (formerly Safety Score) (58.7%)
- **Documentation Coverage:** 88.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `download_fileobj` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `upload_fileobj` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `copy` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `bucket_load` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* """ Calls s3.Client.list_buckets() to update the attributes of the Bucket resource. """
  * `bucket_copy` **(Many-Argument Workhorses)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 26`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.197
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` boto3, boto3.compat, boto3.s3.transfer, botocore.context, botocore.exceptions, botocore.useragent, copy, functools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boto3-1.42.83/boto3/dynamodb/types.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.166)
- **Top Global Matches:** file_cluster_16: 6.166, file_cluster_15: 7.224, file_cluster_11: 8.618
- **Magnitude:** 232.78 | **LOC:** 311 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.577; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Complexity Load (formerly Cognitive Load) (52.0%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_dynamodb_type` **(Stateful Encapsulated Methods)** (Impact: 22.7)
  * `_is_type_set` **(Encapsulated Accessors)** (Impact: 6.2)
  * `_is_number` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `__init__` **(Defensive Guards)** (Impact: 5.4)
  * `deserialize` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """The method to deserialize the DynamoDB data types. :param value: A DynamoDB value to be deseriali...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.577
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 1):` boto3.compat, decimal
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/s3/transfer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.314)
- **Top Global Matches:** file_cluster_16: 6.314, file_cluster_12: 6.605, file_cluster_15: 6.696
- **Magnitude:** 228.06 | **LOC:** 517 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 14.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 82.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 23.0)
  * `_should_use_crt` **(Stateful Encapsulated Methods)** (Impact: 14.5)
    * *Intent:* # This feature requires awscrt>=0.19.18 has_min_crt = HAS_CRT and has_minimum_crt_version((0, 19, 18...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `upload_file` **(Many-Argument Workhorses)** (Impact: 9.5)
  * `download_file` **(Many-Argument Workhorses)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.37
  * `Betweenness (structural):` 0.000943 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 4):` awscrt.s3, boto3.compat, boto3.crt, boto3.exceptions, boto3.s3.constants, botocore.compat, botocore.exceptions, logging...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/resources/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_12: 6.906, file_cluster_7: 8.268, file_cluster_5: 9.842
- **Magnitude:** 221.26 | **LOC:** 317 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 19.475; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 26.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 26.5)
    * *Intent:* """ :type parent: ServiceResource :param parent: The resource instance to which this action is attac...
  * `build_empty_response` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* """ Creates an appropriate empty response for the type that is expected, based on the service model'...
  * `build_identifiers` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* """ Builds a mapping of identifier names to values based on the identifier source location, type, an...
  * `handle_response_item` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 7.4)
    * *Intent:* """ :type parent: ServiceResource :param parent: The resource instance to which this action is attac...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.475
  * `Betweenness (structural):` 0.000754 | `Closeness (structural):` 0.074176
  * `Imports (Out-Degree: 1):` .params, botocore, jmespath
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/dynamodb/transform.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.07)
- **Top Global Matches:** file_cluster_16: 6.07, file_cluster_12: 6.478, file_cluster_15: 6.544
- **Magnitude:** 210.84 | **LOC:** 344 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.197; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.2%), Debt Markers (formerly Tech Debt) (50.8%)
- **Documentation Coverage:** 65.2174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inject_condition_expressions` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* """Injects the condition expression transformation into the parameters This injection includes trans...
  * `_transform_structure` **(Stateful Encapsulated Methods)** (Impact: 15.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `_transform_map` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_transform_list` **(Stateful Encapsulated Methods)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.197
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` boto3.compat, boto3.docs.utils, boto3.dynamodb.conditions, boto3.dynamodb.types, copy
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boto3-1.42.83/boto3/resources/collection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.999)
- **Top Global Matches:** file_cluster_15: 5.999, file_cluster_16: 6.255, file_cluster_12: 6.564
- **Magnitude:** 202.4 | **LOC:** 567 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 13.045; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 65.9574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pages` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* """ A generator which yields pages of resource instances after doing the appropriate service operati...
  * `load_from_definition` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `__iter__` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* """ A generator which yields resource instances after doing the appropriate service operation calls ...
  * `_load_batch_actions` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `_load_documented_collection_methods` **(Many-Argument Workhorses)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 56`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.045
  * `Betweenness (structural):` 0.000754 | `Closeness (structural):` 0.040724
  * `Imports (Out-Degree: 5):` ..docs, .action, .params, .response, botocore, botocore.utils, copy, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/session.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.246)
- **Top Global Matches:** file_cluster_15: 6.246, file_cluster_16: 6.544, file_cluster_13: 7.215
- **Magnitude:** 182.52 | **LOC:** 575 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 29.154; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 38.7097% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `resource` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `client` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `_account_id_set_without_credentials` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `get_available_regions` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.154
  * `Betweenness (structural):` 0.023756 | `Closeness (structural):` 0.057692
  * `Imports (Out-Degree: 4):` .resources.factory, boto3, boto3.exceptions, boto3.utils, botocore.client, botocore.exceptions, botocore.session, copy...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/resources/params.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.704)
- **Top Global Matches:** file_cluster_8: 9.704, file_cluster_6: 18.727, file_cluster_3: 20.999
- **Magnitude:** 143.08 | **LOC:** 168 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 34.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_param_structure` **(Many-Argument Workhorses)** (Impact: 41.4)
    * *Intent:* """ This method provides a basic reverse JMESPath implementation that lets you go from a JMESPath-li...
  * `create_request_parameters` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* """ Handle request parameters that can be filled in from identifiers, resource data members or const...
  * `get_data_member` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """ Get a data member from a parent using a JMESPath search query, loading the parent if required. I...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.18
  * `Betweenness (structural):` 0.001508 | `Closeness (structural):` 0.068681
  * `Imports (Out-Degree: 1):` ..exceptions, botocore, jmespath, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/crt.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.046)
- **Top Global Matches:** file_cluster_16: 6.046, file_cluster_15: 6.368, file_cluster_12: 6.632
- **Magnitude:** 135.9 | **LOC:** 218 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 14.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%), Concurrency Surface (formerly Concurrency) (67.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_crt_transfer_config` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `create_crt_transfer_manager` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* """Create a CRTTransferManager for optimized data transfer."""
  * `is_crt_compatible_request` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* """ Boto3 client must use same signing region and credentials as the CRT_S3_CLIENT singleton. Otherw...
  * `compare_identity` **(Defensive Guards)** (Impact: 5.8)
  * `_initialize_crt_transfer_primatives` **(Stateful Encapsulated Methods)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.251
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025641
  * `Imports (Out-Degree: 3):` boto3.compat, boto3.exceptions, boto3.s3.constants, botocore.exceptions, botocore.session, logging, s3transfer.crt, threading
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/collection.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.458)
- **Top Global Matches:** file_cluster_12: 6.458, file_cluster_16: 7.717, file_cluster_2: 7.91
- **Magnitude:** 126.1 | **LOC:** 291 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 16.366; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `document_collection_method` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `_document_collection` **(Stateful Encapsulated Methods)** (Impact: 11.4)
  * `document_batch_action` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `document_collection_object` **(Many-Argument Workhorses)** (Impact: 5.3)
  * `document_collections` **(Many-Argument Workhorses)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 27`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.366
  * `Betweenness (structural):` 0.003431 | `Closeness (structural):` 0.083104
  * `Imports (Out-Degree: 3):` boto3.docs.base, boto3.docs.method, boto3.docs.utils, botocore, botocore.docs.bcdoc.restdoc, botocore.docs.method, botocore.docs.utils, os
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.34)
- **Top Global Matches:** file_cluster_12: 6.34, file_cluster_16: 8.154, file_cluster_15: 8.198
- **Magnitude:** 115.18 | **LOC:** 147 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **2**; blast radius 52.533; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.2%), Complexity Load (formerly Cognitive Load) (54.7%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_replace_documentation` **(Stateful Encapsulated Methods)** (Impact: 19.9)
  * `replace_documentation_for_matching_shape` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `get_resource_public_actions` **(Compute Cores)** (Impact: 9.0)
  * `get_resource_ignore_params` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* """Helper method to determine which parameters to ignore for actions :returns: A list of the paramet...
  * `add_resource_type_overview` **(Many-Argument Workhorses)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 52.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.132326
  * `Imports (Out-Degree: 0):` inspect, jmespath
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/service.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.387)
- **Top Global Matches:** file_cluster_12: 6.387, file_cluster_16: 6.896, file_cluster_15: 7.434
- **Magnitude:** 104.84 | **LOC:** 202 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 24.17; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.3%), Complexity Load (formerly Cognitive Load) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_document_resources` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.8)
  * `_document_service_resource` **(Stateful Encapsulated Methods)** (Impact: 4.7)
    * *Intent:* # Create a new DocumentStructure for each Service Resource and add contents. service_resource_doc = ...
  * `document_service` **(Compute Cores)** (Impact: 3.8)
    * *Intent:* """Documents an entire service. :returns: The reStructured text of the documented service. """
  * `_document_examples` **(Encapsulated Accessors)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.17
  * `Betweenness (structural):` 0.014517 | `Closeness (structural):` 0.040724
  * `Imports (Out-Degree: 5):` boto3, boto3.docs.client, boto3.docs.resource, boto3.utils, botocore.docs.bcdoc.restdoc, botocore.docs.service, botocore.exceptions, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/action.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_15: 7.352, file_cluster_12: 7.574, file_cluster_2: 7.668
- **Magnitude:** 103.58 | **LOC:** 215 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 16.366; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `document_actions` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `document_action` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `document_load_reload_action` **(Many-Argument Workhorses)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 27`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.366
  * `Betweenness (structural):` 0.003431 | `Closeness (structural):` 0.083104
  * `Imports (Out-Degree: 3):` boto3.docs.base, boto3.docs.method, boto3.docs.utils, botocore, botocore.docs.bcdoc.restdoc, botocore.docs.method, botocore.model, botocore.utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/resources/action.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.801)
- **Top Global Matches:** file_cluster_12: 6.801, file_cluster_16: 7.903, file_cluster_15: 9.342
- **Magnitude:** 101.6 | **LOC:** 258 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 24.781; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.5%)
- **Documentation Coverage:** 30.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 16.2)
    * *Intent:* """ Perform the batch action's operation on every page of results from the collection. :type parent:...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 3.7)
    * *Intent:* """ Perform the action's request operation after building operation parameters and build any defined...
  * `__call__` **(Many-Argument Workhorses)** (Impact: 3.6)
    * *Intent:* """ Perform the wait operation after building operation parameters. :type parent: :py:class:`~boto3....
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
    * *Intent:* """ :type action_name: str :param action_name: The name of the action to inject, e.g. 'delete_tags' ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.781
  * `Betweenness (structural):` 0.007164 | `Closeness (structural):` 0.064777
  * `Imports (Out-Degree: 5):` .model, .params, .response, boto3.docs.docstring, boto3.utils, botocore, logging
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/resources/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.595)
- **Top Global Matches:** file_cluster_12: 6.595, file_cluster_7: 8.419, file_cluster_15: 9.125
- **Magnitude:** 93.12 | **LOC:** 150 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.045; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* # Always work on a copy of meta, otherwise we would affect other # instances of the same subclass. s...
  * `__eq__` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* # Should be instances of the same resource class if other.__class__.__name__ != self.__class__.__nam...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.4)
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* # Two metas are equal if their components are all equal if other.__class__.__name__ != self.__class_...
  * `__repr__` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.045
  * `Betweenness (structural):` 0.000943 | `Closeness (structural):` 0.038462
  * `Imports (Out-Degree: 1):` boto3, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/dynamodb/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.573)
- **Top Global Matches:** file_cluster_12: 6.573, file_cluster_7: 8.613, file_cluster_16: 8.648
- **Magnitude:** 82.88 | **LOC:** 168 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.197; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Guard Balance (formerly Safety Score) (67.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_extract_pkey_values` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `_remove_dup_pkeys_request_if_any` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `__exit__` **(Parameter Forwarders)** (Impact: 4.7)
    * *Intent:* # When we exit, we need to keep flushing whatever's left # until there's nothing left in our items b...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 4.2)
  * `_add_request_and_process` **(Encapsulated Accessors)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.197
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` logging
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boto3-1.42.83/boto3/docs/subresource.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.673)
- **Top Global Matches:** file_cluster_12: 7.673, file_cluster_9: 8.078, file_cluster_15: 9.666
- **Magnitude:** 79.02 | **LOC:** 146 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 16.366; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `document_sub_resource` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `document_sub_resources` **(Many-Argument Workhorses)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.366
  * `Betweenness (structural):` 0.001357 | `Closeness (structural):` 0.083104
  * `Imports (Out-Degree: 2):` boto3.docs.base, boto3.docs.utils, botocore, botocore.docs.bcdoc.restdoc, botocore.utils, os
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/waiter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.013)
- **Top Global Matches:** file_cluster_12: 7.013, file_cluster_16: 7.043, file_cluster_2: 7.387
- **Magnitude:** 49.48 | **LOC:** 131 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 16.366; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `document_resource_waiter` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `document_resource_waiters` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.366
  * `Betweenness (structural):` 0.001357 | `Closeness (structural):` 0.083104
  * `Imports (Out-Degree: 2):` boto3.docs.base, boto3.docs.utils, botocore, botocore.docs.bcdoc.restdoc, botocore.docs.method, botocore.utils, os
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.373)
- **Top Global Matches:** file_cluster_13: 6.373, file_cluster_16: 7.073, file_cluster_2: 8.06
- **Magnitude:** 47.76 | **LOC:** 52 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 36.242; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.2%), Complexity Load (formerly Cognitive Load) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.3)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.2)
  * `class_name` **(Annotated & Test Methods)** (Impact: 3.1)
  * `class_name` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.242
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.108173
  * `Imports (Out-Degree: 0):` botocore.compat
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/docs/method.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.552)
- **Top Global Matches:** file_cluster_16: 6.552, file_cluster_2: 6.93, file_cluster_15: 7.265
- **Magnitude:** 44.76 | **LOC:** 78 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 20.472; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `document_model_driven_resource_method` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `_method_returns_resource_list` **(Encapsulated Accessors)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.472
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.079268
  * `Imports (Out-Degree: 0):` botocore.docs.method
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `boto3-1.42.83/boto3/compat.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.065)
- **Top Global Matches:** file_cluster_11: 6.065, file_cluster_15: 6.967, file_cluster_2: 7.342
- **Magnitude:** 44.4 | **LOC:** 98 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 49.229; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_append_mode` **(Defensive Guards)** (Impact: 4.5)
  * `rename_file` **(Defensive Guards)** (Impact: 4.0)
  * `_warn_deprecated_python` **(I/O & Config Routines)** (Impact: 3.2)
    * *Intent:* """Use this template for future deprecation campaigns as needed."""
  * `filter_python_deprecation_warnings` **(Interface Declarations)** (Impact: 1.6)
    * *Intent:* """ Invoking this filter acknowledges your runtime will soon be deprecated at which time you will st...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.229
  * `Betweenness (structural):` 0.001131 | `Closeness (structural):` 0.125874
  * `Imports (Out-Degree: 1):` boto3.exceptions, collections.abc, errno, os, s3transfer.manager, socket, sys, warnings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `boto3-1.42.83/boto3/docs/waiter.py` (PYTHON) | Magnitude: 49.48 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Variable Declarations (core_var_decl: 34), snake_case Names (design_snake_case: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `boto3-1.42.83/boto3/utils.py` (PYTHON) | Magnitude: 32.36 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 9), Public / Exported Surface (api: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `boto3-1.42.83/boto3/resources/factory.py` -> **Severity: 2.715** (Bridge: 0.0271 * Flux: 99.9986%)
- `boto3-1.42.83/boto3/session.py` -> **Severity: 2.365** (Bridge: 0.0238 * Flux: 99.5559%)
- `boto3-1.42.83/boto3/docs/service.py` -> **Severity: 1.452** (Bridge: 0.0145 * Flux: 99.9998%)
- `boto3-1.42.83/boto3/__init__.py` -> **Severity: 1.074** (Bridge: 0.0107 * Flux: 99.9665%)
- `boto3-1.42.83/boto3/docs/__init__.py` -> **Severity: 0.77** (Bridge: 0.0077 * Flux: 99.6316%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `boto3-1.42.83/boto3/exceptions.py` -> **Severity: 10.671** (Embedded: 0.1947 * Error Risk: 54.8044%)
- `boto3-1.42.83/boto3/docs/utils.py` -> **Severity: 9.025** (Embedded: 0.1323 * Error Risk: 68.201%)
- `boto3-1.42.83/boto3/docs/base.py` -> **Severity: 7.594** (Embedded: 0.1082 * Error Risk: 70.2063%)
- `boto3-1.42.83/boto3/compat.py` -> **Severity: 7.584** (Embedded: 0.1259 * Error Risk: 60.2526%)
- `boto3-1.42.83/boto3/utils.py` -> **Severity: 6.506** (Embedded: 0.1131 * Error Risk: 57.5141%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `boto3-1.42.83/boto3/exceptions.py` -> **Severity: 10876.8** (Blast Radius: 108.768 * Doc Risk: 100.0%)
- `boto3-1.42.83/boto3/docs/utils.py` -> **Severity: 4752.986** (Blast Radius: 52.533 * Doc Risk: 90.4762%)
- `boto3-1.42.83/boto3/docs/base.py` -> **Severity: 3624.2** (Blast Radius: 36.242 * Doc Risk: 100.0%)
- `boto3-1.42.83/boto3/utils.py` -> **Severity: 2888.7** (Blast Radius: 28.887 * Doc Risk: 100.0%)
- `boto3-1.42.83/boto3/compat.py` -> **Severity: 2461.45** (Blast Radius: 49.229 * Doc Risk: 50.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1032 call pairs -- scoped 34.4%, unique 0.0%, ambiguous 2.2%, external 63.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1032 | 34.4% | 0.0% | 2.2% | 63.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 35 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `boto3-1.42.83/boto3/session.py` | 4 | 4 | 6 |
| `boto3-1.42.83/boto3/utils.py` | 4 | 9 | 4 |
| `boto3-1.42.83/boto3/resources/model.py` | 3 | 6 | 15 |
| `boto3-1.42.83/boto3/resources/params.py` | 3 | 5 | 8 |
| `boto3-1.42.83/boto3/resources/response.py` | 3 | 4 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| botocore | 22 | 45 | 0 |
| jmespath | 3 | 3 | 0 |
| s3transfer | 3 | 7 | 0 |
| awscrt | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |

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
