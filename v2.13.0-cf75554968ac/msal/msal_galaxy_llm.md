# ARCHITECTURAL_BRIEF: msal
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
- **Scope:** 53 analyzed artifact(s), 9038 LOC.
- **Load-bearing artifact:** `msal-1.35.1/msal/application.py` -- 10 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `msal-1.35.1/msal/application.py` -- pulls in 33 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `msal-1.35.1/msal/application.py` at magnitude 1557.9 (structural weight, not risk).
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
| Total Artifacts | 57 |
| Analyzed Artifacts (Scanned) | 53 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 9038 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4133 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1795 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9423 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 48 | 9038 | 90.6% |
| PLAINTEXT | 4 | 0 | 7.5% |
| MARKDOWN | 1 | 0 | 1.9% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 49 |
| utf-8 | bom | 4 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 30%, Large Core Modules (3) 17%, Data / Markup / Trivial 15%, Encapsulated Accessors Files 13%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 48 | 90.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 9.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (Saturation: Line 42 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 71.1 | 22.5 | 16.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.1 | 52.3 | 53.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 36.0 | 2.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 61.1 | 17.9 | 12.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 57.3 | 2.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.2 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 75.5 | 92.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 185 | 29 | 9 | `msal-1.35.1/msal/application.py` |
| cleanup | 108 | 26 | 7 | `msal-1.35.1/tests/test_authority.py` |
| guards | 461 | 35 | 30 | `msal-1.35.1/msal/application.py` |
| danger | 168 | 34 | 8 | `msal-1.35.1/msal/application.py` |
| concurrency | 23 | 8 | 2 | `msal-1.35.1/tests/test_individual_cache.py` |
| connectivity | 638 | 44 | 24 | `msal-1.35.1/tests/test_application.py` |
| io | 53 | 13 | 4 | `msal-1.35.1/msal/__main__.py` |
| crypto | 11 | 7 | 1 | `msal-1.35.1/msal/application.py` |
| ipc | 3 | 1 | 0 | `msal-1.35.1/msal/oauth2cli/authcode.py` |
| time | 39 | 16 | 3 | `msal-1.35.1/msal/individual_cache.py` |
| serialization | 102 | 24 | 4 | `msal-1.35.1/tests/test_application.py` |
| regex | 4 | 4 | 0 | `msal-1.35.1/msal/application.py` |
| events | 149 | 22 | 8 | `msal-1.35.1/tests/test_authcode.py` |
| tests | 1041 | 23 | 46 | `msal-1.35.1/tests/test_application.py` |
| docs | 331 | 30 | 12 | `msal-1.35.1/msal/application.py` |
| debt | 71 | 15 | 4 | `msal-1.35.1/msal/__main__.py` |
| mutation | 4380 | 45 | 160 | `msal-1.35.1/msal/application.py` |
| dead_code | 209 | 21 | 12 | `msal-1.35.1/tests/test_authority.py` |
| credential | 16 | 7 | 2 | `msal-1.35.1/tests/test_application.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `msal-1.35.1/msal/__main__.py` (Hits: 10)
- `msal-1.35.1/tests/test_e2e.py` (Hits: 7)
- `msal-1.35.1/msal/oauth2cli/authcode.py` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **application.py** (`msal-1.35.1/msal/application.py`) — 10 inbound connections
2. **oidc.py** (`msal-1.35.1/msal/oauth2cli/oidc.py`) — 10 inbound connections
3. **token_cache.py** (`msal-1.35.1/msal/token_cache.py`) — 9 inbound connections
4. **__init__.py** (`msal-1.35.1/msal/__init__.py`) — 8 inbound connections
5. **authcode.py** (`msal-1.35.1/msal/oauth2cli/authcode.py`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **application.py** (`msal-1.35.1/msal/application.py`) — 33 outbound dependencies
2. **authcode.py** (`msal-1.35.1/msal/oauth2cli/authcode.py`) — 21 outbound dependencies
3. **test_e2e.py** (`msal-1.35.1/tests/test_e2e.py`) — 20 outbound dependencies
4. **oauth2.py** (`msal-1.35.1/msal/oauth2cli/oauth2.py`) — 16 outbound dependencies
5. **test_mi.py** (`msal-1.35.1/tests/test_mi.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/application.py`) -> Impact: **114.9** | LOC: 422
- `_acquire_token_silent_from_cache_and_possibly_refresh_it` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/application.py`) -> Impact: **111.7** | LOC: 112
- `_acquire_token_interactive_via_broker` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/application.py`) -> Impact: **83.8** | LOC: 89
- `acquire_token_interactive` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/application.py`) -> Impact: **71.4** | LOC: 189
- `_build_client` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/application.py`) -> Impact: **66.5** | LOC: 122
- `_signin_interactively` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/broker.py`) -> Impact: **54.7** | LOC: 54
- `__add` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/token_cache.py`) -> Impact: **51.6** | LOC: 113
  * *Intent:* # event typically contains: client_id, scope, token_endpoint, # response, params, data, grant_type environment = realm = None if "token_endpoint" in e...
- `search` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/token_cache.py`) -> Impact: **46.4** | LOC: 46
  * *Intent:* """Returns a generator of matching entries. It is O(1) for AT hits, and O(n) for other types. Note that it holds a lock during the entire search. """
