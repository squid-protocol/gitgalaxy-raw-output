# ARCHITECTURAL_BRIEF: defusedxml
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
- **Scope:** 45 analyzed artifact(s), 3247 LOC.
- **Load-bearing artifact:** `defusedxml-0.7.1/defusedxml/common.py` -- 8 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `defusedxml-0.7.1/tests.py` -- pulls in 14 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `defusedxml-0.7.1/README.html` at magnitude 658.7 (structural weight, not risk).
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
| Total Artifacts | 55 |
| Analyzed Artifacts (Scanned) | 45 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 10 |
| Total LOC | 3247 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1452 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4778 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.383 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 17 | 1264 | 37.8% |
| XML | 10 | 0 | 22.2% |
| PLAINTEXT | 7 | 0 | 15.6% |
| RUBY | 3 | 23 | 6.7% |
| MARKDOWN | 2 | 0 | 4.4% |
| YAML | 1 | 35 | 2.2% |
| MAKEFILE | 1 | 41 | 2.2% |
| HTML | 1 | 1430 | 2.2% |
| PERL | 1 | 7 | 2.2% |
| PHP | 1 | 7 | 2.2% |
| CSS | 1 | 440 | 2.2% |

## 4.1 SOURCE ENCODINGS
All 45 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 58%, Parameter Forwarders Files 20%, Declarative / Non-Code 9%, Many-Argument Workhorses Files 7%, Large Core Modules 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 36 | 80.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 20.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 10*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.xml`: 1x Excluded (Saturation: Line 2 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 82.1 | 16.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.5 | 39.3 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.8 | 11.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 6.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 66.7 | 15.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.8 | 2.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.4 | 40.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 2.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27 | 6 | 1 | `defusedxml-0.7.1/tests.py` |
| cleanup | 33 | 9 | 2 | `defusedxml-0.7.1/tests.py` |
| guards | 39 | 7 | 4 | `defusedxml-0.7.1/tests.py` |
| danger | 49 | 14 | 4 | `defusedxml-0.7.1/defusedxml/xmlrpc.py` |
| concurrency | 3 | 1 | 0 | `defusedxml-0.7.1/defusedxml/lxml.py` |
| connectivity | 276 | 17 | 11 | `defusedxml-0.7.1/README.html` |
| io | 349 | 12 | 3 | `defusedxml-0.7.1/README.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 21 | 4 | 0 | `defusedxml-0.7.1/tests.py` |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 2 | 0 | `defusedxml-0.7.1/Makefile` |
| regex | 1 | 1 | 0 | `defusedxml-0.7.1/Makefile` |
| events | 0 | 0 | 0 | - |
| tests | 131 | 1 | 0 | `defusedxml-0.7.1/tests.py` |
| docs | 36 | 16 | 3 | `defusedxml-0.7.1/defusedxml/common.py` |
| debt | 23 | 12 | 1 | `defusedxml-0.7.1/README.html` |
| mutation | 1032 | 24 | 56 | `defusedxml-0.7.1/README.html` |
| dead_code | 39 | 7 | 2 | `defusedxml-0.7.1/tests.py` |
| credential | 3 | 1 | 0 | `defusedxml-0.7.1/README.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 73 | 1 | 0 | `defusedxml-0.7.1/README.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `defusedxml-0.7.1/README.html` (Hits: 324)
- `defusedxml-0.7.1/defusedxml/xmlrpc.py` (Hits: 6)
- `defusedxml-0.7.1/setup.py` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **common.py** (`defusedxml-0.7.1/defusedxml/common.py`) — 8 inbound connections
2. **ElementTree.py** (`defusedxml-0.7.1/defusedxml/ElementTree.py`) — 3 inbound connections
3. **expatreader.py** (`defusedxml-0.7.1/defusedxml/expatreader.py`) — 3 inbound connections
4. **pulldom.py** (`defusedxml-0.7.1/defusedxml/pulldom.py`) — 3 inbound connections
5. **sax.py** (`defusedxml-0.7.1/defusedxml/sax.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **tests.py** (`defusedxml-0.7.1/tests.py`) — 14 outbound dependencies
2. **__init__.py** (`defusedxml-0.7.1/defusedxml/__init__.py`) — 11 outbound dependencies
3. **xmlrpc.py** (`defusedxml-0.7.1/defusedxml/xmlrpc.py`) — 7 outbound dependencies
4. **ElementTree.py** (`defusedxml-0.7.1/defusedxml/ElementTree.py`) — 6 outbound dependencies
5. **cElementTree.py** (`defusedxml-0.7.1/defusedxml/cElementTree.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/ElementTree.py`) -> Impact: **27.3** | LOC: 37
- `check_docinfo` **(Compute Cores)** (@ `defusedxml-0.7.1/defusedxml/lxml.py`) -> Impact: **19.0** | LOC: 20
  * *Intent:* """Check docinfo of an element tree for DTD and entity declarations The check for entity declarations needs lxml 3 or newer. lxml 2.x does not support...
- `__init__` **(Compute Cores)** (@ `defusedxml-0.7.1/defusedxml/xmlrpc.py`) -> Impact: **14.8** | LOC: 16
  * *Intent:* # response doesn't support tell() and read(), required by # GzipFile if not gzip: # pragma: no cover raise NotImplementedError self.limit = limit = li...
- `parse` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/expatbuilder.py`) -> Impact: **13.3** | LOC: 22
  * *Intent:* """Parse a document, returning the resulting Document node. 'file' may be either a file name or an open file object. """
