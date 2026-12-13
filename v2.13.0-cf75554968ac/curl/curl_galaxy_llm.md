# ARCHITECTURAL_BRIEF: curl
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/curl/curl` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2148 analyzed artifact(s), 248828 LOC.
- **Load-bearing artifact:** `lib/easy.c` -- 437 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/url.c` -- pulls in 63 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/vtls/openssl.c` at magnitude 4656.94 (structural weight, not risk).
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
| Total Artifacts | 4250 |
| Analyzed Artifacts (Scanned) | 2148 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2102 |
| Total LOC | 248828 |
| Volatility Index | 0.01 |
| % Scanned of codebase = | 50.5% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4564 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3651 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.905 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 16 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 966 | 194643 | 45.0% |
| MARKDOWN | 918 | 0 | 42.7% |
| PERL | 86 | 22400 | 4.0% |
| PYTHON | 47 | 10516 | 2.2% |
| PLAINTEXT | 34 | 0 | 1.6% |
| SHELL | 33 | 2424 | 1.5% |
| YAML | 28 | 5783 | 1.3% |
| M4 | 27 | 12284 | 1.3% |
| CPP | 2 | 196 | 0.1% |
| MAKEFILE | 2 | 193 | 0.1% |
| DOCKERFILE | 1 | 10 | 0.0% |
| REXX | 1 | 4 | 0.0% |
| BATCH | 1 | 246 | 0.0% |
| JSON | 1 | 111 | 0.0% |
| HTML | 1 | 18 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2148 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 48%, Declarative / Non-Code 18%, Large Core Modules (3) 9%, Many-Argument Workhorses Files 6%, Large Core Modules 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1196 | 55.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 952 | 44.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2102*

**Composition by Extension & Reason:**
- `no_extension`: 1899x Unsupported Format (.undeterminable), 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (Machine-Generated Source Code Signature: 89 LOC)
- `.cmake`: 30x Excluded (Unsupported Extension: '.cmake')
- `.am`: 19x Excluded (Unsupported Extension: '.am')
- `.com`: 19x Excluded (Unsupported Extension: '.com')
- `.prm`: 8x Excluded (Unsupported Extension: '.prm')
- `.txt`: 3x Excluded (ignored directory: LICENSES)
- `.sln`: 3x Excluded (Unsupported Extension: '.sln')
- `.words`: 2x Unsupported Format (.words)
- `.toml`: 1x Unsupported Format (.toml), 1x Excluded (Unsupported Extension: '.toml')
- `.rc`: 1x Excluded (Unsupported Extension: '.rc'), 1x Unsupported Format (.rc)
- `.vcxproj`: 2x Excluded (Unsupported Extension: '.vcxproj')
- `.filters`: 2x Excluded (Unsupported Extension: '.filters')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.el`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.curl`: 1x Unsupported Format (.curl)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.2 | 26.9 | 18.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.1 | 46.7 | 57.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.5 | 7.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.0 | 2.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 62.9 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.1 | 0.4 | 0.3 | 1.1 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 98.5 | 21.4 | 14.9 | 5.6 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4159 | 546 | 4 | `lib/vquic/curl_ngtcp2.c` |
| cleanup | 593 | 159 | 0 | `tests/runtests.pl` |
| guards | 11466 | 995 | 12 | `lib/vtls/openssl.c` |
| danger | 1525 | 283 | 1 | `tests/http/testenv/curl.py` |
| concurrency | 185 | 63 | 0 | `tests/http/conftest.py` |
| connectivity | 5646 | 798 | 7 | `configure.ac` |
| io | 1403 | 249 | 1 | `.github/workflows/distcheck.yml` |
| crypto | 9 | 1 | 0 | `tests/http/testenv/certs.py` |
| ipc | 332 | 102 | 0 | `scripts/delta` |
| time | 290 | 66 | 0 | `tests/runtests.pl` |
| serialization | 6 | 4 | 0 | `.github/scripts/shellcheck-ci.sh` |
| regex | 1856 | 114 | 0 | `tests/runtests.pl` |
| events | 1519 | 80 | 0 | `m4/curl-functions.m4` |
| tests | 1014 | 39 | 0 | `tests/http/test_02_download.py` |
| docs | 543 | 108 | 0 | `lib/cfilters.h` |
| debt | 1958 | 321 | 1 | `tests/ech_tests.sh` |
| mutation | 59533 | 928 | 59 | `tests/libtest/lib557.c` |
| dead_code | 1987 | 737 | 1 | `lib/cfilters.c` |
| credential | 137 | 24 | 0 | `scripts/mk-ca-bundle.pl` |
| threat | 154 | 20 | 0 | `tests/unit/unit1658.c` |
| ml_ai | 124 | 27 | 0 | `tests/runtests.pl` |
| ui | 8 | 3 | 0 | `scripts/managen` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `.github/workflows/distcheck.yml` (Hits: 55)
- `tests/http/test_07_upload.py` (Hits: 52)
- `tests/ech_tests.sh` (Hits: 44)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **easy.c** (`lib/easy.c`) — 437 inbound connections
2. **mprintf.c** (`lib/mprintf.c`) — 414 inbound connections
3. **setopt.c** (`lib/setopt.c`) — 385 inbound connections
4. **curl_setup.h** (`lib/curl_setup.h`) — 298 inbound connections
5. **first.h** (`tests/libtest/first.h`) — 251 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **url.c** (`lib/url.c`) — 63 outbound dependencies
2. **curl_setup.h** (`lib/curl_setup.h`) — 50 outbound dependencies
3. **http.c** (`lib/http.c`) — 45 outbound dependencies
4. **openssl.c** (`lib/vtls/openssl.c`) — 43 outbound dependencies
5. **easy.c** (`lib/easy.c`) — 39 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `singletest_check` **(Many-Argument Workhorses)** (@ `tests/runtests.pl`) -> Impact: **510.2** | LOC: 679
  * *Intent:* ####################################################################### # Verify test succeeded
- `ossl_connect_step2` **(Many-Argument Workhorses)** (@ `lib/vtls/openssl.c`) -> Impact: **509.9** | LOC: 1400
- `opt_string` **(Many-Argument Workhorses)** (@ `src/tool_getparam.c`) -> Impact: **416.8** | LOC: 536
  * *Intent:* /* opt_string handles string options */
- `startservers` **(Compute Cores)** (@ `tests/servers.pm`) -> Impact: **392.2** | LOC: 660
  * *Intent:* ####################################################################### # startservers() starts all the named servers # # 0 for success # 1 for an err...
- `setopt_cptr` **(Many-Argument Workhorses)** (@ `lib/setopt.c`) -> Impact: **368.8** | LOC: 695
- `parsefmt` **(Many-Argument Workhorses)** (@ `lib/mprintf.c`) -> Impact: **367.9** | LOC: 426
- `opt_bool` **(Many-Argument Workhorses)** (@ `src/tool_getparam.c`) -> Impact: **325.2** | LOC: 385
  * *Intent:* /* opt_bool is the function that handles boolean options */
- `ssh_statemachine` **(Many-Argument Workhorses)** (@ `lib/vssh/libssh2.c`) -> Impact: **308.6** | LOC: 447
  * *Intent:* /* * ssh_statemachine() runs the SSH state machine as far as it can without * blocking and without reaching the end. The data the pointer 'block' poin...
- `http_connect` **(Many-Argument Workhorses)** (@ `tests/server/sws.c`) -> Impact: **296.2** | LOC: 389
- `myssh_statemach_act` **(Many-Argument Workhorses)** (@ `lib/vssh/libssh.c`) -> Impact: **288.7** | LOC: 407
  * *Intent:* /* * ssh_statemach_act() runs the SSH state machine as far as it can without * blocking and without reaching the end. The data the pointer 'block' poi...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib` | 265 | 82544.56 | 32.34% | 15.65% |