- `__init__` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/oauth2cli/oauth2.py`) -> Impact: **45.3** | LOC: 112
- `_get_auth_response` **(Many-Argument Workhorses)** (@ `msal-1.35.1/msal/oauth2cli/authcode.py`) -> Impact: **43.1** | LOC: 67

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `msal-1.35.1/msal` | 18 | 3737.88 | 37.12% | 4.86% |
| `msal-1.35.1/tests` | 23 | 2796.12 | 10.31% | 0.0% |
| `msal-1.35.1/msal/oauth2cli` | 6 | 1265.92 | 29.38% | 3.24% |
| `msal-1.35.1` | 2 | 14.04 | 0.0% | 0.0% |
| `msal-1.35.1/msal.egg-info` | 4 | 4.12 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `msal-1.35.1/msal/throttled_http_client.py` -> **35.9641%** Exposure
- `msal-1.35.1/msal/__main__.py` -> **11.9734%** Exposure
- `msal-1.35.1/msal/managed_identity.py` -> **11.2905%** Exposure
- `msal-1.35.1/msal/oauth2cli/oauth2.py` -> **10.3702%** Exposure
- `msal-1.35.1/msal/application.py` -> **10.1797%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `msal-1.35.1/msal/authority.py` -> **100.0%** Exposure
- `msal-1.35.1/msal/cloudshell.py` -> **100.0%** Exposure
- `msal-1.35.1/msal/individual_cache.py` -> **100.0%** Exposure
- `msal-1.35.1/msal/oauth2cli/assertion.py` -> **100.0%** Exposure
- `msal-1.35.1/msal/oauth2cli/authcode.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `msal-1.35.1/tests/test_authority.py` -> **51** Orphaned Functions | **6** Duplicates
- `msal-1.35.1/tests/test_application.py` -> **49** Orphaned Functions | **6** Duplicates
- `msal-1.35.1/tests/test_mi.py` -> **25** Orphaned Functions | **2** Duplicates
- `msal-1.35.1/tests/test_e2e_manual.py` -> **13** Orphaned Functions | **2** Duplicates
- `msal-1.35.1/tests/test_client.py` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `msal-1.35.1/tests/test_oidc.py` -> **99.9995%** Exposure
- `msal-1.35.1/tests/test_optional_thumbprint.py` -> **99.9295%** Exposure
- `msal-1.35.1/tests/test_application.py` -> **87.4832%** Exposure
- `msal-1.35.1/msal/application.py` -> **75.9921%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `283` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `msal-1.35.1/msal/application.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.681)
- **Top Global Matches:** file_cluster_4: 4.681, file_cluster_6: 9.417, file_cluster_16: 11.07
- **Magnitude:** 1557.9 | **LOC:** 2556 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **33**; blast radius 30.258; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Credential Material (formerly Secrets Risk) (76.0%), Guard Balance (formerly Safety Score) (66.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 114.9)
  * `_acquire_token_silent_from_cache_and_possibly_refresh_it` **(Many-Argument Workhorses)** (Impact: 111.7)
  * `_acquire_token_interactive_via_broker` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `acquire_token_interactive` **(Many-Argument Workhorses)** (Impact: 71.4)
  * `_build_client` **(Many-Argument Workhorses)** (Impact: 66.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 145 instances
* *State Mutation (weighted view):* 538
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 183`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 248`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 118`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.258
  * `Betweenness (structural):` 0.069972 | `Closeness (structural):` 0.203125
  * `Imports (Out-Degree: 16):` .authority, .broker, .cloudshell, .mex, .oauth2cli, .oauth2cli.authcode, .oauth2cli.oidc, .region...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_e2e.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_15: 7.058, file_cluster_16: 7.215, file_cluster_12: 7.97