- `defused_gzip_decode` **(Defensive Guards)** (@ `defusedxml-0.7.1/defusedxml/xmlrpc.py`) -> Impact: **13.3** | LOC: 23
  * *Intent:* """gzip encoded data -> unencoded data Decode data using the gzip content encoding as described in RFC 1952 """
- `parse` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/minidom.py`) -> Impact: **11.7** | LOC: 23
- `__init__` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/xmlrpc.py`) -> Impact: **10.4** | LOC: 13
- `_generate_etree_functions` **(Stateful Encapsulated Methods)** (@ `defusedxml-0.7.1/defusedxml/common.py`) -> Impact: **8.8** | LOC: 42
  * *Intent:* """Factory for functions needed by etree, dependent on whether cElementTree or ElementTree is used."""
- `parseString` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/minidom.py`) -> Impact: **8.4** | LOC: 22
- `parseString` **(Many-Argument Workhorses)** (@ `defusedxml-0.7.1/defusedxml/expatbuilder.py`) -> Impact: **8.0** | LOC: 14

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `defusedxml-0.7.1` | 10 | 1104.03 | 8.58% | 28.55% |
| `defusedxml-0.7.1/defusedxml` | 11 | 830.96 | 36.54% | 0.0% |
| `defusedxml-0.7.1/other` | 10 | 170.9 | 11.38% | 13.73% |
| `defusedxml-0.7.1/xmltestdata` | 10 | 105.2 | 0.0% | 0.0% |
| `defusedxml-0.7.1/.github/workflows` | 1 | 5.0 | 0.0% | 0.0% |
| `defusedxml-0.7.1/defusedxml.egg-info` | 3 | 3.08 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `defusedxml-0.7.1/tests.py` -> **99.7732%** Exposure
- `defusedxml-0.7.1/other/python_external.py` -> **99.593%** Exposure
- `defusedxml-0.7.1/setup.py` -> **95.0478%** Exposure
- `defusedxml-0.7.1/Makefile` -> **81.7574%** Exposure
- `defusedxml-0.7.1/other/ruby-libxml.rb` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `defusedxml-0.7.1/defusedxml/ElementTree.py` -> **100.0%** Exposure
- `defusedxml-0.7.1/defusedxml/expatbuilder.py` -> **100.0%** Exposure
- `defusedxml-0.7.1/defusedxml/lxml.py` -> **100.0%** Exposure
- `defusedxml-0.7.1/defusedxml/pulldom.py` -> **100.0%** Exposure
- `defusedxml-0.7.1/defusedxml/xmlrpc.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `defusedxml-0.7.1/tests.py` -> **24** Orphaned Functions | **0** Duplicates
- `defusedxml-0.7.1/other/python_external.py` -> **4** Orphaned Functions | **0** Duplicates
- `defusedxml-0.7.1/setup.py` -> **3** Orphaned Functions | **0** Duplicates
- `defusedxml-0.7.1/Makefile` -> **2** Orphaned Functions | **0** Duplicates
- `defusedxml-0.7.1/other/ruby-libxml.rb` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `77` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `defusedxml-0.7.1/README.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.318)
- **Top Global Matches:** file_cluster_13: 5.318, file_cluster_2: 6.366, file_cluster_17: 7.206
- **Magnitude:** 658.7 | **LOC:** 1445 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.3%), Debt Markers (formerly Tech Debt) (8.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 173`
* *Risk/State:* TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 324`, Public / Exported Surface `api: 124`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/tests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.246)
- **Top Global Matches:** file_cluster_15: 7.246, file_cluster_12: 7.654, file_cluster_13: 8.729
- **Magnitude:** 369.26 | **LOC:** 567 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 15.995; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (82.1%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_response` **(Compute Cores)** (Impact: 7.2)
  * `parse` **(Compute Cores)** (Impact: 6.4)
  * `parseString` **(Compute Cores)** (Impact: 6.4)
  * `test_external_file_ref` **(Defensive Guards)** (Impact: 4.7)
  * `test_dtd_with_external_ref` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 115`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 62`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 131`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` __future__, defusedxml, defusedxml.common, gzip, io, lxml.etree, os, pyexpat...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/defusedxml/xmlrpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.957)
