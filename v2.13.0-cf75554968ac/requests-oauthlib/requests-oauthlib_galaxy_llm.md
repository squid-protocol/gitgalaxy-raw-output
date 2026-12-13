# ARCHITECTURAL_BRIEF: requests-oauthlib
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
- **Scope:** 35 analyzed artifact(s), 2521 LOC.
- **Load-bearing artifact:** `requests-oauthlib-2.0.0/requests_oauthlib/__init__.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` at magnitude 429.64 (structural weight, not risk).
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
| Total Artifacts | 63 |
| Analyzed Artifacts (Scanned) | 35 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 28 |
| Total LOC | 2521 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 55.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4686 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4603 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3571 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 26 | 2166 | 74.3% |
| PLAINTEXT | 7 | 0 | 20.0% |
| MAKEFILE | 1 | 143 | 2.9% |
| BATCH | 1 | 212 | 2.9% |

## 4.1 SOURCE ENCODINGS
All 35 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Declarative / Non-Code 23%, Parameter Forwarders Files 17%, Encapsulated Accessors Files 11%, Many-Argument Workhorses Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 28 | 80.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 20.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 28*

**Composition by Extension & Reason:**
- `.rst`: 21x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 273 LOC)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.bin`: 1x Excluded (Unsupported Extension: '.bin')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 61.8 | 21.6 | 20.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.8 | 50.3 | 56.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 37.8 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 62.4 | 12.7 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 50.7 | 69.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 64.7 | 97.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 16.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27 | 8 | 2 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` |
| cleanup | 21 | 7 | 2 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| guards | 57 | 17 | 5 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` |
| danger | 44 | 12 | 4 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 188 | 22 | 20 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| io | 24 | 7 | 2 | `requests-oauthlib-2.0.0/tests/test_core.py` |
| crypto | 1 | 1 | 0 | `requests-oauthlib-2.0.0/tests/test_oauth1_session.py` |
| ipc | 7 | 2 | 0 | `requests-oauthlib-2.0.0/tests/examples/base.py` |
| time | 5 | 2 | 0 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| serialization | 16 | 6 | 2 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| regex | 2 | 2 | 0 | `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/plentymarkets.py` |
| events | 72 | 5 | 9 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` |
| tests | 333 | 7 | 32 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| docs | 36 | 9 | 3 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` |
| debt | 66 | 3 | 0 | `requests-oauthlib-2.0.0/docs/Makefile` |
| mutation | 1103 | 25 | 153 | `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` |
| dead_code | 55 | 8 | 5 | `requests-oauthlib-2.0.0/tests/test_oauth1_session.py` |
| credential | 110 | 5 | 5 | `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `requests-oauthlib-2.0.0/tests/test_core.py` (Hits: 10)
- `requests-oauthlib-2.0.0/tests/examples/base.py` (Hits: 5)
- `requests-oauthlib-2.0.0/setup.py` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`requests-oauthlib-2.0.0/requests_oauthlib/__init__.py`) — 7 inbound connections
2. **oauth2_session.py** (`requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py`) — 4 inbound connections
3. **oauth1_auth.py** (`requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py`) — 3 inbound connections
4. **ebay.py** (`requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/ebay.py`) — 2 inbound connections
5. **facebook.py** (`requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/facebook.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_oauth2_session.py** (`requests-oauthlib-2.0.0/tests/test_oauth2_session.py`) — 13 outbound dependencies
2. **base.py** (`requests-oauthlib-2.0.0/tests/examples/base.py`) — 10 outbound dependencies
3. **__init__.py** (`requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/__init__.py`) — 8 outbound dependencies
4. **test_compliance_fixes.py** (`requests-oauthlib-2.0.0/tests/test_compliance_fixes.py`) — 8 outbound dependencies
5. **oauth1_session.py** (`requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `fetch_token` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py`) -> Impact: **136.8** | LOC: 208
- `request` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py`) -> Impact: **43.1** | LOC: 67
- `refresh_token` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py`) -> Impact: **30.4** | LOC: 78
- `__init__` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py`) -> Impact: **25.1** | LOC: 69
- `__call__` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py`) -> Impact: **21.5** | LOC: 49
  * *Intent:* """Add OAuth parameters to the request. Parameters may be included from the body if the content-type is urlencoded, if no content type is set a guess ...
- `test_fetch_token` **(I/O & Config Routines)** (@ `requests-oauthlib-2.0.0/tests/test_oauth2_session.py`) -> Impact: **16.4** | LOC: 172
- `_non_compliant_param_name` **(Stateful Encapsulated Methods)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/slack.py`) -> Impact: **15.2** | LOC: 25
  * *Intent:* # If the user has already specified the token, either in the URL # or in a data dictionary, then there's nothing to do. # If the specified token is di...