- **Magnitude:** 762.82 | **LOC:** 1496 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 10.589; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Connectivity (formerly Api Exposure) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.8%)
- **Documentation Coverage:** 62.9371% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_acquire_token_interactive` **(Many-Argument Workhorses)** (Impact: 33.3)
  * `_test_acquire_token_obo` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `assertCacheWorksForUser` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `_test_username_password` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `_test_acquire_token_by_auth_code_flow` **(Many-Argument Workhorses)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 192`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 76`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 37`, Test Assertions `test: 141`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.589
  * `Betweenness (structural):` 0.008673 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 7):` base64, dotenv, json, logging, mock, msal, msal.oauth2cli, msal.oauth2cli.authcode...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/oauth2cli/oauth2.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.331)
- **Top Global Matches:** file_cluster_16: 6.331, file_cluster_15: 7.204, file_cluster_12: 8.097
- **Magnitude:** 575.84 | **LOC:** 879 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 249.062; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `_obtain_token` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `obtain_token_by_auth_code_flow` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `_obtain_token` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `obtain_token_by_refresh_token` **(Many-Argument Workhorses)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 110`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 19`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 249.062
  * `Betweenness (structural):` 0.002702 | `Closeness (structural):` 0.270833
  * `Imports (Out-Degree: 1):` .authcode, base64, functools, hashlib, json, logging, random, requests...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_application.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.332)
- **Top Global Matches:** file_cluster_15: 7.332, file_cluster_13: 7.916, file_cluster_11: 8.726
- **Magnitude:** 564.48 | **LOC:** 929 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (87.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.0%), Complexity Load (formerly Cognitive Load) (19.0%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_maintaining_offline_state_and_sending_them` **(Compute Cores)** (Impact: 15.6)
  * `test_acquire_token_for_client` **(Parameter Forwarders)** (Impact: 7.1)
  * `mock_post` **(Parameter Forwarders)** (Impact: 7.0)
  * `mock_post` **(Parameter Forwarders)** (Impact: 7.0)
  * `mock_post` **(Parameter Forwarders)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 157`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 108`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 233`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` json, logging, msal, msal.application, msal.telemetry, sys, tests, tests.http_client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/msal/token_cache.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.325)
- **Top Global Matches:** file_cluster_4: 7.325, file_cluster_6: 7.41, file_cluster_16: 14.534
- **Magnitude:** 379.98 | **LOC:** 446 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 25.247; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.1%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 82.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__add` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* # event typically contains: client_id, scope, token_endpoint, # response, params, data, grant_type e...
  * `search` **(Many-Argument Workhorses)** (Impact: 46.4)
    * *Intent:* """Returns a generator of matching entries. It is O(1) for AT hits, and O(n) for other types. Note t...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 29.6)
  * `_is_matching` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `__parse_account` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* """Return client_info and home_account_id"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.247
  * `Betweenness (structural):` 0.005933 | `Closeness (structural):` 0.214047
  * `Imports (Out-Degree: 3):` .authority, .oauth2cli.oauth2, .oauth2cli.oidc, json, logging, threading, time, warnings
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/managed_identity.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.143)
- **Top Global Matches:** file_cluster_4: 6.143, file_cluster_12: 9.054, file_cluster_16: 9.293
- **Magnitude:** 373.92 | **LOC:** 689 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 8.943; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acquire_token_for_client` **(Many-Argument Workhorses)** (Impact: 39.1)
  * `_obtain_token` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `__init__` **(Compute Cores)** (Impact: 25.3)
  * `_obtain_token_on_arc` **(Many-Argument Workhorses)** (Impact: 20.5)
    * *Intent:* # https://learn.microsoft.com/en-us/azure/azure-arc/servers/managed-identity-authentication logger.d...
  * `_obtain_token_on_service_fabric` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.943
  * `Betweenness (structural):` 0.004713 | `Closeness (structural):` 0.101215
  * `Imports (Out-Degree: 4):` .cloudshell, .individual_cache, .throttled_http_client, .token_cache, collections, hashlib, json, logging...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_authority.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.608)