- **Top Global Matches:** file_cluster_15: 5.957, file_cluster_11: 7.441, file_cluster_16: 8.437
- **Magnitude:** 178.32 | **LOC:** 154 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 20.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.1%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* # response doesn't support tell() and read(), required by # GzipFile if not gzip: # pragma: no cover...
  * `defused_gzip_decode` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """gzip encoded data -> unencoded data Decode data using the gzip content encoding as described in R...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `read` **(Compute Cores)** (Impact: 7.5)
  * `defused_entity_decl` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 11`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.277
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.051136
  * `Imports (Out-Degree: 1):` .common, __future__, gzip, io, xmlrpc, xmlrpc.client, xmlrpclib
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/lxml.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.261)
- **Top Global Matches:** file_cluster_15: 5.261, file_cluster_16: 6.147, file_cluster_11: 7.569
- **Magnitude:** 147.18 | **LOC:** 154 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 17.354; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_docinfo` **(Compute Cores)** (Impact: 19.0)
    * *Intent:* """Check docinfo of an element tree for DTD and entity declarations The check for entity declaration...
  * `_filter` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `parse` **(Parameter Forwarders)** (Impact: 5.2)
  * `fromstring` **(Parameter Forwarders)** (Impact: 5.2)
  * `createDefaultParser` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.354
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022727
  * `Imports (Out-Degree: 1):` .common, __future__, lxml, threading, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/ElementTree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.702)
