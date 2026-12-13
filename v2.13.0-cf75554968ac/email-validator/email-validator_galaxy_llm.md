# ARCHITECTURAL_BRIEF: email-validator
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
- **Scope:** 22 analyzed artifact(s), 1816 LOC.
- **Load-bearing artifact:** `email_validator-2.3.0/email_validator/__init__.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `email_validator-2.3.0/email_validator/validate_email.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `email_validator-2.3.0/email_validator/syntax.py` at magnitude 614.68 (structural weight, not risk).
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
| Total Artifacts | 28 |
| Analyzed Artifacts (Scanned) | 22 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 1816 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 78.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1493 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2629 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 18.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.662 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 14 | 1648 | 63.6% |
| PLAINTEXT | 6 | 0 | 27.3% |
| MARKDOWN | 1 | 0 | 4.5% |
| JSON | 1 | 168 | 4.5% |

## 4.1 SOURCE ENCODINGS
All 22 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Large Core Modules (2) 14%, Large Core Modules (3) 14%, Parameter Forwarders Files 9%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 15 | 68.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 31.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 75.8 | 26.1 | 3.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 49.2 | 57.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 18.2 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 60.2 | 22.8 | 15.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.6 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.6 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 16 | 7 | 2 | `email_validator-2.3.0/tests/test_syntax.py` |
| cleanup | 21 | 4 | 2 | `email_validator-2.3.0/tests/test_syntax.py` |
| guards | 81 | 8 | 15 | `email_validator-2.3.0/tests/test_syntax.py` |
| danger | 99 | 9 | 11 | `email_validator-2.3.0/email_validator/syntax.py` |
| concurrency | 2 | 1 | 0 | `email_validator-2.3.0/tests/mocked_dns_response.py` |
| connectivity | 71 | 11 | 10 | `email_validator-2.3.0/email_validator/syntax.py` |
| io | 3 | 2 | 0 | `email_validator-2.3.0/tests/mocked_dns_response.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 3 | 1 | `email_validator-2.3.0/tests/mocked_dns_response.py` |
| regex | 17 | 3 | 1 | `email_validator-2.3.0/email_validator/rfc_constants.py` |
| events | 0 | 0 | 0 | - |
| tests | 67 | 4 | 12 | `email_validator-2.3.0/tests/test_syntax.py` |
| docs | 25 | 4 | 3 | `email_validator-2.3.0/email_validator/types.py` |
| debt | 4 | 2 | 0 | `email_validator-2.3.0/email_validator/__main__.py` |
| mutation | 606 | 12 | 72 | `email_validator-2.3.0/tests/test_syntax.py` |
| dead_code | 32 | 5 | 6 | `email_validator-2.3.0/tests/test_syntax.py` |
| credential | 2 | 1 | 0 | `email_validator-2.3.0/tests/test_syntax.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `email_validator-2.3.0/tests/mocked_dns_response.py` (Hits: 2)
- `email_validator-2.3.0/email_validator/__main__.py` (Hits: 1)
- `email_validator-2.3.0/MANIFEST.in` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`email_validator-2.3.0/email_validator/__init__.py`) — 6 inbound connections
2. **types.py** (`email_validator-2.3.0/email_validator/types.py`) — 6 inbound connections
3. **deliverability.py** (`email_validator-2.3.0/email_validator/deliverability.py`) — 5 inbound connections
4. **exceptions.py** (`email_validator-2.3.0/email_validator/exceptions.py`) — 5 inbound connections
5. **validate_email.py** (`email_validator-2.3.0/email_validator/validate_email.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **validate_email.py** (`email_validator-2.3.0/email_validator/validate_email.py`) — 13 outbound dependencies
2. **syntax.py** (`email_validator-2.3.0/email_validator/syntax.py`) — 9 outbound dependencies
3. **mocked_dns_response.py** (`email_validator-2.3.0/tests/mocked_dns_response.py`) — 8 outbound dependencies
4. **__main__.py** (`email_validator-2.3.0/email_validator/__main__.py`) — 7 outbound dependencies
5. **__init__.py** (`email_validator-2.3.0/email_validator/__init__.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `validate_email` **(Many-Argument Workhorses)** (@ `email_validator-2.3.0/email_validator/validate_email.py`) -> Impact: **146.7** | LOC: 194
- `validate_email_domain_name` **(Many-Argument Workhorses)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **79.8** | LOC: 197
  * *Intent:* """Validates the syntax of the domain part of an email address."""
- `validate_email_local_part` **(Many-Argument Workhorses)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **69.2** | LOC: 159
- `split_email` **(Compute Cores)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **61.6** | LOC: 185
  * *Intent:* # Return the display name, unescaped local part, and domain part # of the address, and whether the local part was quoted. If no # display name was pre...
- `validate_email_deliverability` **(Many-Argument Workhorses)** (@ `email_validator-2.3.0/email_validator/deliverability.py`) -> Impact: **40.1** | LOC: 132
  * *Intent:* # Check that the domain resolves to an MX record. If there is no MX record, # try an A or AAAA record which is a deprecated fallback for deliverabilit...
- `test_pyisemail_tests` **(Compute Cores)** (@ `email_validator-2.3.0/tests/test_syntax.py`) -> Impact: **30.4** | LOC: 54
- `split_string_at_unquoted_special` **(Many-Argument Workhorses)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **29.2** | LOC: 64
  * *Intent:* # # Display names are either basic characters (the same basic characters # permitted in email addresses, but periods are not allowed and spaces # are ...
- `check_unsafe_chars` **(Compute Cores)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **23.3** | LOC: 50
  * *Intent:* # Check for unsafe characters or characters that would make the string # invalid or non-sensible Unicode. bad_chars = set() for i, c in enumerate(s): ...
- `__eq__` **(Defensive Guards)** (@ `email_validator-2.3.0/email_validator/types.py`) -> Impact: **23.3** | LOC: 16
- `validate_email_length` **(Compute Cores)** (@ `email_validator-2.3.0/email_validator/syntax.py`) -> Impact: **22.8** | LOC: 61
  * *Intent:* # There are three forms of the email address whose length must be checked: # # 1) The original email address string. Since callers may continue to use...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `email_validator-2.3.0/email_validator` | 9 | 1170.36 | 39.19% | 2.03% |
| `email_validator-2.3.0/tests` | 5 | 268.92 | 7.66% | 0.0% |
| `email_validator-2.3.0` | 3 | 20.86 | 0.0% | 0.0% |
| `email_validator-2.3.0/email_validator.egg-info` | 5 | 5.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `email_validator-2.3.0/email_validator/__init__.py` -> **18.2426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `email_validator-2.3.0/email_validator/deliverability.py` -> **100.0%** Exposure
- `email_validator-2.3.0/email_validator/syntax.py` -> **100.0%** Exposure
- `email_validator-2.3.0/email_validator/validate_email.py` -> **100.0%** Exposure
- `email_validator-2.3.0/email_validator/__main__.py` -> **99.9994%** Exposure
- `email_validator-2.3.0/email_validator/rfc_constants.py` -> **99.9986%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `email_validator-2.3.0/tests/test_syntax.py` -> **13** Orphaned Functions | **0** Duplicates
- `email_validator-2.3.0/tests/test_deliverability.py` -> **7** Orphaned Functions | **0** Duplicates
- `email_validator-2.3.0/tests/test_main.py` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `48` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `email_validator-2.3.0/email_validator/syntax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.565)
- **Top Global Matches:** file_cluster_8: 8.565, file_cluster_6: 10.764, file_cluster_4: 18.864
- **Magnitude:** 614.68 | **LOC:** 823 | **CtrlFlow:** 38.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 33.144; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.8%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_email_domain_name` **(Many-Argument Workhorses)** (Impact: 79.8)
    * *Intent:* """Validates the syntax of the domain part of an email address."""
  * `validate_email_local_part` **(Many-Argument Workhorses)** (Impact: 69.2)
  * `split_email` **(Compute Cores)** (Impact: 61.6)
    * *Intent:* # Return the display name, unescaped local part, and domain part # of the address, and whether the l...
  * `split_string_at_unquoted_special` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* # # Display names are either basic characters (the same basic characters # permitted in email addres...
  * `check_unsafe_chars` **(Compute Cores)** (Impact: 23.3)
    * *Intent:* # Check for unsafe characters or characters that would make the string # invalid or non-sensible Uni...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.169312
  * `Imports (Out-Degree: 4):` .SPECIAL_USE_DOMAIN_NAMES, .exceptions, .rfc_constants, .types, idna, ipaddress, re, typing...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/email_validator/validate_email.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.389)