| `lib/vtls` | 31 | 19006.56 | 34.82% | 9.11% |
| `src` | 91 | 17656.46 | 28.59% | 14.66% |
| `tests/libtest` | 262 | 16189.62 | 20.9% | 0.0% |
| `tests` | 56 | 13983.72 | 26.81% | 0.0% |
| `tests/server` | 14 | 8958.1 | 28.22% | 0.0% |
| `tests/http` | 32 | 6858.66 | 28.57% | 0.0% |
| `docs/examples` | 135 | 6735.28 | 35.35% | 0.0% |
| `lib/vssh` | 5 | 5433.02 | 41.39% | 7.68% |
| `tests/http/testenv` | 13 | 4676.38 | 30.45% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/curlx/warnless.c` -> **99.516%** Exposure
- `lib/uint-bset.c` -> **99.1865%** Exposure
- `lib/uint-table.c` -> **99.0893%** Exposure
- `lib/curlx/timeval.c` -> **98.5748%** Exposure
- `lib/bufref.c` -> **98.4733%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/scripts/randcurl.pl` -> **100.0%** Exposure
- `scripts/badwords` -> **100.0%** Exposure
- `scripts/cd2cd` -> **100.0%** Exposure
- `scripts/cd2nroff` -> **100.0%** Exposure
- `scripts/checksrc-all.pl` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/cfilters.c` -> **48** Orphaned Functions | **0** Duplicates
- `tests/http/test_07_upload.py` -> **39** Orphaned Functions | **0** Duplicates
- `tests/http/test_02_download.py` -> **38** Orphaned Functions | **0** Duplicates
- `m4/curl-functions.m4` -> **37** Orphaned Functions | **0** Duplicates
- `lib/vtls/vtls.c` -> **32** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `scripts/mk-ca-bundle.pl` -> **100.0%** Exposure
- `docs/examples/cacertinmem.c` -> **100.0%** Exposure
- `docs/examples/usercertinmem.c` -> **100.0%** Exposure
- `lib/vtls/x509asn1.c` -> **73.8141%** Exposure
- `lib/vtls/schannel_verify.c` -> **16.3812%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4570` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/vtls/openssl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.002)
- **Top Global Matches:** file_cluster_6: 9.002, file_cluster_8: 10.16, file_cluster_4: 16.53
- **Magnitude:** 4656.94 | **LOC:** 5520 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 70.9%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **43**; blast radius 0.241; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (96.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 99.5595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ossl_connect_step2` **(Many-Argument Workhorses)** (Impact: 509.9)
  * `Curl_ossl_ctx_init` **(Many-Argument Workhorses)** (Impact: 180.7)
  * `client_cert` **(Many-Argument Workhorses)** (Impact: 157.2)
  * `ossl_verifyhost` **(Many-Argument Workhorses)** (Impact: 112.6)
    * *Intent:* */
  * `ossl_init_ech` **(Many-Argument Workhorses)** (Impact: 87.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 523 instances
* *State Mutation (weighted view):* 1599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 831`, Structural Keywords (return/def/void/export) `structural_boundaries: 756`, Calls & Signatures With Arguments `args: 236`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 138`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 553`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 43`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 138`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.241
  * `Betweenness (structural):` 0.000477 | `Closeness (structural):` 0.061784
  * `Imports (Out-Degree: 52):` connect.h, curl_setup.h, curl_trc.h, base64.h, inet_pton.h, strcopy.h, strdup.h, strerr.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/http.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_8: 6.316, file_cluster_6: 12.421, file_cluster_4: 21.039
- **Magnitude:** 4643.78 | **LOC:** 5020 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 47.3%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **45**; blast radius 0.404; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.0%), Complexity Load (formerly Cognitive Load) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.3146% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_on_response` **(Many-Argument Workhorses)** (Impact: 210.2)
  * `Curl_http_follow` **(Many-Argument Workhorses)** (Impact: 148.2)
  * `http_add_hd` **(Many-Argument Workhorses)** (Impact: 142.4)
  * `http_rw_hd` **(Many-Argument Workhorses)** (Impact: 119.6)
  * `Curl_add_custom_headers` **(Many-Argument Workhorses)** (Impact: 111.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 600 instances
* *State Mutation (weighted view):* 1811
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 843`, Structural Keywords (return/def/void/export) `structural_boundaries: 638`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 113`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 611`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 45`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 110`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.404
  * `Betweenness (structural):` 0.002009 | `Closeness (structural):` 0.088777
  * `Imports (Out-Degree: 85):` altsvc.h, inet.h, bufref.h, cfilters.h, connect.h, content_encoding.h, cookie.h, curl_setup.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `lib/ftp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.218)
- **Top Global Matches:** file_cluster_6: 7.218, file_cluster_8: 10.56, file_cluster_4: 14.788
- **Magnitude:** 3734.22 | **LOC:** 4500 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 60.8%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **36**; blast radius 0.281; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ftp_pp_statemachine` **(Many-Argument Workhorses)** (Impact: 175.3)
  * `ftp_done` **(Many-Argument Workhorses)** (Impact: 169.9)
    * *Intent:* /*********************************************************************** * * ftp_done() * * The DONE...
  * `ftp_state_pasv_resp` **(Many-Argument Workhorses)** (Impact: 93.5)
  * `ftp_state_quote` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `ftp_port_parse_string` **(Many-Argument Workhorses)** (Impact: 88.5)
    * *Intent:* /* * Parse the CURLOPT_FTPPORT string * "(ipv4|ipv6|domain|interface)?(:port(-range)?)?" * and extra...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 482 instances
* *State Mutation (weighted view):* 1473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 707`, Structural Keywords (return/def/void/export) `structural_boundaries: 669`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 177`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 509`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 36`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.281
  * `Betweenness (structural):` 0.000567 | `Closeness (structural):` 0.086541
  * `Imports (Out-Degree: 67):` inet.h, cf-socket.h, cfilters.h, connect.h, curl_addrinfo.h, curl_ctype.h, curl_range.h, curl_setup.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/tool_getparam.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.997)
- **Top Global Matches:** file_cluster_8: 6.997, file_cluster_6: 17.864, file_cluster_3: 19.259
- **Magnitude:** 3631.46 | **LOC:** 3155 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 65.2%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 0.337; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `opt_string` **(Many-Argument Workhorses)** (Impact: 416.8)
    * *Intent:* /* opt_string handles string options */
  * `opt_bool` **(Many-Argument Workhorses)** (Impact: 325.2)
    * *Intent:* /* opt_bool is the function that handles boolean options */
  * `getparameter` **(Many-Argument Workhorses)** (Impact: 138.0)
  * `opt_file` **(Many-Argument Workhorses)** (Impact: 99.9)
    * *Intent:* /* opt_file handles file options */
  * `parse_args` **(Compute Cores)** (Impact: 62.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 590 instances
* *State Mutation (weighted view):* 1774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 727`, Structural Keywords (return/def/void/export) `structural_boundaries: 512`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* State Mutation `state_mutation: 594`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.337
  * `Betweenness (structural):` 0.000187 | `Closeness (structural):` 0.002963
  * `Imports (Out-Degree: 35):` tool_cb_prg.h, tool_cfgable.h, tool_filetime.h, tool_formparse.h, tool_getparam.h, tool_help.h, tool_helpers.h, tool_libinfo.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/multi.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.805)
- **Top Global Matches:** file_cluster_6: 6.805, file_cluster_4: 7.556, file_cluster_16: 15.095
- **Magnitude:** 3161.68 | **LOC:** 4169 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 39.6%
- **Blast Radius:** changing it is visible to **120** in-repo importer(s); it depends on **25**; blast radius 3.197; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multi_runsingle` **(Many-Argument Workhorses)** (Impact: 174.1)
  * `curl_multi_setopt` **(Many-Argument Workhorses)** (Impact: 94.2)
  * `multi_winsock_select` **(Many-Argument Workhorses)** (Impact: 89.3)
  * `multi_wait` **(Many-Argument Workhorses)** (Impact: 75.2)
  * `Curl_multi_pollset` **(Many-Argument Workhorses)** (Impact: 73.3)
    * *Intent:* /* Initializes `poll_set` with the current socket poll actions needed * for transfer `data`. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 395 instances
* *State Mutation (weighted view):* 1222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 628`, Structural Keywords (return/def/void/export) `structural_boundaries: 618`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 141`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 432`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 25`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.197
  * `Betweenness (structural):` 0.005318 | `Closeness (structural):` 0.143169
  * `Imports (Out-Degree: 63):` bufref.h, cfilters.h, conncache.h, connect.h, curl_setup.h, curl_share.h, curl_trc.h, wait.h...
  * `Imported By (In-Degree: 120):` (Excluded from Brief to save tokens)

### `lib/url.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.625)
- **Top Global Matches:** file_cluster_6: 6.625, file_cluster_8: 11.43, file_cluster_4: 13.835
- **Magnitude:** 2941.78 | **LOC:** 3788 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 45.8%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **63**; blast radius 1.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.5%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 89.9281% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_proxy` **(Many-Argument Workhorses)** (Impact: 126.5)
    * *Intent:* /* * If this is supposed to use a proxy, we need to figure out the proxy * hostname, so that we can ...
  * `parseurlandfillconn` **(Many-Argument Workhorses)** (Impact: 121.7)
    * *Intent:* /* * Parse URL and fill in the relevant members of the connection struct. */
  * `parse_connect_to_slist` **(Many-Argument Workhorses)** (Impact: 92.0)
    * *Intent:* /* * Processes all strings in the "connect to" slist, and uses the "connect * to host" and "connect ...
  * `create_conn_helper_init_proxy` **(Many-Argument Workhorses)** (Impact: 81.2)
    * *Intent:* /* create_conn helper to parse and init proxy values. to be called after Unix socket init but before...
  * `override_login` **(Many-Argument Workhorses)** (Impact: 73.6)
    * *Intent:* /* * Override the login details from the URL with that in the CURLOPT_USERPWD * option or a .netrc f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 394 instances
* *State Mutation (weighted view):* 1313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 536`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* State Mutation `state_mutation: 525`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 63`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.096
  * `Betweenness (structural):` 0.004134 | `Closeness (structural):` 0.128124
  * `Imports (Out-Degree: 97):` Iphlpapi.h, altsvc.h, inet.h, bufref.h, cfilters.h, conncache.h, connect.h, cookie.h...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `lib/vssh/libssh2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.559)
- **Top Global Matches:** file_cluster_4: 7.559, file_cluster_6: 7.668, file_cluster_16: 14.374
- **Magnitude:** 2736.92 | **LOC:** 3867 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 71.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.0%), Guard Balance (formerly Safety Score) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ssh_statemachine` **(Many-Argument Workhorses)** (Impact: 308.6)
    * *Intent:* /* * ssh_statemachine() runs the SSH state machine as far as it can without * blocking and without r...
  * `sftp_upload_init` **(Many-Argument Workhorses)** (Impact: 87.3)
  * `sftp_quote` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `sftp_quote_stat` **(Many-Argument Workhorses)** (Impact: 63.6)
  * `ssh_knownhost` **(Many-Argument Workhorses)** (Impact: 63.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 318 instances
* *State Mutation (weighted view):* 986
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 616`, Structural Keywords (return/def/void/export) `structural_boundaries: 690`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 138`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 350`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 23`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 40):` inet.h, cfilters.h, connect.h, curl_setup.h, curl_trc.h, base64.h, fopen.h, strparse.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/setopt.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.263)
- **Top Global Matches:** file_cluster_8: 6.263, file_cluster_6: 16.395, file_cluster_3: 20.772
- **Magnitude:** 2696.92 | **LOC:** 2933 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 40.6%
- **Blast Radius:** changing it is visible to **385** in-repo importer(s); it depends on **20**; blast radius 14.902; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.5%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setopt_cptr` **(Many-Argument Workhorses)** (Impact: 368.8)
  * `setopt_long_bool` **(Many-Argument Workhorses)** (Impact: 172.3)
  * `setopt_long_net` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `setopt_long_proto` **(Many-Argument Workhorses)** (Impact: 91.0)
  * `setopt_func` **(Many-Argument Workhorses)** (Impact: 79.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 374 instances
* *State Mutation (weighted view):* 1134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 625`, Structural Keywords (return/def/void/export) `structural_boundaries: 543`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 386`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.902
  * `Betweenness (structural):` 0.006653 | `Closeness (structural):` 0.174178
  * `Imports (Out-Degree: 38):` altsvc.h, bufref.h, content_encoding.h, curl_setup.h, curl_share.h, curl_trc.h, strdup.h, escape.h...
  * `Imported By (In-Degree: 385):` (Excluded from Brief to save tokens)

### `tests/servers.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.232)
- **Top Global Matches:** file_cluster_6: 9.232, file_cluster_8: 9.524, file_cluster_4: 17.013
- **Magnitude:** 2527.86 | **LOC:** 3220 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 0.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (62.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Complexity Load (formerly Cognitive Load) (37.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startservers` **(Compute Cores)** (Impact: 392.2)
    * *Intent:* ####################################################################### # startservers() starts all ...
  * `verifyhttp` **(Many-Argument Workhorses)** (Impact: 72.8)
    * *Intent:* ####################################################################### # Verify that the server tha...
  * `verifyhttptls` **(Many-Argument Workhorses)** (Impact: 55.2)
    * *Intent:* ####################################################################### # Verify that the non-stunne...
  * `runsshserver` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* ####################################################################### # Start the ssh (scp/sftp) s...
  * `verifyrtsp` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* ####################################################################### # Verify that the server tha...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 957
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 559`, Structural Keywords (return/def/void/export) `structural_boundaries: 745`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 335`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.314
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001396
  * `Imports (Out-Degree: 6):` File::Temp, IO::Socket, POSIX, Time::HiRes, base, globalconfig, gnutls, pathhelp...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/vssh/libssh.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_4: 7.436, file_cluster_6: 7.573, file_cluster_16: 14.278
- **Magnitude:** 2402.72 | **LOC:** 3015 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 61.8%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `myssh_statemach_act` **(Many-Argument Workhorses)** (Impact: 288.7)
    * *Intent:* /* * ssh_statemach_act() runs the SSH state machine as far as it can without * blocking and without ...
  * `myssh_is_known` **(Many-Argument Workhorses)** (Impact: 97.7)
    * *Intent:* /* Multiple options: * 1. data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5] is set with an MD5 * hash (9...
  * `myssh_in_SFTP_QUOTE` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `myssh_in_UPLOAD_INIT` **(Many-Argument Workhorses)** (Impact: 71.4)
  * `myssh_connect` **(Many-Argument Workhorses)** (Impact: 43.8)
    * *Intent:* /* * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to * do protocol-specif...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 336 instances
* *State Mutation (weighted view):* 1041
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 495`, Structural Keywords (return/def/void/export) `structural_boundaries: 515`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 98`
* *Risk/State:* State Mutation `state_mutation: 369`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 23`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 34):` inet.h, cfilters.h, connect.h, curl_setup.h, curl_trc.h, strparse.h, fcntl.h, hostip.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/runtests.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.749)
- **Top Global Matches:** file_cluster_6: 6.749, file_cluster_4: 9.639, file_cluster_8: 16.531
- **Magnitude:** 2367.84 | **LOC:** 3372 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.7%), Complexity Load (formerly Cognitive Load) (47.0%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `singletest_check` **(Many-Argument Workhorses)** (Impact: 510.2)
    * *Intent:* ####################################################################### # Verify test succeeded
  * `checksystemfeatures` **(I/O & Config Routines)** (Impact: 99.2)
    * *Intent:* ####################################################################### # Check & display informatio...
  * `displaylogs` **(Compute Cores)** (Impact: 75.6)
  * `singletest_shouldrun` **(I/O & Config Routines)** (Impact: 57.0)
    * *Intent:* ####################################################################### # Verify that this test case...
  * `singletest` **(Many-Argument Workhorses)** (Impact: 53.5)
    * *Intent:* ####################################################################### # Run a single specified tes...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 382 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 1211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 643`, Structural Keywords (return/def/void/export) `structural_boundaries: 520`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 447`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 39`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` Digest::MD5, File::Basename, I18N::Langinfo, List::Util, POSIX, Time::HiRes, appveyor, azure...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/http2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_4: 6.308, file_cluster_6: 8.512, file_cluster_16: 12.557
- **Magnitude:** 2338.32 | **LOC:** 3028 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 61.3%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **22**; blast radius 0.438; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_header` **(Many-Argument Workhorses)** (Impact: 113.7)
    * *Intent:* /* frame->hd.type is either NGHTTP2_HEADERS or NGHTTP2_PUSH_PROMISE */
  * `h2_submit` **(Many-Argument Workhorses)** (Impact: 83.0)
  * `on_stream_frame` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `cf_h2_send` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `h2_progress_ingress` **(Many-Argument Workhorses)** (Impact: 51.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 283 instances
* *State Mutation (weighted view):* 896
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 391`, Structural Keywords (return/def/void/export) `structural_boundaries: 571`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 176`
* *Risk/State:* State Mutation `state_mutation: 330`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 22`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.438
  * `Betweenness (structural):` 0.000777 | `Closeness (structural):` 0.095386
  * `Imports (Out-Degree: 48):` bufq.h, bufref.h, cfilters.h, connect.h, curl_setup.h, curl_trc.h, base64.h, dynbuf.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tests/libtest/lib557.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.399)
- **Top Global Matches:** file_cluster_9: 7.399, file_cluster_16: 7.665, file_cluster_2: 8.642
- **Magnitude:** 2336.2 | **LOC:** 1560 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (97.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.3%), Complexity Load (formerly Cognitive Load) (27.8%), Connectivity (formerly Api Exposure) (1.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_unsigned_int_formatting` **(I/O & Config Routines)** (Impact: 10.5)
  * `test_signed_int_formatting` **(I/O & Config Routines)** (Impact: 10.5)
  * `test_unsigned_long_formatting` **(I/O & Config Routines)** (Impact: 10.5)
  * `test_signed_long_formatting` **(I/O & Config Routines)** (Impact: 10.5)
  * `test_curl_off_t_formatting` **(I/O & Config Routines)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 119 instances
* *State Mutation (weighted view):* 2177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 1939`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` first.h, locale.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/server/sws.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.375)
- **Top Global Matches:** file_cluster_3: 9.375, file_cluster_8: 30.085, file_cluster_1: 40.267
- **Magnitude:** 2331.26 | **LOC:** 2484 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 84.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (75.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.3%), Complexity Load (formerly Cognitive Load) (40.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_connect` **(Many-Argument Workhorses)** (Impact: 296.2)
  * `test_sws` **(Many-Argument Workhorses)** (Impact: 226.9)
  * `sws_ProcessRequest` **(Many-Argument Workhorses)** (Impact: 201.5)
  * `sws_send_doc` **(Many-Argument Workhorses)** (Impact: 126.4)
    * *Intent:* /* returns -1 on failure */
  * `sws_get_request` **(Many-Argument Workhorses)** (Impact: 72.7)
    * *Intent:* /* returns 1 if the connection should be serviced again immediately, 0 if there is no data waiting, ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 366 instances
* *State Mutation (weighted view):* 1131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 483`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 399`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 39`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` first.h, tcp.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/tool_operate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.044)
- **Top Global Matches:** file_cluster_8: 6.044, file_cluster_6: 15.13, file_cluster_3: 22.095
- **Magnitude:** 2206.04 | **LOC:** 2414 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 53.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **39**; blast radius 0.247; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `retrycheck` **(Many-Argument Workhorses)** (Impact: 185.3)
  * `create_single` **(Many-Argument Workhorses)** (Impact: 170.1)
    * *Intent:* /* create a transfer */
  * `operate` **(Many-Argument Workhorses)** (Impact: 86.6)
  * `setup_outfile` **(Many-Argument Workhorses)** (Impact: 73.2)
  * `post_per_transfer` **(Many-Argument Workhorses)** (Impact: 57.5)
    * *Intent:* /* * Call this after a transfer has completed. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 288 instances
* *State Mutation (weighted view):* 889
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 421`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 63`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 313`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Imports & Includes `import: 39`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.000931
  * `Imports (Out-Degree: 75):` config2setopts.h, nonblock.h, fabdef.h, locale.h, in.h, dos.h, select.h, tool_cb_hdr.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/mime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.613)
- **Top Global Matches:** file_cluster_4: 5.613, file_cluster_6: 9.562, file_cluster_16: 11.849
- **Magnitude:** 2179.88 | **LOC:** 2229 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 87.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **15**; blast radius 1.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Complexity Load (formerly Cognitive Load) (73.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Curl_mime_prepare_headers` **(Many-Argument Workhorses)** (Impact: 154.0)
  * `cr_mime_read` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* /* Real client reader to installed client callbacks. */
  * `readback_part` **(Many-Argument Workhorses)** (Impact: 68.9)
    * *Intent:* /* Readback a mime part. */
  * `read_part_content` **(Many-Argument Workhorses)** (Impact: 61.3)
    * *Intent:* /* Read a non-encoded part content. */
  * `encoder_qp_read` **(Many-Argument Workhorses)** (Impact: 60.9)
    * *Intent:* /* Quoted-printable encoder. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 307 instances
* *State Mutation (weighted view):* 945
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 331`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 56`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.442
  * `Betweenness (structural):` 0.000653 | `Closeness (structural):` 0.119704
  * `Imports (Out-Degree: 29):` curl_setup.h, curl_trc.h, base64.h, basename.h, dynbuf.h, fopen.h, strcopy.h, strdup.h...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `lib/vquic/curl_ngtcp2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.296)
- **Top Global Matches:** file_cluster_4: 6.296, file_cluster_16: 10.196, file_cluster_6: 11.015
- **Magnitude:** 2145.78 | **LOC:** 2951 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.9%)
- **Documentation Coverage:** 98.2456% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `h3_stream_open` **(Many-Argument Workhorses)** (Impact: 67.9)
  * `cf_ngtcp2_query` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `cf_ngtcp2_connect` **(Many-Argument Workhorses)** (Impact: 63.2)
  * `cf_ngtcp2_send` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `cf_progress_egress` **(Many-Argument Workhorses)** (Impact: 53.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 269 instances
* *State Mutation (weighted view):* 853
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 369`, Structural Keywords (return/def/void/export) `structural_boundaries: 609`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 218`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 315`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 34`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 0.001585 | `Closeness (structural):` 0.08012
  * `Imports (Out-Degree: 57):` bufref.h, cf-socket.h, cfilters.h, connect.h, curl_setup.h, curl_trc.h, dynbuf.h, fopen.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/urlapi.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.393)