- **Top Global Matches:** file_cluster_15: 5.702, file_cluster_16: 7.442, file_cluster_2: 7.893
- **Magnitude:** 124.12 | **LOC:** 155 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 28.895; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.9%), Complexity Load (formerly Cognitive Load) (70.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 27.3)
  * `_get_py3_cls` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* """Python 3.3 hides the pure Python code but defusedxml requires it. The code is based on test.suppo...
  * `defused_entity_decl` **(Parameter Forwarders)** (Impact: 3.2)
  * `defused_unparsed_entity_decl` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* # expat 1.2 raise EntitiesForbidden(name, None, base, sysid, pubid, notation_name) # pragma: no cove...
  * `defused_start_doctype_decl` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.895
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.072727
  * `Imports (Out-Degree: 1):` .common, __future__, importlib, sys, warnings, xml.etree.ElementTree
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/expatbuilder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.983)
- **Top Global Matches:** file_cluster_15: 4.983, file_cluster_11: 7.649, file_cluster_16: 7.722
- **Magnitude:** 107.26 | **LOC:** 108 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 27.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.7%), Connectivity (formerly Api Exposure) (66.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* """Parse a document, returning the resulting Document node. 'file' may be either a file name or an o...
  * `parseString` **(Many-Argument Workhorses)** (Impact: 8.0)
  * `install` **(Compute Cores)** (Impact: 7.5)
  * `install` **(Parameter Forwarders)** (Impact: 3.7)
  * `defused_entity_decl` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 18`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.536
  * `Betweenness (structural):` 0.000529 | `Closeness (structural):` 0.060606
  * `Imports (Out-Degree: 1):` .common, __future__, xml.dom.expatbuilder
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.989)
- **Top Global Matches:** file_cluster_15: 5.989, file_cluster_16: 7.034, file_cluster_11: 7.829
- **Magnitude:** 89.54 | **LOC:** 130 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 158.484; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Connectivity (formerly Api Exposure) (62.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_etree_functions` **(Stateful Encapsulated Methods)** (Impact: 8.8)
    * *Intent:* """Factory for functions needed by etree, dependent on whether cElementTree or ElementTree is used."...
  * `_apply_defusing` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `iterparse` **(Many-Argument Workhorses)** (Impact: 6.1)
  * `parse` **(Parameter Forwarders)** (Impact: 5.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 158.484
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.192513
  * `Imports (Out-Degree: 0):` sys, xml.parsers.expat
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/expatreader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.98)
- **Top Global Matches:** file_cluster_15: 4.98, file_cluster_11: 7.544, file_cluster_2: 7.754
- **Magnitude:** 49.98 | **LOC:** 62 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 58.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (64.7%), Guard Balance (formerly Safety Score) (63.0%), Complexity Load (formerly Cognitive Load) (50.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reset` **(Compute Cores)** (Impact: 6.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.2)
  * `defused_entity_decl` **(Parameter Forwarders)** (Impact: 3.2)
  * `defused_unparsed_entity_decl` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* # expat 1.2 raise EntitiesForbidden(name, None, base, sysid, pubid, notation_name) # pragma: no cove...
  * `defused_start_doctype_decl` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 58.392
  * `Betweenness (structural):` 0.001057 | `Closeness (structural):` 0.081818
  * `Imports (Out-Degree: 1):` .common, __future__, xml.sax.expatreader
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/other/python_external.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.676)
- **Top Global Matches:** file_cluster_12: 6.676, file_cluster_7: 8.118, file_cluster_15: 8.735
- **Magnitude:** 39.6 | **LOC:** 63 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 15.995; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Guard Balance (formerly Safety Score) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startElement` **(Compute Cores)** (Impact: 6.2)
  * `weatherResponse` **(Compute Cores)** (Impact: 4.6)
  * `characters` **(Parameter Forwarders)** (Impact: 3.6)
  * `endElement` **(Parameter Forwarders)** (Impact: 1.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, xml.sax
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/defusedxml/pulldom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.445)
- **Top Global Matches:** file_cluster_2: 6.445, file_cluster_15: 6.464, file_cluster_11: 7.32
- **Magnitude:** 38.86 | **LOC:** 42 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 28.895; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `parseString` **(Many-Argument Workhorses)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.895
  * `Betweenness (structural):` 0.001057 | `Closeness (structural):` 0.072727
  * `Imports (Out-Degree: 1):` .sax, __future__, xml.dom.pulldom
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/other/exploit_webdav.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.46)
- **Top Global Matches:** file_cluster_2: 5.46, file_cluster_17: 6.676, file_cluster_13: 7.124
- **Magnitude:** 38.4 | **LOC:** 43 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 15.995; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, base64, httplib, sys, urlparse
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/other/exploit_xmlrpc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.863)
- **Top Global Matches:** file_cluster_2: 5.863, file_cluster_17: 7.05, file_cluster_13: 7.493
- **Magnitude:** 30.32 | **LOC:** 43 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 15.995; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, sys, urllib2
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/defusedxml/sax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.125)
- **Top Global Matches:** file_cluster_12: 6.125, file_cluster_7: 8.092, file_cluster_15: 8.237
- **Magnitude:** 30.14 | **LOC:** 61 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 44.839; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseString` **(Many-Argument Workhorses)** (Impact: 6.4)
  * `parse` **(Many-Argument Workhorses)** (Impact: 3.4)
  * `make_parser` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.839
  * `Betweenness (structural):` 0.001586 | `Closeness (structural):` 0.081169
  * `Imports (Out-Degree: 1):` .expatreader, __future__, io, xml.sax
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/minidom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.343)
- **Top Global Matches:** file_cluster_15: 6.343, file_cluster_2: 6.452, file_cluster_16: 7.299
- **Magnitude:** 24.06 | **LOC:** 64 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 20.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (30.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `parseString` **(Many-Argument Workhorses)** (Impact: 8.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.277
  * `Betweenness (structural):` 0.000264 | `Closeness (structural):` 0.051136
  * `Imports (Out-Degree: 2):` .expatbuilder, .pulldom, __future__, xml.dom.minidom
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.333)
- **Top Global Matches:** file_cluster_7: 7.333, file_cluster_14: 9.546, file_cluster_12: 9.771
- **Magnitude:** 22.52 | **LOC:** 57 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `black` **(I/O & Config Routines)** (Impact: 2.1)
  * `README.md` **(I/O & Config Routines)** (Impact: 1.2)
  * `README.html` **(I/O & Config Routines)** (Impact: 1.2)
  * `clean` **(I/O & Config Routines)** (Impact: 1.2)
  * `distclean` **(I/O & Config Routines)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/defusedxml/cElementTree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.22)
- **Top Global Matches:** file_cluster_2: 3.22, file_cluster_17: 4.567, file_cluster_13: 5.251
- **Magnitude:** 21.82 | **LOC:** 63 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 20.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (19.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.277
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.051136
  * `Imports (Out-Degree: 2):` .ElementTree, .common, __future__, warnings, xml.etree.ElementTree, xml.etree.cElementTree
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/defusedxml/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.406)
- **Top Global Matches:** file_cluster_12: 9.406, file_cluster_7: 10.575, file_cluster_2: 11.241
- **Magnitude:** 19.68 | **LOC:** 68 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 30.95; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (31.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defuse_stdlib` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* """Monkey patch and defuse all stdlib packages :warning: The monkey patch is an EXPERIMETNAL feature...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.95
  * `Betweenness (structural):` 0.005021 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 9):` .ElementTree, .cElementTree, .common, .expatbuilder, .expatreader, .minidom, .pulldom, .sax...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `defusedxml-0.7.1/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 16.7 | **LOC:** 835 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/other/perl.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.906)