- **Top Global Matches:** file_cluster_1: 7.389, file_cluster_3: 48.462, file_cluster_8: 70.223
- **Magnitude:** 261.3 | **LOC:** 210 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 72.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (70.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_email` **(Many-Argument Workhorses)** (Impact: 146.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 72.809
  * `Betweenness (structural):` 0.041468 | `Closeness (structural):` 0.253968
  * `Imports (Out-Degree: 6):` .ALLOW_DISPLAY_NAME, .ALLOW_DOMAIN_LITERAL, .ALLOW_EMPTY_LOCAL, .ALLOW_QUOTED_LOCAL, .ALLOW_SMTPUTF8, .deliverability, .exceptions, .rfc_constants...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/email_validator/deliverability.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.772)
- **Top Global Matches:** file_cluster_5: 7.772, file_cluster_12: 9.382, file_cluster_7: 10.036
- **Magnitude:** 112.92 | **LOC:** 160 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 98.453; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.2%), Complexity Load (formerly Cognitive Load) (68.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_email_deliverability` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* # Check that the domain resolves to an MX record. If there is no MX record, # try an A or AAAA recor...
  * `caching_resolver` **(Generic / Templated Code)** (Impact: 8.4)
  * `is_global_addr` **(Defensive Guards)** (Impact: 1.7)
    * *Intent:* # If there was no MX record, fall back to an A or AAA record # (RFC 5321 Section 5). Check A first s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 98.453
  * `Betweenness (structural):` 0.019841 | `Closeness (structural):` 0.277056
  * `Imports (Out-Degree: 2):` .DEFAULT_TIMEOUT, .exceptions, dns.exception, dns.resolver, ipaddress, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/tests/mocked_dns_response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.062)