- **Top Global Matches:** file_cluster_13: 7.608, file_cluster_12: 7.926, file_cluster_15: 7.965
- **Magnitude:** 367.12 | **LOC:** 704 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (12.6%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wellknown_host_and_tenant` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* # This test makes real HTTP calls to authority endpoints. # It is intentionally network-based to val...
  * `test_new_sovereign_hosts_should_build_authority_endpoints` **(Annotated & Test Methods)** (Impact: 5.1)
  * `test_turning_off_instance_discovery_should_work_for_all_kinds_of_clouds` **(Parameter Forwarders)** (Impact: 5.0)
  * `test_known_authority_should_use_same_host_and_skip_instance_discovery` **(Annotated & Test Methods)** (Impact: 4.8)
  * `test_invalid_host_skipping_validation_can_be_turned_off` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 131`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 32`, Test Assertions `test: 173`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` mock, msal, msal.authority, os, tests, tests.http_client, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/msal/oauth2cli/authcode.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.257)
- **Top Global Matches:** file_cluster_12: 6.257, file_cluster_16: 8.653, file_cluster_15: 9.064
- **Magnitude:** 327.4 | **LOC:** 440 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **21**; blast radius 232.209; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%), Complexity Load (formerly Cognitive Load) (55.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_auth_response` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `_browse` **(Defensive Guards)** (Impact: 17.5)
    * *Intent:* """Browse uri with named browser. Default browser is customizable by $BROWSER"""
  * `get_auth_response` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* """Wait and return the auth response. Raise RuntimeError when timeout. :param str auth_uri: If provi...
  * `_process_auth_response` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* # NOTE: Don't do self.server.shutdown() here. It'll halt the server. """Process the auth response fr...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.7)
    * *Intent:* # This class has (rather than is) an _AuthCodeHttpServer, so it does not leak API """Create a Receiv...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 40 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 232.209
  * `Betweenness (structural):` 0.000905 | `Closeness (structural):` 0.254902
  * `Imports (Out-Degree: 1):` .oauth2, BaseHTTPServer, argparse, cgi, collections, html, http.server, json...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/authority.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.525)
- **Top Global Matches:** file_cluster_6: 5.525, file_cluster_4: 9.963, file_cluster_8: 15.059
- **Magnitude:** 247.0 | **LOC:** 306 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 16.106; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%), Complexity Load (formerly Cognitive Load) (55.1%)
- **Documentation Coverage:** 76.4706% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_initialize_entra_authority` **(Stateful Encapsulated Methods)** (Impact: 40.3)
  * `has_valid_issuer` **(Compute Cores)** (Impact: 25.3)
    * *Intent:* """ Returns True if the issuer from OIDC discovery is valid for this authority. An issuer is valid i...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.7)
  * `canonicalize` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* # Returns (url_parsed_result, hostname_in_lowercase, tenant) authority = urlparse(authority_or_auth_...
  * `user_realm_discovery` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* # It will typically return a dict containing "ver", "account_type", # "federation_protocol", "cloud_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.168415
  * `Imports (Out-Degree: 0):` json, logging, urllib.parse, urlparse
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/broker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.079)
- **Top Global Matches:** file_cluster_16: 6.079, file_cluster_12: 8.462, file_cluster_15: 8.549
- **Magnitude:** 242.84 | **LOC:** 292 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 12.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (58.0%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_signin_interactively` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `_convert_result` **(Stateful Encapsulated Methods)** (Impact: 23.6)
  * `_acquire_token_silently` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `_signin_silently` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `_signout_silently` **(Stateful Encapsulated Methods)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.196
  * `Betweenness (structural):` 0.000377 | `Closeness (structural):` 0.139578
  * `Imports (Out-Degree: 1):` .sku, json, logging, pymsalruntime, sys, time, uuid
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/oauth2cli/oidc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.582)
- **Top Global Matches:** file_cluster_16: 6.582, file_cluster_15: 6.757, file_cluster_11: 8.607
- **Magnitude:** 216.4 | **LOC:** 339 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **9**; blast radius 40.002; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Connectivity (formerly Api Exposure) (55.1%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_id_token` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* """Decodes and validates an id_token and returns its claims as a dictionary. ID token claims would a...
  * `obtain_token_by_auth_code_flow` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* """Validate the auth_response being redirected back, and then obtain tokens, including ID token whic...
  * `obtain_token_by_browser` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `initiate_auth_code_flow` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `obtain_token_by_authorization_code` **(Many-Argument Workhorses)** (Impact: 10.0)
    * *Intent:* """Get a token via authorization code. a.k.a. Authorization Code Grant. Return value and all other p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.002
  * `Betweenness (structural):` 0.002602 | `Closeness (structural):` 0.282585
  * `Imports (Out-Degree: 1):` .oauth2, base64, hashlib, json, logging, random, string, time...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.407)