- **Top Global Matches:** file_cluster_2: 3.906, file_cluster_17: 5.463, file_cluster_13: 6.127
- **Magnitude:** 16.64 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 15.995; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Data::Dumper, XML::Simple
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/other/php.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.474)
- **Top Global Matches:** file_cluster_2: 6.474, file_cluster_17: 7.957, file_cluster_15: 8.743
- **Magnitude:** 16.64 | **LOC:** 17 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Dead Code Surface (formerly Dead Code) (64.6%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 3`, Commented-Out Code `dead_code: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/README.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 16.18 | **LOC:** 809 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_12: 6.907, file_cluster_7: 7.178, file_cluster_5: 9.566
- **Magnitude:** 14.7 | **LOC:** 67 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 15.995; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.0%), Mutation Surface (formerly State Flux) (77.5%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Parameter Forwarders)** (Impact: 1.6)
  * `initialize_options` **(Parameter Forwarders)** (Impact: 1.5)
  * `finalize_options` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, defusedxml, distutils.core, setuptools, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/other/python_genshi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.902)
- **Top Global Matches:** file_cluster_2: 6.902, file_cluster_17: 7.756, file_cluster_13: 8.026
- **Magnitude:** 14.64 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 15.995; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` genshi.input, pprint, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/xmltestdata/cyclic.xml` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defusedxml-0.7.1/xmltestdata/dtd.xml` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `defusedxml-0.7.1/defusedxml/minidom.py` (PYTHON) | Magnitude: 24.06 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `defusedxml-0.7.1/defusedxml/pulldom.py` (PYTHON) | Magnitude: 38.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `defusedxml-0.7.1/defusedxml/__init__.py` -> **Severity: 0.502** (Bridge: 0.005 * Flux: 99.9665%)
- `defusedxml-0.7.1/defusedxml/sax.py` -> **Severity: 0.159** (Bridge: 0.0016 * Flux: 99.9932%)
- `defusedxml-0.7.1/defusedxml/expatreader.py` -> **Severity: 0.106** (Bridge: 0.0011 * Flux: 99.9997%)
- `defusedxml-0.7.1/defusedxml/pulldom.py` -> **Severity: 0.106** (Bridge: 0.0011 * Flux: 100.0%)
- `defusedxml-0.7.1/defusedxml/expatbuilder.py` -> **Severity: 0.053** (Bridge: 0.0005 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `defusedxml-0.7.1/defusedxml/common.py` -> **Severity: 12.055** (Embedded: 0.1925 * Error Risk: 62.6186%)
- `defusedxml-0.7.1/defusedxml/ElementTree.py` -> **Severity: 5.375** (Embedded: 0.0727 * Error Risk: 73.9095%)
- `defusedxml-0.7.1/defusedxml/expatreader.py` -> **Severity: 5.153** (Embedded: 0.0818 * Error Risk: 62.9816%)
- `defusedxml-0.7.1/defusedxml/sax.py` -> **Severity: 5.069** (Embedded: 0.0812 * Error Risk: 62.4472%)
- `defusedxml-0.7.1/defusedxml/pulldom.py` -> **Severity: 4.873** (Embedded: 0.0727 * Error Risk: 67.0085%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `defusedxml-0.7.1/defusedxml/common.py` -> **Severity: 14407.638** (Blast Radius: 158.484 * Doc Risk: 90.9091%)
- `defusedxml-0.7.1/defusedxml/expatreader.py` -> **Severity: 5839.2** (Blast Radius: 58.392 * Doc Risk: 100.0%)
- `defusedxml-0.7.1/defusedxml/sax.py` -> **Severity: 4483.9** (Blast Radius: 44.839 * Doc Risk: 100.0%)
- `defusedxml-0.7.1/defusedxml/pulldom.py` -> **Severity: 2889.5** (Blast Radius: 28.895 * Doc Risk: 100.0%)
- `defusedxml-0.7.1/defusedxml/ElementTree.py` -> **Severity: 2626.818** (Blast Radius: 28.895 * Doc Risk: 90.9091%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 362 call pairs -- scoped 24.9%, unique 0.0%, ambiguous 10.8%, external 64.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 347 | 25.6% | 0.0% | 11.2% | 63.1% |
| ruby | 15 | 6.7% | 0.0% | 0.0% | 93.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 16 source files by call graph, 0 headers by include count, 29 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `defusedxml-0.7.1/defusedxml/common.py` | 7 | 18 | 2 |
| `defusedxml-0.7.1/defusedxml/xmlrpc.py` | 7 | 11 | 11 |
| `defusedxml-0.7.1/defusedxml/expatreader.py` | 2 | 3 | 4 |
| `defusedxml-0.7.1/defusedxml/ElementTree.py` | 1 | 3 | 0 |
| `defusedxml-0.7.1/defusedxml/__init__.py` | 1 | 0 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| genshi | 1 | 1 | 0 |
| httplib | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| urllib2 | 1 | 1 | 0 |
| urlparse | 1 | 1 | 0 |
| xmlrpclib | 1 | 1 | 0 |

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