- `test_refresh_token_request` **(Compute Cores)** (@ `requests-oauthlib-2.0.0/tests/test_oauth2_session.py`) -> Impact: **13.3** | LOC: 68
- `slack_compliance_fix` **(Stateful Encapsulated Methods)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/slack.py`) -> Impact: **11.3** | LOC: 29
- `__init__` **(Many-Argument Workhorses)** (@ `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py`) -> Impact: **9.7** | LOC: 39

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `requests-oauthlib-2.0.0/tests` | 6 | 866.22 | 19.19% | 0.0% |
| `requests-oauthlib-2.0.0/requests_oauthlib` | 5 | 694.58 | 34.38% | 0.0% |
| `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes` | 10 | 241.5 | 25.64% | 3.78% |
| `requests-oauthlib-2.0.0/tests/examples` | 3 | 107.96 | 12.8% | 0.0% |
| `requests-oauthlib-2.0.0/docs` | 3 | 54.7 | 1.3% | 0.0% |
| `requests-oauthlib-2.0.0/docs/examples` | 1 | 24.26 | 0.0% | 0.0% |
| `requests-oauthlib-2.0.0` | 3 | 18.74 | 6.44% | 0.0% |
| `requests-oauthlib-2.0.0/requests_oauthlib.egg-info` | 4 | 4.24 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/douban.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/slack.py` -> **99.9999%** Exposure
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py` -> **99.9999%** Exposure
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` -> **99.9999%** Exposure
- `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/mailchimp.py` -> **99.9994%** Exposure
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` -> **99.9987%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` -> **16** Orphaned Functions | **4** Duplicates
- `requests-oauthlib-2.0.0/tests/test_oauth1_session.py` -> **19** Orphaned Functions | **0** Duplicates
- `requests-oauthlib-2.0.0/tests/test_core.py` -> **6** Orphaned Functions | **0** Duplicates
- `requests-oauthlib-2.0.0/tests/test_compliance_fixes.py` -> **5** Orphaned Functions | **0** Duplicates
- `requests-oauthlib-2.0.0/tests/test_oauth2_auth.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` -> **100.0%** Exposure
- `requests-oauthlib-2.0.0/tests/test_compliance_fixes.py` -> **100.0%** Exposure
- `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` -> **100.0%** Exposure
- `requests-oauthlib-2.0.0/tests/test_oauth2_auth.py` -> **99.9399%** Exposure
- `requests-oauthlib-2.0.0/tests/test_oauth1_session.py` -> **49.8503%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `88` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.962)
- **Top Global Matches:** file_cluster_4: 6.962, file_cluster_16: 8.839, file_cluster_15: 9.071
- **Magnitude:** 429.64 | **LOC:** 588 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 59.438; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.6%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 70.7317% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch_token` **(Many-Argument Workhorses)** (Impact: 136.8)
  * `request` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `refresh_token` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `authorization_url` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* """Form an authorization URL. :param url: Authorization endpoint url, must be HTTPS. :param state: A...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 59.438
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.156863
  * `Imports (Out-Degree: 0):` logging, oauthlib.common, oauthlib.oauth2, requests
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/test_oauth2_session.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.002)
- **Top Global Matches:** file_cluster_15: 7.002, file_cluster_12: 7.98, file_cluster_13: 8.101
- **Magnitude:** 317.04 | **LOC:** 555 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 96.5517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fetch_token` **(I/O & Config Routines)** (Impact: 16.4)
  * `test_refresh_token_request` **(Compute Cores)** (Impact: 13.3)
  * `test_cleans_previous_token_before_fetching_new_one` **(I/O & Config Routines)** (Impact: 7.6)
    * *Intent:* """Makes sure the previous token is cleaned before fetching a new one. The reason behind it is that,...
  * `test_authorized_true` **(Annotated & Test Methods)** (Impact: 7.2)
  * `test_mtls` **(Defensive Guards)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 111`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Test Assertions `test: 123`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` base64, copy, json, oauthlib.common, oauthlib.oauth2, os, requests, requests.auth...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/tests/test_oauth1_session.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.209)
- **Top Global Matches:** file_cluster_12: 7.209, file_cluster_15: 7.999, file_cluster_13: 8.358
- **Magnitude:** 230.28 | **LOC:** 332 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Credential Material (formerly Secrets Risk) (49.9%), Complexity Load (formerly Cognitive Load) (26.2%)
- **Documentation Coverage:** 98.0392% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_signature_methods` **(Many-Argument Workhorses)** (Impact: 7.5)
  * `test_authorized_true_rsa` **(Annotated & Test Methods)** (Impact: 6.9)
  * `test_signature_types` **(Callbacks & Closures)** (Impact: 4.1)
  * `verify_signature` **(Defensive Guards)** (Impact: 4.0)
  * `fake_send` **(Defensive Guards)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Test Assertions `test: 72`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cryptography, io, jwt, oauthlib.oauth1, requests, requests_oauthlib, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/tests/test_compliance_fixes.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.266)
- **Top Global Matches:** file_cluster_15: 6.266, file_cluster_11: 7.645, file_cluster_16: 7.684
- **Magnitude:** 170.16 | **LOC:** 388 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 96.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(I/O & Config Routines)** (Impact: 4.0)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.9)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_refresh_token` **(I/O & Config Routines)** (Impact: 2.4)
  * `test_fetch_access_token` **(I/O & Config Routines)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` oauthlib.oauth2.rfc6749.errors, requests, requests_mock, requests_oauthlib, requests_oauthlib.compliance_fixes, time, unittest, urllib.parse
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.656)
- **Top Global Matches:** file_cluster_12: 6.656, file_cluster_15: 7.757, file_cluster_16: 8.729
- **Magnitude:** 151.82 | **LOC:** 396 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 48.839; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 34.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_populate_attributes` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `fetch_access_token` **(Many-Argument Workhorses)** (Impact: 8.4)
    * *Intent:* """Fetch an access token. This is the final step in the OAuth 1 workflow. An access token is obtaine...
  * `authorized` **(Type Conversions)** (Impact: 8.0)
    * *Intent:* """Boolean that indicates whether this session has an OAuth token or not. If `self.authorized` is Tr...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `authorization_url` **(Many-Argument Workhorses)** (Impact: 6.7)
    * *Intent:* """Create an authorization URL by appending request_token and optional kwargs to url. This is the se...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *Amplified Leaks:* 1 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.839
  * `Betweenness (structural):` 0.000446 | `Closeness (structural):` 0.120098
  * `Imports (Out-Degree: 2):` .OAuth1, json, logging, oauthlib.common, oauthlib.oauth1, requests, urllib.parse
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/examples/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.18)
- **Top Global Matches:** file_cluster_12: 7.18, file_cluster_15: 7.7, file_cluster_10: 7.984
- **Magnitude:** 75.5 | **LOC:** 107 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 39.037; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.9%), Connectivity (formerly Api Exposure) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replaceVariables` **(Compute Cores)** (Impact: 7.1)
  * `wait_for_pattern` **(Defensive Guards)** (Impact: 5.6)
  * `setUp` **(Compute Cores)** (Impact: 4.7)
  * `tearDown` **(Parameter Forwarders)** (Impact: 3.1)
  * `authorize_auth0` **(Callbacks & Closures)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 39.037
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.029412
  * `Imports (Out-Degree: 0):` os, os.path, selenium, selenium.webdriver.common.by, selenium.webdriver.common.keys, selenium.webdriver.support, selenium.webdriver.support.wait, shlex...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/test_oauth2_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.467)
- **Top Global Matches:** file_cluster_15: 5.467, file_cluster_11: 6.884, file_cluster_2: 7.122
- **Magnitude:** 69.62 | **LOC:** 54 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (99.9%), Guard Balance (formerly Safety Score) (74.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add_token_to_url` **(Parameter Forwarders)** (Impact: 3.2)
  * `test_add_token_to_body` **(Parameter Forwarders)** (Impact: 3.2)
  * `test_add_token_to_headers` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_add_nonexisting_token` **(Parameter Forwarders)** (Impact: 3.1)
  * `setUp` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` oauthlib.oauth2, requests, requests_oauthlib, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.723)