- **Top Global Matches:** file_cluster_4: 7.407, file_cluster_16: 8.166, file_cluster_12: 9.363
- **Magnitude:** 214.94 | **LOC:** 348 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.6%)
- **Documentation Coverage:** 42.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire_token_interactive` **(Stateful Encapsulated Methods)** (Impact: 25.9)
    * *Intent:* """acquire_token_interactive() - User will be prompted if app opts to do select_account."""
  * `_main` **(I/O & Config Routines)** (Impact: 22.4)
  * `_select_options` **(Stateful Encapsulated Methods)** (Impact: 20.6)
  * `_acquire_ssh_cert_silently` **(Stateful Encapsulated Methods)** (Impact: 6.4)
    * *Intent:* """Acquire an SSH Cert silently- This typically only works with Azure CLI"""
  * `_acquire_token_silent` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* """acquire_token_silent() - with an account already signed into MSAL Python."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 43`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` atexit, base64, dotenv, getpass, json, logging, msal, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/msal/individual_cache.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.54)
- **Top Global Matches:** file_cluster_16: 6.54, file_cluster_15: 7.234, file_cluster_11: 8.724
- **Magnitude:** 202.94 | **LOC:** 291 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 15.941; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Concurrency Surface (formerly Concurrency) (57.3%)
- **Documentation Coverage:** 45.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set` **(Stateful Encapsulated Methods)** (Impact: 12.1)
    * *Intent:* # This internal implementation powers both set() and __setitem__(), # so that they don't depend on e...
  * `__call__` **(Defensive Guards)** (Impact: 12.0)
  * `wrapper` **(Defensive Guards)** (Impact: 11.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `_maintenance` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* """It will modify input sequence and timestamps in-place"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.941
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.138462
  * `Imports (Out-Degree: 0):` collections, collections.abc, functools, heapq, threading, time
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_mi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.545)
- **Top Global Matches:** file_cluster_12: 7.545, file_cluster_13: 8.309, file_cluster_15: 8.416
- **Magnitude:** 164.38 | **LOC:** 480 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.7%), Connectivity (formerly Api Exposure) (11.0%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_happy_path` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `test_happy_path` **(Defensive Guards)** (Impact: 4.4)
  * `test_arc_error_should_be_normalized` **(Defensive Guards)** (Impact: 4.2)
  * `_test_happy_path` **(Stateful Encapsulated Methods)** (Impact: 2.5)
  * `_build_app` **(Stateful Encapsulated Methods)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 41`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Test Assertions `test: 113`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` hashlib, json, mock, msal, msal.managed_identity, msal.token_cache, os, requests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/tests/test_throttled_http_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.49)
- **Top Global Matches:** file_cluster_12: 7.49, file_cluster_7: 8.233, file_cluster_5: 9.345
- **Magnitude:** 150.34 | **LOC:** 259 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 6.94; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.1%), Guard Balance (formerly Safety Score) (56.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.9%)
- **Documentation Coverage:** 85.1852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_dummy_response` **(Encapsulated Accessors)** (Impact: 3.2)
  * `post` **(Parameter Forwarders)** (Impact: 2.7)
  * `get` **(Parameter Forwarders)** (Impact: 2.5)
  * `_test_RetryAfter_N_seconds_should_keep_entry_for_N_seconds` **(Stateful Encapsulated Methods)** (Impact: 2.5)
  * `test_one_invalid_grant_should_block_a_similar_request` **(I/O & Config Routines)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 59`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Test Assertions `test: 55`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.94
  * `Betweenness (structural):` 0.000754 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 2):` logging, msal.exceptions, msal.throttled_http_client, pickle, random, tests, tests.http_client, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.246)
- **Top Global Matches:** file_cluster_12: 7.246, file_cluster_10: 8.54, file_cluster_13: 8.853
- **Magnitude:** 129.64 | **LOC:** 301 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.4%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_conf` **(I/O & Config Routines)** (Impact: 9.7)
    * *Intent:* """ Example of a configuration file: { "Note": "the OpenID Discovery will be updated by following op...
  * `setUpClass` **(Compute Cores)** (Impact: 7.3)
  * `test_auth_code_flow` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_auth_code` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_device_flow` **(Annotated & Test Methods)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 16`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` json, logging, msal.oauth2cli, msal.oauth2cli.authcode, os, requests, tests, tests.http_client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/msal/throttled_http_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.637)
- **Top Global Matches:** file_cluster_16: 6.637, file_cluster_15: 6.773, file_cluster_10: 8.217
- **Magnitude:** 113.48 | **LOC:** 180 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 12.181; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* """Decorate self.post() and self.get() dynamically"""
  * `parse` **(Defensive Guards)** (Impact: 10.8)
    * *Intent:* """Return seconds to throttle"""
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `_extract_data` **(Encapsulated Accessors)** (Impact: 4.2)
  * `__init__` **(Compute Cores)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.181
  * `Betweenness (structural):` 0.014517 | `Closeness (structural):` 0.158809
  * `Imports (Out-Degree: 3):` .exceptions, .individual_cache, .oauth2cli.http, hashlib, threading
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/oauth2cli/assertion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_12: 6.804, file_cluster_7: 8.415, file_cluster_5: 9.256
- **Magnitude:** 112.42 | **LOC:** 138 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 13.118; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_normal_assertion` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.0)
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `create_normal_assertion` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `create_regenerative_assertion` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.178022
  * `Imports (Out-Degree: 0):` base64, binascii, jwt, logging, time, uuid
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_token_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.651)
- **Top Global Matches:** file_cluster_15: 6.651, file_cluster_2: 7.805, file_cluster_16: 7.995
- **Magnitude:** 109.0 | **LOC:** 324 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 9.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (57.4%), Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_response` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `assertFoundAccessToken` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `build_id_token` **(Type Conversions)** (Impact: 8.4)
    * *Intent:* # NOTE: These helpers were once implemented as static methods in TokenCacheTestCase. # That would ca...
  * `testAddByAad` **(I/O & Config Routines)** (Impact: 3.4)
  * `testAddByAdfs` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.535
  * `Betweenness (structural):` 0.000126 | `Closeness (structural):` 0.057692
  * `Imports (Out-Degree: 1):` base64, json, logging, msal.token_cache, tests, time, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_optional_thumbprint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.498)