- **Top Global Matches:** file_cluster_5: 7.062, file_cluster_7: 8.299, file_cluster_12: 8.57
- **Magnitude:** 96.48 | **LOC:** 128 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 37.265; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (73.1%), Connectivity (formerly Api Exposure) (60.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* # Special-case a domain to create a timeout. if key[0].to_text() == "timeout.com.": raise dns.except...
  * `load` **(Compute Cores)** (Impact: 7.8)
  * `save` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* # Re-structure as a list with basic data types. data = [ { "query": { "name": key[0].to_text(omit_fi...
  * `MockedDnsResponseDataCleanup` **(Annotated & Test Methods)** (Impact: 4.5)
  * `put` **(Parameter Forwarders)** (Impact: 4.2)
    * *Intent:* # Build the DNS data by saving the live query response. if not BUILD_MOCKED_DNS_RESPONSE_DATA: raise...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.265
  * `Betweenness (structural):` 0.000595 | `Closeness (structural):` 0.095238
  * `Imports (Out-Degree: 1):` dns.exception, dns.rdataset, dns.resolver, email_validator.deliverability, json, os.path, pytest, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/tests/test_syntax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.58)
- **Top Global Matches:** file_cluster_4: 7.58, file_cluster_15: 9.784, file_cluster_11: 10.13
- **Magnitude:** 91.44 | **LOC:** 791 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 26.955; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Connectivity (formerly Api Exposure) (8.1%), Dead Code Surface (formerly Dead Code) (7.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pyisemail_tests` **(Compute Cores)** (Impact: 30.4)
  * `MakeValidatedEmail` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_email_valid` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* # These addresses do not require SMTPUTF8. See test_email_valid_intl_local_part # for addresses that...
  * `test_email_valid_only_if_quoted_local_part` **(Annotated & Test Methods)** (Impact: 2.3)
    * *Intent:* # These addresses are invalid with the default allow_quoted_local=False option. with pytest.raises(E...
  * `test_email_unsafe_character` **(Type Conversions)** (Impact: 2.3)
    * *Intent:* # Check for various unsafe characters that are permitted by the email # specs but should be disallow...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 37`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` email_validator, pytest, typing, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.217)
- **Top Global Matches:** file_cluster_5: 8.217, file_cluster_12: 8.88, file_cluster_0: 10.259
- **Magnitude:** 71.74 | **LOC:** 127 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 80.313; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.2%), Connectivity (formerly Api Exposure) (57.8%), Guard Balance (formerly Safety Score) (52.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Defensive Guards)** (Impact: 23.3)
  * `__getitem__` **(Compute Cores)** (Impact: 16.5)
  * `__getattr__` **(Compute Cores)** (Impact: 5.5)
  * `as_constructor` **(Defensive Guards)** (Impact: 4.7)
  * `as_dict` **(Generic / Templated Code)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 80.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.296703
  * `Imports (Out-Degree: 0):` typing, warnings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/email_validator/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 13.676)