- **Top Global Matches:** file_cluster_9: 7.723, file_cluster_12: 8.424, file_cluster_15: 9.392
- **Magnitude:** 68.82 | **LOC:** 113 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 69.595; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* """Add OAuth parameters to the request. Parameters may be included from the body if the content-type...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.595
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144796
  * `Imports (Out-Degree: 0):` logging, oauthlib.common, oauthlib.oauth1, requests.auth, requests.utils
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/test_core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_15: 6.742, file_cluster_13: 7.639, file_cluster_2: 7.664
- **Magnitude:** 68.6 | **LOC:** 163 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testFormEncoded` **(Many-Argument Workhorses)** (Impact: 3.8)
    * *Intent:* """OAuth1 assumes form encoded if content type is not specified."""
  * `testNonFormEncoded` **(Many-Argument Workhorses)** (Impact: 3.5)
    * *Intent:* """OAuth signature only depend on body if it is form encoded."""
  * `test_register_client_class` **(Many-Argument Workhorses)** (Impact: 3.4)
  * `testCanPostBinaryData` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* """ Test we can post binary data. Should prevent regression of the UnicodeDecodeError issue. """
  * `test_content_type_override` **(Many-Argument Workhorses)** (Impact: 3.0)
    * *Intent:* """ Content type should only be guessed if none is given. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` io, oauthlib, os.path, requests, requests_oauthlib, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/slack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.854)
- **Top Global Matches:** file_cluster_9: 6.854, file_cluster_16: 11.697, file_cluster_15: 12.68
- **Magnitude:** 48.9 | **LOC:** 35 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (61.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_non_compliant_param_name` **(Stateful Encapsulated Methods)** (Impact: 15.2)
    * *Intent:* # If the user has already specified the token, either in the URL # or in a data dictionary, then the...
  * `slack_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` oauthlib.common, urllib.parse
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/mailchimp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.173)
- **Top Global Matches:** file_cluster_16: 6.173, file_cluster_2: 8.325, file_cluster_15: 8.338
- **Magnitude:** 36.34 | **LOC:** 22 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mailchimp_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `_null_scope` **(Encapsulated Accessors)** (Impact: 4.5)
  * `_non_zero_expiration` **(Encapsulated Accessors)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` json
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/facebook.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_9: 6.831, file_cluster_16: 11.584, file_cluster_15: 12.6
- **Magnitude:** 35.36 | **LOC:** 28 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `facebook_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 9.4)
    * *Intent:* # if Facebook claims to be sending us json, let's trust them. if "application/json" in r.headers.get...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` json, urllib.parse
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.887)
- **Top Global Matches:** file_cluster_2: 5.887, file_cluster_17: 7.58, file_cluster_15: 7.723
- **Magnitude:** 34.46 | **LOC:** 178 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.2%), Complexity Load (formerly Cognitive Load) (3.9%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `texinfo` **(I/O & Config Routines)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 24`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/plentymarkets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.49)
- **Top Global Matches:** file_cluster_7: 7.49, file_cluster_12: 7.705, file_cluster_5: 9.189
- **Magnitude:** 31.0 | **LOC:** 28 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `plentymarkets_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 8.2)
  * `_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* # Plenty returns the Token in CamelCase instead of _ if ( "application/json" in r.headers.get("conte...
  * `_to_snake_case` **(Encapsulated Accessors)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` json, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/docs/examples/native_spa_pkce_auth0.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.871)