- **Top Global Matches:** file_cluster_8: 6.393, file_cluster_6: 17.187, file_cluster_3: 19.765
- **Magnitude:** 2141.02 | **LOC:** 2001 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **12**; blast radius 0.959; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `curl_url_set` **(Many-Argument Workhorses)** (Impact: 166.2)
  * `urlget_url` **(Many-Argument Workhorses)** (Impact: 137.8)
  * `curl_url_get` **(Many-Argument Workhorses)** (Impact: 85.2)
  * `dedotdotify` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `urlget_format` **(Many-Argument Workhorses)** (Impact: 58.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 861
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 419`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 291`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 76`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.959
  * `Betweenness (structural):` 0.000565 | `Closeness (structural):` 0.092525
  * `Imports (Out-Degree: 26):` curl_memrchr.h, curl_setup.h, inet_ntop.h, inet_pton.h, strdup.h, strparse.h, escape.h, idn.h...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `lib/vtls/schannel.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.689)
- **Top Global Matches:** file_cluster_8: 5.689, file_cluster_6: 12.931, file_cluster_4: 21.681
- **Magnitude:** 2136.06 | **LOC:** 2875 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 69.2%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.232; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `schannel_recv` **(Many-Argument Workhorses)** (Impact: 153.6)
  * `get_client_cert` **(Many-Argument Workhorses)** (Impact: 109.0)
  * `schannel_connect_step2` **(Many-Argument Workhorses)** (Impact: 100.0)
  * `schannel_recv_renegotiate` **(Many-Argument Workhorses)** (Impact: 97.1)
    * *Intent:* first to complete the renegotiation. */
  * `schannel_shutdown` **(Many-Argument Workhorses)** (Impact: 69.6)
    * *Intent:* if the SSL connection failed (eg connection made but failed handshake). */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 887
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 408`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 329`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Imports & Includes `import: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.232
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000465
  * `Imports (Out-Degree: 43):` connect.h, curl_setup.h, curl_sha256.h, curl_trc.h, fopen.h, multibyte.h, strdup.h, strparse.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/vtls/gtls.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.518)
- **Top Global Matches:** file_cluster_6: 5.518, file_cluster_4: 10.37, file_cluster_8: 14.732
- **Magnitude:** 1941.76 | **LOC:** 2315 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.241; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.4%)
- **Documentation Coverage:** 99.0991% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Curl_gtls_verifyserver` **(Many-Argument Workhorses)** (Impact: 214.2)
  * `gtls_client_init` **(Many-Argument Workhorses)** (Impact: 110.2)
  * `Curl_gtls_ctx_init` **(Many-Argument Workhorses)** (Impact: 97.3)
  * `gtls_populate_creds` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `gtls_shutdown` **(Many-Argument Workhorses)** (Impact: 50.6)
    * *Intent:* /* * This function is called to shut down the SSL layer but keep the * socket open (CCC - Clear Comm...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 241 instances
* *State Mutation (weighted view):* 744
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 351`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 105`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 262`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 12`, Imports & Includes `import: 22`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.241
  * `Betweenness (structural):` 0.00033 | `Closeness (structural):` 0.06181
  * `Imports (Out-Degree: 34):` connect.h, curl_setup.h, curl_trc.h, fopen.h, strdup.h, abstract.h, crypto.h, gnutls.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/vtls/wolfssl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.852)
- **Top Global Matches:** file_cluster_6: 7.852, file_cluster_8: 10.381, file_cluster_4: 15.402
- **Magnitude:** 1807.7 | **LOC:** 2293 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 64.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 0.241; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Curl_wssl_ctx_init` **(Many-Argument Workhorses)** (Impact: 271.4)
  * `wssl_handshake` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `wssl_populate_x509_store` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `wssl_setup_session` **(Many-Argument Workhorses)** (Impact: 53.6)
  * `wssl_connect` **(Many-Argument Workhorses)** (Impact: 53.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 198 instances
* *State Mutation (weighted view):* 613
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 361`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 217`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 19`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.241
  * `Betweenness (structural):` 0.000206 | `Closeness (structural):` 0.06181
  * `Imports (Out-Degree: 34):` connect.h, curl_setup.h, curl_trc.h, base64.h, strcopy.h, strdup.h, httpsrr.h, progress.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/imap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.046)
- **Top Global Matches:** file_cluster_6: 6.046, file_cluster_4: 12.02, file_cluster_8: 13.383
- **Magnitude:** 1783.52 | **LOC:** 2327 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 51.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.2%), Complexity Load (formerly Cognitive Load) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `imap_endofresp` **(Many-Argument Workhorses)** (Impact: 120.3)
    * *Intent:* /*********************************************************************** * * imap_endofresp() * * Ch...
  * `imap_state_capability_resp` **(Many-Argument Workhorses)** (Impact: 77.5)
    * *Intent:* /* For CAPABILITY responses */
  * `imap_parse_url_path` **(Many-Argument Workhorses)** (Impact: 73.4)
    * *Intent:* /*********************************************************************** * * imap_parse_url_path() *...
  * `imap_perform` **(Many-Argument Workhorses)** (Impact: 73.2)
    * *Intent:* /*********************************************************************** * * imap_perform() * * This...
  * `imap_state_listsearch_resp` **(Many-Argument Workhorses)** (Impact: 68.9)
    * *Intent:* /* For LIST and SEARCH responses */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 645
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 82`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 219`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 27`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 44):` inet.h, bufref.h, cfilters.h, connect.h, curl_sasl.h, curl_setup.h, curl_trc.h, dynbuf.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/ftpserver.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.975)
- **Top Global Matches:** file_cluster_4: 5.975, file_cluster_6: 10.25, file_cluster_15: 11.404
- **Magnitude:** 1711.04 | **LOC:** 3374 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.4%), Complexity Load (formerly Cognitive Load) (28.8%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PASV_ftp` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `eXsysread` **(Many-Argument Workhorses)** (Impact: 48.7)
    * *Intent:* #********************************************************************** # eXsysread is a wrapper aro...
  * `customize` **(Compute Cores)** (Impact: 47.9)
    * *Intent:* #********************************************************************** # customize configures test ...
  * `RETR_ftp` **(Compute Cores)** (Impact: 38.2)
  * `APPEND_imap` **(Compute Cores)** (Impact: 30.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 244 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 759
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 509`, Structural Keywords (return/def/void/export) `structural_boundaries: 522`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 271`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 79`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` Digest::MD5, File::Basename, IPC::Open2, NODATACONN, NODATACONN150, NODATACONN421, NODATACONN425, PASVBADIP...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/http/testenv/curl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.255)
- **Top Global Matches:** file_cluster_5: 8.255, file_cluster_12: 9.348, file_cluster_4: 10.228
- **Magnitude:** 1658.24 | **LOC:** 1309 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **16**; blast radius 2.872; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.8%), Complexity Load (formerly Cognitive Load) (44.9%), Connectivity (formerly Api Exposure) (39.2%)
- **Documentation Coverage:** 98.7261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_complete_args` **(Many-Argument Workhorses)** (Impact: 107.7)
  * `check_response` **(Many-Argument Workhorses)** (Impact: 63.8)
  * `_run` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 41.8)
  * `check_stats_timeline` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* # check timings reported on a transfer for consistency s = self._stats[idx] url = s['url_effective']...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 233 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 287`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.872
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016764
  * `Imports (Out-Degree: 1):` .env, datetime, functools, json, logging, os, psutil, re...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `lib/cf-socket.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.954)
- **Top Global Matches:** file_cluster_6: 5.954, file_cluster_4: 9.466, file_cluster_8: 16.019
- **Magnitude:** 1645.68 | **LOC:** 2256 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 57.9%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **31**; blast radius 0.625; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.2%)
- **Documentation Coverage:** 95.9459% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bindlocal` **(Many-Argument Workhorses)** (Impact: 142.0)
  * `cf_socket_open` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `cf_socket_query` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `cf_socket_send` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `tcpkeepalive` **(Many-Argument Workhorses)** (Impact: 45.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 728
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 346`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 264`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Imports & Includes `import: 31`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.625
  * `Betweenness (structural):` 0.000769 | `Closeness (structural):` 0.109397
  * `Imports (Out-Degree: 42):` inet.h, cf-socket.h, cfilters.h, conncache.h, connect.h, curl_addrinfo.h, curl_setup.h, curl_trc.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/scripts/randcurl.pl` (PERL) | Magnitude: 135.54 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 57), State Mutation (state_mutation: 29), Branches & Conditionals (branch: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/libtest/lib1308.c` (C) | Magnitude: 17.1 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Pointers & Addressing (pointers: 19), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `scripts/cmakelint.sh` (SHELL) | Magnitude: 1.27 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 2)