- **Top Global Matches:** file_cluster_5: 13.676, file_cluster_9: 13.998, file_cluster_12: 14.445
- **Magnitude:** 33.98 | **LOC:** 62 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 31.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (64.6%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 14.3)
    * *Intent:* # The dns_resolver argument is for tests. # Set options from environment variables. options: Dict[st...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.537
  * `Betweenness (structural):` 0.001389 | `Closeness (structural):` 0.047619
  * `Imports (Out-Degree: 4):` .deliverability, .exceptions, .validate_email, json, os, sys, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/tests/test_main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.33)
- **Top Global Matches:** file_cluster_12: 8.33, file_cluster_7: 10.16, file_cluster_15: 10.437
- **Magnitude:** 33.3 | **LOC:** 68 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 26.955; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.2%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_main_multi_input` **(Defensive Guards)** (Impact: 2.3)
  * `test_main_single_good_input` **(Defensive Guards)** (Impact: 2.2)
  * `test_main_single_bad_input` **(Defensive Guards)** (Impact: 2.0)
  * `test_bytes_input` **(Defensive Guards)** (Impact: 1.4)
  * `test_dict_accessor` **(Defensive Guards)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` email_validator, email_validator.__main__, io, json, mocked_dns_response, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator/rfc_constants.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.286)
- **Top Global Matches:** file_cluster_2: 4.286, file_cluster_17: 6.076, file_cluster_13: 6.837
- **Magnitude:** 32.44 | **LOC:** 64 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 40.187; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.187
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.203008
  * `Imports (Out-Degree: 0):` re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/tests/test_deliverability.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.105)