- **Top Global Matches:** file_cluster_2: 4.871, file_cluster_17: 6.231, file_cluster_13: 6.725
- **Magnitude:** 24.26 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` requests_oauthlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.212)
- **Top Global Matches:** file_cluster_16: 7.212, file_cluster_15: 7.472, file_cluster_2: 8.324
- **Magnitude:** 23.02 | **LOC:** 37 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 48.839; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (53.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (30.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.6)
    * *Intent:* """Construct a new OAuth 2 authorization object. :param client_id: Client id obtained during registr...
  * `__call__` **(Compute Cores)** (Impact: 4.1)
    * *Intent:* """Append an OAuth 2 token to the request. Note that currently HTTPS is required for all requests. T...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.839
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.134454
  * `Imports (Out-Degree: 0):` oauthlib.oauth2, requests.auth
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/examples/test_native_spa_pkce_auth0.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.182)
- **Top Global Matches:** file_cluster_15: 7.182, file_cluster_2: 7.573, file_cluster_11: 7.987
- **Magnitude:** 21.94 | **LOC:** 40 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 21.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.7%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(Compute Cores)** (Impact: 4.6)
  * `test_login` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* # redirect_uri is http:// os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1" self.run_sample( "native_s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .base, ast, os, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/instagram.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.654)
- **Top Global Matches:** file_cluster_16: 6.654, file_cluster_2: 7.197, file_cluster_15: 7.455
- **Magnitude:** 21.66 | **LOC:** 24 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_non_compliant_param_name` **(Stateful Encapsulated Methods)** (Impact: 4.7)
    * *Intent:* # If the user has already specified the token in the URL # then there's nothing to do. # If the spec...
  * `instagram_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` oauthlib.common, urllib.parse
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/requests_oauthlib/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.981)
- **Top Global Matches:** file_cluster_7: 4.981, file_cluster_12: 7.891, file_cluster_5: 8.519
- **Magnitude:** 21.28 | **LOC:** 21 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 88.327; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 88.327
  * `Betweenness (structural):` 0.01738 | `Closeness (structural):` 0.205882
  * `Imports (Out-Degree: 4):` .oauth1_auth, .oauth1_session, .oauth2_auth, .oauth2_session, logging, requests
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.098)
- **Top Global Matches:** file_cluster_2: 2.098, file_cluster_17: 4.951, file_cluster_13: 6.27
- **Magnitude:** 19.24 | **LOC:** 243 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/ebay.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.922)
- **Top Global Matches:** file_cluster_16: 6.922, file_cluster_2: 7.266, file_cluster_15: 7.733
- **Magnitude:** 18.54 | **LOC:** 23 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ebay_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 3.8)
  * `_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` json
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/fitbit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.503)
- **Top Global Matches:** file_cluster_16: 5.503, file_cluster_2: 7.316, file_cluster_15: 7.67
- **Magnitude:** 16.82 | **LOC:** 24 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 25.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fitbit_compliance_fix` **(Stateful Encapsulated Methods)** (Impact: 3.4)
  * `_missing_error` **(Encapsulated Accessors)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 0):` json
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_15: 6.308, file_cluster_2: 6.509, file_cluster_11: 7.498
- **Magnitude:** 16.74 | **LOC:** 73 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 21.101; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.3%)
- **Documentation Coverage:** 57.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readall` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, re, setuptools, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.106)
- **Top Global Matches:** file_cluster_7: 8.106, file_cluster_14: 9.951, file_cluster_5: 10.67
- **Magnitude:** 14.16 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 22.732; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.732
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.029412
  * `Imports (Out-Degree: 8):` .ebay, .facebook, .fitbit, .instagram, .mailchimp, .plentymarkets, .slack, .weibo
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-oauthlib-2.0.0/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 21.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `requests-oauthlib-2.0.0/requests_oauthlib/__init__.py` -> **Severity: 1.593** (Bridge: 0.0174 * Flux: 91.6827%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` -> **Severity: 0.045** (Bridge: 0.0004 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `requests-oauthlib-2.0.0/requests_oauthlib/__init__.py` -> **Severity: 11.61** (Embedded: 0.2059 * Error Risk: 56.3934%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` -> **Severity: 10.141** (Embedded: 0.1569 * Error Risk: 64.6484%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py` -> **Severity: 9.303** (Embedded: 0.1448 * Error Risk: 64.2479%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` -> **Severity: 7.998** (Embedded: 0.1201 * Error Risk: 66.598%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_auth.py` -> **Severity: 7.24** (Embedded: 0.1345 * Error Risk: 53.8495%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` -> **Severity: 4204.151** (Blast Radius: 59.438 * Doc Risk: 70.7317%)
- `requests-oauthlib-2.0.0/tests/examples/base.py` -> **Severity: 3903.7** (Blast Radius: 39.037 * Doc Risk: 100.0%)
- `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py` -> **Severity: 2783.8** (Blast Radius: 69.595 * Doc Risk: 40.0%)
- `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/ebay.py` -> **Severity: 2514.7** (Blast Radius: 25.147 * Doc Risk: 100.0%)
- `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/facebook.py` -> **Severity: 2514.7** (Blast Radius: 25.147 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 630 call pairs -- scoped 23.7%, unique 0.0%, ambiguous 2.2%, external 74.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 630 | 23.7% | 0.0% | 2.2% | 74.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 22 source files by call graph, 0 headers by include count, 13 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `requests-oauthlib-2.0.0/requests_oauthlib/oauth2_session.py` | 12 | 43 | 25 |
| `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_auth.py` | 2 | 7 | 19 |
| `requests-oauthlib-2.0.0/requests_oauthlib/oauth1_session.py` | 2 | 22 | 31 |
| `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/ebay.py` | 1 | 1 | 0 |
| `requests-oauthlib-2.0.0/requests_oauthlib/compliance_fixes/facebook.py` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| oauthlib | 11 | 15 | 0 |
| requests | 10 | 12 | 0 |
| cryptography | 1 | 1 | 0 |
| jwt | 1 | 1 | 0 |
| requests_mock | 1 | 1 | 0 |
| selenium | 1 | 5 | 0 |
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