- `tests/libtest/lib558.c` (C) | Magnitude: 15.04 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/tool_vms.c` (C) | Magnitude: 70.4 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Preprocessor Directives & Macros (macros: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/http/test_30_vsftpd.py` (PYTHON) | Magnitude: 192.56 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Variable Declarations (core_var_decl: 92), snake_case Names (design_snake_case: 92), State Mutation (state_mutation: 79)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/libtest/lib1500.c` (C) | Magnitude: 26.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Pointers & Addressing (pointers: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `tests/libtest/lib560.c` (C) | Magnitude: 8.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Pointers & Addressing (pointers: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2)
- `.github/workflows/windows.yml` (YAML) | Magnitude: 338.94 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1016), Branches & Conditionals (branch: 101), Short-Circuit Boolean Operators (short_circuit: 94), Global State (globals: 83)
- `lib/escape.c` (C) | Magnitude: 189.64 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Pointers & Addressing (pointers: 47), Branches & Conditionals (branch: 25), State Mutation (state_mutation: 25)
- `lib/curlx/timediff.c` (C) | Magnitude: 53.56 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Pointers & Addressing (pointers: 13), State Mutation (state_mutation: 11), Preprocessor Directives & Macros (macros: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `docs/examples/httpput.c` (C) | Magnitude: 47.38 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Pointers & Addressing (pointers: 11), Preprocessor Directives & Macros (macros: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `docs/examples/smtp-ssl.c` (C) | Magnitude: 44.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 10)
- `docs/examples/threaded.c` (C) | Magnitude: 44.36 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 8), Pointers & Addressing (pointers: 8)
- `tests/http/test_11_unix.py` (PYTHON) | Magnitude: 67.98 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 17)
- `tests/libtest/lib1301.c` (C) | Magnitude: 10.38 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/unit/unit3214.c` (C) | Magnitude: 13.56 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Preprocessor Directives & Macros (macros: 15), Pointers & Addressing (pointers: 4)
- `docs/examples/smtp-mail.c` (C) | Magnitude: 42.8 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 10)
- `tests/libtest/lib1545.c` (C) | Magnitude: 3.22 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Pointers & Addressing (pointers: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2)
- `docs/examples/smtp-authzid.c` (C) | Magnitude: 42.36 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 9)
- `docs/examples/sftpget.c` (C) | Magnitude: 26.96 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Pointers & Addressing (pointers: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `docs/examples/https.c` (C) | Magnitude: 14.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3)
- `.github/workflows/distcheck.yml` (YAML) | Magnitude: 112.3 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 319), File & Network I/O (io: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Function Declarations (func_start: 27)
- `projects/OS400/make-include.sh` (SHELL) | Magnitude: 46.56 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 17), Variable Declarations (core_var_decl: 11), State Mutation (state_mutation: 10)
- `scripts/singleuse.pl` (PERL) | Magnitude: 42.64 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Branches & Conditionals (branch: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Global State (globals: 13)
- `docs/examples/http3-present.c` (C) | Magnitude: 10.36 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Branches & Conditionals (branch: 4), Pointers & Addressing (pointers: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/vssh/libssh2.c` (C) | Magnitude: 2736.92 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2661), Pointers & Addressing (pointers: 1110), Structural Keywords (return/def/void/export) (structural_boundaries: 690), Branches & Conditionals (branch: 616)
- `lib/vssh/libssh.c` (C) | Magnitude: 2402.72 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2069), Pointers & Addressing (pointers: 944), Structural Keywords (return/def/void/export) (structural_boundaries: 515), Branches & Conditionals (branch: 495)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/curlx/strdup.c` (C) | Magnitude: 21.48 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Pointers & Addressing (pointers: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `scripts/spacecheck.pl` (PERL) | Magnitude: 131.5 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 188), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 42), State Mutation (state_mutation: 37)
- `src/tool_getpass.c` (C) | Magnitude: 104.1 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Preprocessor Directives & Macros (macros: 27), Pointers & Addressing (pointers: 22), State Mutation (state_mutation: 19)
- `docs/examples/imap-append.c` (C) | Magnitude: 46.52 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 11)
- `docs/examples/smtp-multi.c` (C) | Magnitude: 50.44 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Pointers & Addressing (pointers: 19), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `lib/url.c` -> Churn: **98.45%** | Cog Load: 80.3706% | Debt: 12.6731%
- `lib/vtls/openssl.c` -> Churn: **96.79%** | Cog Load: 75.6804% | Debt: 9.8679%
- `lib/multi.c` -> Churn: **95.91%** | Cog Load: 76.2892% | Debt: 17.662%
- `lib/ftp.c` -> Churn: **95.01%** | Cog Load: 76.6767% | Debt: 7.8102%
- `lib/http.c` -> Churn: **92.04%** | Cog Load: 81.6184% | Debt: 11.7737%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/servers.pm` -> **Viktor Szakats** (83.3% isolated ownership) | Magnitude: 2527.86
- `tests/libtest/lib557.c` -> **Viktor Szakats** (100.0% isolated ownership) | Magnitude: 2336.2
- `tests/server/sws.c` -> **Viktor Szakats** (84.6% isolated ownership) | Magnitude: 2331.26
- `lib/mime.c` -> **Viktor Szakats** (87.0% isolated ownership) | Magnitude: 2179.88
- `lib/mprintf.c` -> **Viktor Szakats** (82.4% isolated ownership) | Magnitude: 1576.04

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/easy.c` -> **Severity: 1.762** (Bridge: 0.0176 * Flux: 99.9998%)
- `lib/setopt.c` -> **Severity: 0.665** (Bridge: 0.0067 * Flux: 100.0%)
- `lib/multi.c` -> **Severity: 0.532** (Bridge: 0.0053 * Flux: 99.9999%)
- `lib/url.c` -> **Severity: 0.413** (Bridge: 0.0041 * Flux: 100.0%)
- `lib/vquic/vquic.c` -> **Severity: 0.276** (Bridge: 0.0028 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/mprintf.c` -> **Severity: 18.204** (Embedded: 0.2235 * Error Risk: 81.4639%)
- `lib/setopt.c` -> **Severity: 13.011** (Embedded: 0.1742 * Error Risk: 74.699%)
- `lib/easy.c` -> **Severity: 12.72** (Embedded: 0.1869 * Error Risk: 68.0642%)
- `lib/curl_setup.h` -> **Severity: 12.215** (Embedded: 0.2452 * Error Risk: 49.8169%)
- `lib/memdebug.c` -> **Severity: 12.184** (Embedded: 0.1838 * Error Risk: 66.2843%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/mprintf.c` -> **Severity: 1628.3** (Blast Radius: 16.283 * Doc Risk: 100.0%)
- `lib/setopt.c` -> **Severity: 1490.2** (Blast Radius: 14.902 * Doc Risk: 100.0%)
- `lib/easy.c` -> **Severity: 1317.8** (Blast Radius: 16.173 * Doc Risk: 81.4815%)
- `lib/memdebug.c` -> **Severity: 1037.6** (Blast Radius: 10.376 * Doc Risk: 100.0%)
- `lib/strerror.c` -> **Severity: 791.3** (Blast Radius: 7.913 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1819 literal sites + 5 sites through wrappers = 1824
- **`memory_alloc`:** 120 literal sites + 12 sites through wrappers = 132
- **`panics_and_aborts`:** 533 literal sites + 2 sites through wrappers = 535

- `CURLX_MALLOC` (macro, memory_alloc, primitive): 6 call sites in 1 files -- `lib/curlx/fopen.c`
- `runnerabort` (function, debug_prints, primitive): 3 call sites in 1 files -- `tests/runner.pm`
- `init_memory` (function, memory_alloc, primitive): 2 call sites in 1 files -- `docs/examples/http2-pushinmemory.c`
- `prefixline` (function, debug_prints, primitive): 2 call sites in 1 files -- `scripts/managen`
- `addsock` (function, memory_alloc, primitive): 1 call sites in 1 files -- `docs/examples/ephiperfifo.c`
- `addsock` (function, memory_alloc, primitive): 1 call sites in 1 files -- `docs/examples/evhiperfifo.c`
- `addsock` (function, memory_alloc, primitive): 1 call sites in 1 files -- `docs/examples/hiperfifo.c`
- `create_curl_context` (function, memory_alloc, primitive): 1 call sites in 1 files -- `docs/examples/multi-event.c`
- `get_file_content` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testutil.pm`
- `get_sha256_base64` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testutil.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 36306 call pairs -- scoped 37.3%, unique 19.0%, ambiguous 0.7%, external 43.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 29217 | 36.4% | 23.1% | 0.3% | 40.2% |
| python | 3727 | 54.5% | 0.0% | 3.9% | 41.7% |
| perl | 1846 | 41.2% | 0.0% | 0.1% | 58.7% |
| m4 | 1124 | 1.6% | 10.3% | 0.0% | 88.1% |
| shell | 351 | 25.1% | 0.0% | 0.0% | 74.9% |
| cpp | 37 | 27.0% | 5.4% | 0.0% | 67.6% |
| batch | 4 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 871 source files by call graph, 244 headers by include count, 1033 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/easy.c` | 437 | 593 | 570 |
| `lib/mprintf.c` | 414 | 741 | 1553 |
| `lib/setopt.c` | 385 | 427 | 476 |
| `lib/strerror.c` | 230 | 277 | 509 |
| `lib/memdebug.c` | 211 | 799 | 1818 |

| Header | Files that include it |
|---|---|
| `lib/curl_setup.h` | 298 |
| `include/curl/curl.h` | 151 |
| `lib/urldata.h` | 142 |
| `lib/curl_trc.h` | 104 |
| `src/tool_setup.h` | 80 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 30 | 30 | 0 |
| openssl | 21 | 414 | 207 |
| wolfssl | 10 | 136 | 83 |
| c-ares | 9 | 48 | 25 |
| gnutls | 6 | 127 | 84 |
| mbedtls | 5 | 94 | 62 |
| nghttp2 | 4 | 147 | 47 |
| libssh2 | 3 | 118 | 66 |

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