- **Top Global Matches:** file_cluster_7: 9.105, file_cluster_5: 9.511, file_cluster_14: 9.859
- **Magnitude:** 29.34 | **LOC:** 87 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 26.955; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `put` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_deliverability_found` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_deliverability_fails` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_caching_dns_resolver` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_email_example_reserved_domain` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* # Since these all fail deliverabiltiy from a static list, # DNS deliverability checks do not arise. ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` email_validator, email_validator.deliverability, mocked_dns_response, pytest, re, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/tests/mocked-dns-answers.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.115)
- **Top Global Matches:** file_cluster_2: 2.115, file_cluster_17: 4.927, file_cluster_13: 6.282
- **Magnitude:** 18.36 | **LOC:** 168 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.354)
- **Top Global Matches:** file_cluster_2: 4.354, file_cluster_17: 5.178, file_cluster_13: 5.795
- **Magnitude:** 16.12 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 109.937; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (47.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 109.937
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.296703
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/email_validator/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.589)
- **Top Global Matches:** file_cluster_15: 6.589, file_cluster_2: 7.656, file_cluster_11: 7.862
- **Magnitude:** 15.66 | **LOC:** 104 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 124.733; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (30.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `caching_resolver` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* # Lazy load `deliverability` as it is slow to import (due to dns.resolver) from .deliverability impo...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 124.733
  * `Betweenness (structural):` 0.048611 | `Closeness (structural):` 0.304762
  * `Imports (Out-Degree: 5):` .deliverability, .exceptions, .types, .validate_email, .version, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/email_validator/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 48.16; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.16
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.203008
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `email_validator-2.3.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.844)
- **Top Global Matches:** file_cluster_2: 3.844, file_cluster_17: 5.084, file_cluster_13: 5.678
- **Magnitude:** 11.04 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 26.955; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 8.82 | **LOC:** 441 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 26.955; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` CHANGELOG.md, CONTRIBUTING.md, LICENSE
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 27 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator.egg-info/entry_points.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `email_validator-2.3.0/email_validator.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.955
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

- `email_validator-2.3.0/email_validator/__init__.py` -> **Severity: 4.853** (Bridge: 0.0486 * Flux: 99.8341%)
- `email_validator-2.3.0/email_validator/validate_email.py` -> **Severity: 4.147** (Bridge: 0.0415 * Flux: 100.0%)
- `email_validator-2.3.0/email_validator/deliverability.py` -> **Severity: 1.984** (Bridge: 0.0198 * Flux: 100.0%)
- `email_validator-2.3.0/email_validator/__main__.py` -> **Severity: 0.139** (Bridge: 0.0014 * Flux: 99.9994%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `email_validator-2.3.0/email_validator/validate_email.py` -> **Severity: 20.031** (Embedded: 0.254 * Error Risk: 78.8738%)
- `email_validator-2.3.0/email_validator/deliverability.py` -> **Severity: 19.183** (Embedded: 0.2771 * Error Risk: 69.2391%)
- `email_validator-2.3.0/email_validator/__init__.py` -> **Severity: 17.613** (Embedded: 0.3048 * Error Risk: 57.7931%)
- `email_validator-2.3.0/email_validator/types.py` -> **Severity: 15.508** (Embedded: 0.2967 * Error Risk: 52.2665%)
- `email_validator-2.3.0/email_validator/rfc_constants.py` -> **Severity: 12.568** (Embedded: 0.203 * Error Risk: 61.9096%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `email_validator-2.3.0/email_validator/__init__.py` -> **Severity: 12473.3** (Blast Radius: 124.733 * Doc Risk: 100.0%)
- `email_validator-2.3.0/email_validator/deliverability.py` -> **Severity: 9845.3** (Blast Radius: 98.453 * Doc Risk: 100.0%)
- `email_validator-2.3.0/email_validator/types.py` -> **Severity: 8031.3** (Blast Radius: 80.313 * Doc Risk: 100.0%)
- `email_validator-2.3.0/email_validator/validate_email.py` -> **Severity: 7280.9** (Blast Radius: 72.809 * Doc Risk: 100.0%)
- `email_validator-2.3.0/tests/mocked_dns_response.py` -> **Severity: 3726.5** (Blast Radius: 37.265 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 251 call pairs -- scoped 30.7%, unique 0.0%, ambiguous 1.2%, external 68.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 251 | 30.7% | 0.0% | 1.2% | 68.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `email_validator-2.3.0/email_validator/validate_email.py` | 4 | 20 | 3 |
| `email_validator-2.3.0/email_validator/deliverability.py` | 2 (+2 possible) | 4 | 24 |
| `email_validator-2.3.0/email_validator/types.py` | 2 | 3 | 3 |
| `email_validator-2.3.0/email_validator/__main__.py` | 1 | 3 | 0 |
| `email_validator-2.3.0/email_validator/syntax.py` | 1 | 1 | 24 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 4 | 4 | 0 |
| dns | 3 | 6 | 0 |
| idna | 1 | 1 | 0 |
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