- **Top Global Matches:** file_cluster_16: 7.498, file_cluster_13: 7.629, file_cluster_15: 7.788
- **Magnitude:** 91.8 | **LOC:** 216 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (99.9%), Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.6%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_verify_assertion_params` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `_setup_mocks` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* -----END CERTIFICATE-----""" """Helper to setup Authority mock"""
  * `test_pem_with_certificate_only_uses_sha256` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_pem_with_adfs_uses_sha1` **(Many-Argument Workhorses)** (Impact: 3.6)
  * `test_pem_with_both_uses_manual_thumbprint_as_sha1` **(Many-Argument Workhorses)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` msal.application, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/msal/cloudshell.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.408)
- **Top Global Matches:** file_cluster_9: 7.408, file_cluster_16: 8.893, file_cluster_12: 9.643
- **Magnitude:** 87.46 | **LOC:** 127 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 14.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.3%), Complexity Load (formerly Cognitive Load) (59.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_obtain_token` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `_scope_to_resource` **(Stateful Encapsulated Methods)** (Impact: 10.7)
  * `_is_running_in_cloud_shell` **(Encapsulated Accessors)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.097
  * `Betweenness (structural):` 0.00132 | `Closeness (structural):` 0.158809
  * `Imports (Out-Degree: 1):` .oauth2cli.oidc, base64, json, logging, os, time, urllib.parse, urlparse
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/mex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.023)
- **Top Global Matches:** file_cluster_12: 6.023, file_cluster_16: 7.845, file_cluster_15: 8.727
- **Magnitude:** 85.52 | **LOC:** 138 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 28.328; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_endpoints` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `_get_policy_ids` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `_get_bindings` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `get_wstrust_username_password_endpoint` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* """Returns {"address": "https://...", "action": "the soapAction value"}"""
  * `send_request` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.328
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.178022
  * `Imports (Out-Degree: 0):` logging, urllib.parse, urlparse, xml.etree
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `msal-1.35.1/msal/telemetry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.046)
- **Top Global Matches:** file_cluster_16: 6.046, file_cluster_15: 6.686, file_cluster_2: 8.263
- **Magnitude:** 67.06 | **LOC:** 79 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 8.304; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (53.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 8.3)
  * `update_telemetry` **(Compute Cores)** (Impact: 7.3)
  * `generate_headers` **(Compute Cores)** (Impact: 6.6)
  * `_record_failure` **(Stateful Encapsulated Methods)** (Impact: 3.9)
  * `hit_an_access_token` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.129973
  * `Imports (Out-Degree: 0):` logging, uuid
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `msal-1.35.1/tests/test_client_obtain_token_by_browser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.04)
- **Top Global Matches:** file_cluster_12: 7.04, file_cluster_15: 7.974, file_cluster_10: 8.314
- **Magnitude:** 60.48 | **LOC:** 118 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.5%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_initiate_auth_code_flow_with_non_form_post_response_mode_should_warn` **(Type Conversions)** (Impact: 5.2)
    * *Intent:* """Test that initiating auth code flow warns for non-form_post response modes"""
  * `get_auth_response` **(Stateful Encapsulated Methods)** (Impact: 4.2)
    * *Intent:* """Override to strip auth_uri, preventing browser launch, and optionally inject scheduled actions.""...
  * `setUp` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* # Mock http_client that returns fake token class MockResponse: def __init__(self): self.status_code ...
  * `test_http_post_should_work_with_obtain_token_by_browser` **(Callbacks & Closures)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` json, msal.oauth2cli, msal.oauth2cli.authcode, requests, unittest, urllib.parse, urlparse
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msal-1.35.1/tests/test_individual_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.008)
- **Top Global Matches:** file_cluster_12: 8.008, file_cluster_7: 9.489, file_cluster_13: 9.945
- **Magnitude:** 58.78 | **LOC:** 111 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 5.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.2%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `foo` **(Parameter Forwarders)** (Impact: 2.5)
  * `test_old_item_can_be_updated_with_new_expiry_time` **(Type Conversions)** (Impact: 2.0)
  * `test_setitem` **(Type Conversions)** (Impact: 1.8)
  * `test_set` **(Type Conversions)** (Impact: 1.8)
  * `test_get_should_not_purge_and_should_return_only_when_the_item_is_still_valid` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.724
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` msal.individual_cache, random, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `msal-1.35.1/tests/test_optional_thumbprint.py` (PYTHON) | Magnitude: 91.8 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 49), Test Assertions (test: 31)
- `msal-1.35.1/msal/exceptions.py` (PYTHON) | Magnitude: 10.56 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `msal-1.35.1/msal/token_cache.py` (PYTHON) | Magnitude: 379.98 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 309), Variable Declarations (core_var_decl: 80), snake_case Names (design_snake_case: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 69)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `msal-1.35.1/msal/application.py` -> **Severity: 6.997** (Bridge: 0.07 * Flux: 99.9998%)
- `msal-1.35.1/msal/throttled_http_client.py` -> **Severity: 1.452** (Bridge: 0.0145 * Flux: 99.9997%)
- `msal-1.35.1/msal/token_cache.py` -> **Severity: 0.593** (Bridge: 0.0059 * Flux: 100.0%)
- `msal-1.35.1/msal/managed_identity.py` -> **Severity: 0.471** (Bridge: 0.0047 * Flux: 99.9773%)
- `msal-1.35.1/msal/oauth2cli/oauth2.py` -> **Severity: 0.27** (Bridge: 0.0027 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `msal-1.35.1/msal/oauth2cli/oidc.py` -> **Severity: 19.597** (Embedded: 0.2826 * Error Risk: 69.3474%)
- `msal-1.35.1/msal/oauth2cli/oauth2.py` -> **Severity: 19.087** (Embedded: 0.2708 * Error Risk: 70.475%)
- `msal-1.35.1/msal/oauth2cli/authcode.py` -> **Severity: 18.185** (Embedded: 0.2549 * Error Risk: 71.3409%)
- `msal-1.35.1/msal/token_cache.py` -> **Severity: 14.412** (Embedded: 0.214 * Error Risk: 67.3324%)
- `msal-1.35.1/msal/application.py` -> **Severity: 13.446** (Embedded: 0.2031 * Error Risk: 66.1938%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `msal-1.35.1/msal/oauth2cli/oauth2.py` -> **Severity: 20377.805** (Blast Radius: 249.062 * Doc Risk: 81.8182%)
- `msal-1.35.1/msal/oauth2cli/authcode.py` -> **Severity: 16586.364** (Blast Radius: 232.209 * Doc Risk: 71.4286%)
- `msal-1.35.1/msal/mex.py` -> **Severity: 2396.985** (Blast Radius: 28.328 * Doc Risk: 84.6154%)
- `msal-1.35.1/msal/application.py` -> **Severity: 2269.35** (Blast Radius: 30.258 * Doc Risk: 75.0%)
- `msal-1.35.1/msal/token_cache.py` -> **Severity: 2082.878** (Blast Radius: 25.247 * Doc Risk: 82.5%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 18 literal sites + 14 sites through wrappers = 32

- `_input_boolean` (function, debug_prints, primitive): 7 call sites in 1 files -- `msal-1.35.1/msal/__main__.py`
- `print_json` (function, debug_prints, primitive): 7 call sites in 1 files -- `msal-1.35.1/msal/__main__.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3019 call pairs -- scoped 30.3%, unique 0.0%, ambiguous 9.7%, external 60.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3019 | 30.3% | 0.0% | 9.7% | 60.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 44 source files by call graph, 0 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `msal-1.35.1/msal/token_cache.py` | 12 | 47 | 108 |
| `msal-1.35.1/msal/application.py` | 7 (+3 possible) | 64 | 57 |
| `msal-1.35.1/msal/oauth2cli/authcode.py` | 6 | 16 | 38 |
| `msal-1.35.1/msal/oauth2cli/oidc.py` | 6 (+2 possible) | 10 | 8 |
| `msal-1.35.1/msal/authority.py` | 3 | 53 | 74 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| requests | 8 | 9 | 0 |
| urlparse | 8 | 8 | 0 |
| mock | 5 | 5 | 0 |
| cryptography | 2 | 5 | 0 |
| dotenv | 2 | 2 | 0 |
| pymsalruntime | 2 | 2 | 0 |
| BaseHTTPServer | 1 | 1 | 0 |
| jwt | 1 | 1 | 0 |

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
