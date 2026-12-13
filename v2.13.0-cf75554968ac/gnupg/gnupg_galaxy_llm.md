# ARCHITECTURAL_BRIEF: gnupg
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/gpg/gnupg.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 987 analyzed artifact(s), 299160 LOC.
- **Load-bearing artifact:** `common/util.h` -- 217 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `g10/gpg.c` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `dirmngr/dns.c` at magnitude 10216.3 (structural weight, not risk).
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
| Total Artifacts | 1365 |
| Analyzed Artifacts (Scanned) | 987 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 378 |
| Total LOC | 299160 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 72.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.438 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1583 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4832 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 489 | 283458 | 49.5% |
| PLAINTEXT | 273 | 189 | 27.7% |
| SCHEME | 109 | 4948 | 11.0% |
| SHELL | 43 | 2767 | 4.4% |
| M4 | 41 | 4932 | 4.2% |
| MARKDOWN | 13 | 0 | 1.3% |
| XML | 5 | 0 | 0.5% |
| MAKEFILE | 4 | 1630 | 0.4% |
| CSS | 2 | 57 | 0.2% |
| PERL | 2 | 30 | 0.2% |
| HTML | 1 | 46 | 0.1% |
| RUBY | 1 | 25 | 0.1% |
| PHP | 1 | 16 | 0.1% |
| PYTHON | 1 | 17 | 0.1% |
| BATCH | 1 | 23 | 0.1% |
| LIVECODE | 1 | 1022 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 797 |
| unknown | unknown | 189 |
| latin-1 | latin-1-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Declarative / Non-Code 24%, Many-Argument Workhorses Files 16%, Large Core Modules (3) 10%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 701 | 71.0% |
| Unknown | 189 | 19.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 97 | 9.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 378*

**Composition by Extension & Reason:**
- `.png`: 48x Excluded (Explicitly Denied Extension: '.png')
- `.asc`: 43x Excluded (Unsupported Extension: '.asc')
- `no_extension`: 18x Unsupported Format (.undeterminable), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 72 LOC)
- `.po`: 28x Excluded (Unsupported Extension: '.po')
- `.texi`: 24x Excluded (Unsupported Extension: '.texi')
- `.am`: 20x Excluded (Unsupported Extension: '.am'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 20x Excluded (Binary Format Detected), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pem`: 21x Excluded (Unsupported Extension: '.pem')
- `.rc`: 10x Excluded (Unsupported Extension: '.rc'), 6x Unsupported Format (.rc)
- `.h`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.scm`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jpg`: 9x Excluded (Explicitly Denied Extension: '.jpg')
- `.c`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 47 LOC)
- `.der`: 5x Excluded (Explicitly Denied Extension: '.der')
- `.ico`: 4x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 37.6 | 20.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.7 | 43.2 | 59.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.4 | 11.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 30.2 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.1 | 2.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 49.6 | 31.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 55.3 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 61.0 | 1.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2204 | 273 | 6 | `g10/test-stubs.c` |
| cleanup | 338 | 67 | 0 | `dirmngr/dns.c` |
| guards | 14069 | 507 | 43 | `dirmngr/dns.c` |
| danger | 1777 | 275 | 5 | `autogen.sh` |
| concurrency | 26 | 13 | 0 | `build-aux/mkinstalldirs` |
| connectivity | 5917 | 513 | 16 | `dirmngr/dns.c` |
| io | 814 | 210 | 1 | `build-aux/speedo.mk` |
| crypto | 0 | 0 | 0 | - |
| ipc | 136 | 28 | 0 | `build-aux/speedo.mk` |
| time | 63 | 23 | 0 | `common/gettime.c` |
| serialization | 15 | 2 | 0 | `build-aux/speedo.mk` |
| regex | 82 | 22 | 0 | `autogen.sh` |
| events | 6090 | 264 | 17 | `g10/gpg.c` |
| tests | 17 | 9 | 0 | `common/t-name-value.c` |
| docs | 44 | 26 | 0 | `g10/encrypt.c` |
| debt | 2221 | 333 | 6 | `build-aux/speedo.mk` |
| mutation | 87381 | 469 | 258 | `scd/app-p15.c` |
| dead_code | 2371 | 375 | 8 | `g10/test-stubs.c` |
| credential | 76 | 11 | 0 | `tools/der-to-pem` |
| threat | 84 | 22 | 0 | `common/t-convert.c` |
| ml_ai | 220 | 27 | 0 | `dirmngr/dns.c` |
| ui | 7 | 4 | 0 | `build-aux/speedo/w32/g4wihelp.c` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `build-aux/speedo.mk` (Hits: 76)
- `dirmngr/dns.c` (Hits: 56)
- `artwork/icons/index.html` (Hits: 49)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.h** (`common/util.h`) — 217 inbound connections
2. **stringhelp.c** (`common/stringhelp.c`) — 166 inbound connections
3. **i18n.h** (`common/i18n.h`) — 165 inbound connections
4. **logging.h** (`common/logging.h`) — 80 inbound connections
5. **sysutils.c** (`common/sysutils.c`) — 80 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **gpg.c** (`g10/gpg.c`) — 42 outbound dependencies
2. **dns.c** (`dirmngr/dns.c`) — 35 outbound dependencies
3. **dirmngr.c** (`dirmngr/dirmngr.c`) — 34 outbound dependencies
4. **http.c** (`dirmngr/http.c`) — 32 outbound dependencies
5. **sysutils.c** (`common/sysutils.c`) — 29 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Many-Argument Workhorses)** (@ `g10/gpg.c`) -> Impact: **1966.4** | LOC: 3233
- `main` **(Many-Argument Workhorses)** (@ `sm/gpgsm.c`) -> Impact: **813.1** | LOC: 1471
- `keyedit_menu` **(Many-Argument Workhorses)** (@ `g10/keyedit.c`) -> Impact: **699.3** | LOC: 968
- `parse_key_parameter_part` **(Many-Argument Workhorses)** (@ `g10/keygen.c`) -> Impact: **612.9** | LOC: 411
  * *Intent:* /* Helper for parse_key_parameter_part_parameter_string for one part of the * specification string; i.e. ALGO/FLAGS. If STRING is NULL or empty * succ...
- `import_one_real` **(Many-Argument Workhorses)** (@ `g10/import.c`) -> Impact: **581.2** | LOC: 547
  * *Intent:* /* * Try to import one keyblock. Return an error only in serious cases, * but never for an invalid keyblock. It uses log_error to increase * the inter...
- `do_validate_chain` **(Many-Argument Workhorses)** (@ `sm/certchain.c`) -> Impact: **537.5** | LOC: 669
- `parse_key` **(Many-Argument Workhorses)** (@ `g10/parse-packet.c`) -> Impact: **505.8** | LOC: 592
- `main` **(Many-Argument Workhorses)** (@ `tools/gpg-connect-agent.c`) -> Impact: **504.8** | LOC: 812
- `ask_algo` **(Many-Argument Workhorses)** (@ `g10/keygen.c`) -> Impact: **454.7** | LOC: 382
  * *Intent:* /* Ask for an algorithm. The function returns the algorithm id to * create. If ADDMODE is false the function won't show an option to * create the prim...
- `sign_uids` **(Many-Argument Workhorses)** (@ `g10/keyedit.c`) -> Impact: **451.7** | LOC: 606
  * *Intent:* /* * Loop over all LOCUSR and sign the uids after asking. If no user id * is marked, all user ids will be signed; if some user_ids are marked * only t...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/openpgp/samplemsgs` | 52 | 255001.0 | 0.0% | 0.0% |
| `tests/openpgp/privkeys` | 47 | 235000.0 | 0.0% | 0.0% |
| `g10` | 105 | 109715.38 | 50.24% | 33.15% |
| `tests/openpgp/samplekeys` | 19 | 90001.0 | 0.0% | 0.0% |
| `tests/openpgp` | 93 | 86401.06 | 1.72% | 0.0% |
| `tests/cms/samplekeys` | 16 | 75001.0 | 0.0% | 0.0% |
| `tests/cms` | 29 | 65203.32 | 0.8% | 0.0% |
| `dirmngr` | 65 | 43092.16 | 41.63% | 24.04% |
| `scd` | 23 | 40688.62 | 53.67% | 16.69% |
| `tests/openpgp/tofu/cross-sigs` | 9 | 40001.6 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `g10/test-stubs.c` -> **100.0%** Exposure
- `tools/no-libgcrypt.c` -> **99.9985%** Exposure
- `g10/gpgv.c` -> **99.9954%** Exposure
- `common/t-support.c` -> **99.9911%** Exposure
- `g10/zlib-riscos.h` -> **99.9777%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `agent/call-daemon.c` -> **100.0%** Exposure
- `agent/call-pinentry.c` -> **100.0%** Exposure
- `agent/call-scd.c` -> **100.0%** Exposure
- `agent/command-ssh.c` -> **100.0%** Exposure
- `agent/command.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `g10/test-stubs.c` -> **59** Orphaned Functions | **0** Duplicates
- `g10/gpgv.c` -> **55** Orphaned Functions | **0** Duplicates
- `common/stringhelp.c` -> **46** Orphaned Functions | **0** Duplicates
- `g10/misc.c` -> **42** Orphaned Functions | **0** Duplicates
- `g10/call-agent.c` -> **36** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/openpgp/ecc.scm` -> **100.0%** Exposure
- `tests/openpgp/signed-messages.scm` -> **100.0%** Exposure
- `tools/der-to-pem` -> **100.0%** Exposure
- `tools/gpg-card.c` -> **49.708%** Exposure
- `tests/openpgp/armor.scm` -> **39.7469%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `21` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3634` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `dirmngr/dns.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.134)
- **Top Global Matches:** file_cluster_4: 9.134, file_cluster_16: 10.882, file_cluster_15: 11.995
- **Magnitude:** 10216.3 | **LOC:** 11687 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.666; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.1%)
- **Documentation Coverage:** 99.6067% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dns_res_exec` **(Many-Argument Workhorses)** (Impact: 270.1)
  * `dns_so_check` **(Compute Cores)** (Impact: 154.9)
  * `dns_resconf_loadfile` **(Many-Argument Workhorses)** (Impact: 129.4)
  * `dns_ai_nextent` **(Many-Argument Workhorses)** (Impact: 117.2)
  * `dns_p_push` **(Many-Argument Workhorses)** (Impact: 83.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1634 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 5046
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1708`, Structural Keywords (return/def/void/export) `structural_boundaries: 2389`, Calls & Signatures With Arguments `args: 924`, Function Declarations `func_start: 494`, Class / Struct Declarations `class_start: 350`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1778`, Commented-Out Code `dead_code: 18`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 56`, Public / Exported Surface `api: 255`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 295`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.666
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009687
  * `Imports (Out-Degree: 2):` inet.h, assert.h, cache.h, config.h, ctype.h, dns.h, err.h, errno.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `g10/keygen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.327)
- **Top Global Matches:** file_cluster_8: 9.327, file_cluster_3: 15.979, file_cluster_6: 21.174
- **Magnitude:** 8743.02 | **LOC:** 7360 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **25**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_key_parameter_part` **(Many-Argument Workhorses)** (Impact: 612.9)
    * *Intent:* /* Helper for parse_key_parameter_part_parameter_string for one part of the * specification string; ...
  * `ask_algo` **(Many-Argument Workhorses)** (Impact: 454.7)
    * *Intent:* /* Ask for an algorithm. The function returns the algorithm id to * create. If ADDMODE is false the ...
  * `do_generate_keypair` **(Many-Argument Workhorses)** (Impact: 217.8)
  * `generate_keypair` **(Many-Argument Workhorses)** (Impact: 189.5)
    * *Intent:* /* * Generate a keypair (fname is only used in batch mode) If * CARD_SERIALNO is not NULL the functi...
  * `parse_key_parameter_string` **(Many-Argument Workhorses)** (Impact: 175.3)
    * *Intent:* * eddsa := Use algorithm EdDSA. * ecdh := Use algorithm ECDH. * v5 := Create version 5 key * * There...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1227 instances
* *State Mutation (weighted view):* 3827
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1342`, Structural Keywords (return/def/void/export) `structural_boundaries: 430`, Calls & Signatures With Arguments `args: 267`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 58`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 1373`, FIXME / HACK Markers `fragile_debt: 34`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 127`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.022984
  * `Imports (Out-Degree: 54):` host2net.h, i18n.h, mbox-util.h, shareddefs.h, status.h, ttyio.h, util.h, call-agent.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `scd/app-p15.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.547)
- **Top Global Matches:** file_cluster_3: 7.547, file_cluster_8: 18.206, file_cluster_6: 31.027
- **Magnitude:** 8167.82 | **LOC:** 6743 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.581; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.9%), Guard Balance (formerly Safety Score) (82.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_ef_aodf` **(Many-Argument Workhorses)** (Impact: 448.7)
  * `do_sign` **(Many-Argument Workhorses)** (Impact: 384.0)
  * `read_p15_info` **(Compute Cores)** (Impact: 233.2)
    * *Intent:* /* Get all the basic information from the pkcs#15 card, check the
  * `read_ef_pukdf` **(Many-Argument Workhorses)** (Impact: 206.4)
  * `read_ef_cdf` **(Many-Argument Workhorses)** (Impact: 203.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1317 instances
* *State Mutation (weighted view):* 4079
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1223`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1445`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 121`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` host2net.h, i18n.h, openpgpdefs.h, tlv.h, apdu.h, config.h, errno.h, iso7816.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scd/app-openpgp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.296)
- **Top Global Matches:** file_cluster_8: 10.296, file_cluster_3: 14.373, file_cluster_6: 22.607
- **Magnitude:** 7748.34 | **LOC:** 6791 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.607; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ecc_writekey` **(Many-Argument Workhorses)** (Impact: 290.6)
  * `do_decipher` **(Many-Argument Workhorses)** (Impact: 273.4)
  * `do_change_pin` **(Many-Argument Workhorses)** (Impact: 259.6)
  * `rsa_writekey` **(Many-Argument Workhorses)** (Impact: 246.6)
  * `do_setattr` **(Many-Argument Workhorses)** (Impact: 201.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1108 instances
* *State Mutation (weighted view):* 3409
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1188`, Structural Keywords (return/def/void/export) `structural_boundaries: 445`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1193`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 178`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.607
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.005351
  * `Imports (Out-Degree: 22):` host2net.h, i18n.h, openpgpdefs.h, tlv.h, util.h, config.h, errno.h, iso7816.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `g10/keyedit.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.188)
- **Top Global Matches:** file_cluster_8: 11.188, file_cluster_3: 13.971, file_cluster_6: 23.421
- **Magnitude:** 7021.54 | **LOC:** 7228 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **28**; blast radius 0.634; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keyedit_menu` **(Many-Argument Workhorses)** (Impact: 699.3)
  * `sign_uids` **(Many-Argument Workhorses)** (Impact: 451.7)
    * *Intent:* /* * Loop over all LOCUSR and sign the uids after asking. If no user id * is marked, all user ids wi...
  * `keyedit_print_one_sig` **(Many-Argument Workhorses)** (Impact: 210.4)
    * *Intent:* /* * Print information about a signature (rc is its status), check it * and return true if the signa...
  * `show_key_with_all_names` **(Many-Argument Workhorses)** (Impact: 208.1)
    * *Intent:* /*
  * `show_key_with_all_names_colon` **(Many-Argument Workhorses)** (Impact: 138.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 924 instances
* *State Mutation (weighted view):* 2854
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1229`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1006`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.634
  * `Betweenness (structural):` 0.000203 | `Closeness (structural):` 0.023091
  * `Imports (Out-Degree: 61):` host2net.h, i18n.h, iobuf.h, mbox-util.h, status.h, ttyio.h, util.h, call-agent.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `g10/gpg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.627)
- **Top Global Matches:** file_cluster_8: 7.627, file_cluster_6: 10.819, file_cluster_4: 19.142
- **Magnitude:** 5110.34 | **LOC:** 6035 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **42**; blast radius 0.961; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 1966.4)
  * `check_permissions` **(Many-Argument Workhorses)** (Impact: 118.9)
    * *Intent:* Returns true if the item is unsafe. */
  * `print_mds` **(Many-Argument Workhorses)** (Impact: 71.1)
  * `list_config` **(Compute Cores)** (Impact: 67.2)
    * *Intent:* for frontends. */
  * `set_cmd` **(Compute Cores)** (Impact: 64.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 717 instances
* *State Mutation (weighted view):* 2206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1328`, Structural Keywords (return/def/void/export) `structural_boundaries: 522`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 772`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.961
  * `Betweenness (structural):` 0.004272 | `Closeness (structural):` 0.031421
  * `Imports (Out-Degree: 96):` asshelp.h, comopt.h, compliance.h, gc-opt-flags.h, i18n.h, init.h, iobuf.h, mbox-util.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `g10/import.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.562)
- **Top Global Matches:** file_cluster_8: 8.562, file_cluster_3: 16.455, file_cluster_6: 20.475
- **Magnitude:** 5011.6 | **LOC:** 4946 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 0.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import_one_real` **(Many-Argument Workhorses)** (Impact: 581.2)
    * *Intent:* /* * Try to import one keyblock. Return an error only in serious cases, * but never for an invalid k...
  * `merge_blocks` **(Many-Argument Workhorses)** (Impact: 238.2)
    * *Intent:* /* * compare and merge the blocks * * o compare the signatures: If we already have this signature, c...
  * `impex_filter_getval` **(Many-Argument Workhorses)** (Impact: 197.9)
    * *Intent:* /* Helper for apply_*_filter in import.c and export.c and also used by
  * `read_block` **(Many-Argument Workhorses)** (Impact: 173.3)
    * *Intent:* /* Read the next keyblock from stream A. Meta data (ring trust * packets) are only considered if OPT...
  * `delete_inv_parts` **(Many-Argument Workhorses)** (Impact: 142.9)
    * *Intent:* /* Delete all parts which are invalid and those signatures whose * public key algorithm is not avail...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 624 instances
* *State Mutation (weighted view):* 1904
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 855`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 656`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.651
  * `Betweenness (structural):` 0.00024 | `Closeness (structural):` 0.022984
  * `Imports (Out-Degree: 56):` i18n.h, init.h, mbox-util.h, membuf.h, recsel.h, status.h, ttyio.h, util.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `g10/distsigkey.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `g10/t-keydb-get-keyblock.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `g10/t-stutter-data.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/key_g10code_pete1.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/key_g10code_theo1.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/plain-1.cms.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/plain-2.cms.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/plain-3.cms.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/plain-large.cms.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/32100C27173EF6E9C4E9A25D3D69F86D37A4F939.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/68A638998DFABAC510EA645CE34F9686B2EDF7EA.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/8D6D17B4B94BBE8304926C016D2C5C7805EB6705.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/credential_private_encrypted_3DES.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/credential_private_encrypted_AES256.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/cryptlib-key.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/edward.tester@demo.gnupg.com.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/nistp256-openssl-self-signed.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cms/samplekeys/opensc-test.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/openpgp/verify.scm` (SCHEME) | Magnitude: 15.98 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Closures & Lambdas (closures: 6), Process Exit, Eval & Shell Execution (high_risk_execution: 4), File & Network I/O (io: 3)
- `tests/openpgp/encrypt.scm` (SCHEME) | Magnitude: 16.86 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Closures & Lambdas (closures: 12), Branches & Conditionals (branch: 3), File & Network I/O (io: 1)
- `tests/openpgp/armdetachm.scm` (SCHEME) | Magnitude: 15.32 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Closures & Lambdas (closures: 2), File & Network I/O (io: 1), Comprehensions & Collection Pipelines (comprehensions: 1)
- `tests/openpgp/detachm.scm` (SCHEME) | Magnitude: 15.32 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Closures & Lambdas (closures: 2), File & Network I/O (io: 1), Comprehensions & Collection Pipelines (comprehensions: 1)
- `tests/tpm2dtests/all-tests.scm` (SCHEME) | Magnitude: 12.56 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Tab Indentation (indent_tabs: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `sm/passphrase.c` (C) | Magnitude: 56.1 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 9), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `build-aux/potomo` (SHELL) | Magnitude: 29.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 33), Space Indentation (indent_spaces: 24), Calls & Signatures With Arguments (args: 8), Print / Console Output (debug_prints: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `build-aux/getswdb.sh` (SHELL) | Magnitude: 223.4 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 175), Variable Declarations (core_var_decl: 50), State Mutation (state_mutation: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `dirmngr/misc.c` (C) | Magnitude: 585.18 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 414), State Mutation (state_mutation: 112), Pointers & Addressing (pointers: 112), Branches & Conditionals (branch: 81)
- `m4/pkg.m4` (M4) | Magnitude: 30.62 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 50), Space Indentation (indent_spaces: 24), Tab Indentation (indent_tabs: 15), Function Declarations (func_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `common/localename.c` (C) | Magnitude: 48.72 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Preprocessor Directives & Macros (macros: 13), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `dirmngr/t-support.c` (C) | Magnitude: 4.02 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 7), Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Explicit Casts & Conversions (explicit_casts: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/migrations/issue2276.scm` (SCHEME) | Magnitude: 14.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), File & Network I/O (io: 1), Closures & Lambdas (closures: 1)
- `tests/openpgp/shell.scm` (SCHEME) | Magnitude: 15.5 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 3), Tab Indentation (indent_tabs: 3), File & Network I/O (io: 2)
- `tests/openpgp/gpgtar.scm` (SCHEME) | Magnitude: 8.54 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Closures & Lambdas (closures: 4), Branches & Conditionals (branch: 3), File & Network I/O (io: 3)
- `tests/cms/sign.scm` (SCHEME) | Magnitude: 15.32 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Closures & Lambdas (closures: 2), File & Network I/O (io: 1)
- `m4/autobuild.m4` (M4) | Magnitude: 4.44 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structured Logging (telemetry: 6), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `tests/asschk.c` (C) | Magnitude: 907.24 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 632), Pointers & Addressing (pointers: 178), Branches & Conditionals (branch: 173), State Mutation (state_mutation: 146)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `common/asshelp.c` (C) | Magnitude: 689.68 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 511), Branches & Conditionals (branch: 102), State Mutation (state_mutation: 92), Pointers & Addressing (pointers: 88)
- `sm/server.c` (C) | Magnitude: 1348.3 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1217), Pointers & Addressing (pointers: 270), Branches & Conditionals (branch: 267), State Mutation (state_mutation: 222)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `kbx/keybox-util.c` (C) | Magnitude: 68.02 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Branches & Conditionals (branch: 12), State Mutation (state_mutation: 11), Pointers & Addressing (pointers: 10)
- `sm/fingerprint.c` (C) | Magnitude: 361.06 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 293), State Mutation (state_mutation: 69), Branches & Conditionals (branch: 56), Variable Declarations (core_var_decl: 52)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `g10/keygen.c` -> **NIIBE Yutaka** (100.0% isolated ownership) | Magnitude: 8743.02
- `scd/app-p15.c` -> **Mario Haustein** (100.0% isolated ownership) | Magnitude: 8167.82
- `scd/app-openpgp.c` -> **Werner Koch** (100.0% isolated ownership) | Magnitude: 7748.34
- `g10/keyedit.c` -> **Sam James via Gnupg-devel** (100.0% isolated ownership) | Magnitude: 7021.54
- `g10/gpg.c` -> **Werner Koch** (100.0% isolated ownership) | Magnitude: 5110.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `g10/gpg.c` -> **Severity: 0.427** (Bridge: 0.0043 * Flux: 100.0%)
- `g10/misc.c` -> **Severity: 0.24** (Bridge: 0.0024 * Flux: 99.9997%)
- `g10/getkey.c` -> **Severity: 0.202** (Bridge: 0.002 * Flux: 100.0%)
- `g10/keyid.c` -> **Severity: 0.186** (Bridge: 0.0019 * Flux: 100.0%)
- `g10/keydb.c` -> **Severity: 0.106** (Bridge: 0.0011 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `common/stringhelp.c` -> **Severity: 16.55** (Embedded: 0.1955 * Error Risk: 84.6663%)
- `common/logging.h` -> **Severity: 11.376** (Embedded: 0.1867 * Error Risk: 60.9318%)
- `common/sysutils.c` -> **Severity: 9.827** (Embedded: 0.1499 * Error Risk: 65.5544%)
- `common/utf8conv.c` -> **Severity: 9.697** (Embedded: 0.1182 * Error Risk: 82.0117%)
- `common/gettime.c` -> **Severity: 8.715** (Embedded: 0.1086 * Error Risk: 80.2184%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `common/util.h` -> **Severity: 3989.7** (Blast Radius: 39.897 * Doc Risk: 100.0%)
- `common/stringhelp.c` -> **Severity: 1323.1** (Blast Radius: 13.231 * Doc Risk: 100.0%)
- `common/logging.h` -> **Severity: 1185.6** (Blast Radius: 11.856 * Doc Risk: 100.0%)
- `common/t-support.c` -> **Severity: 1054.1** (Blast Radius: 10.541 * Doc Risk: 100.0%)
- `tests/pkits/common.sh` -> **Severity: 898.0** (Blast Radius: 8.98 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1152 literal sites + 23 sites through wrappers = 1175
- **`memory_alloc`:** 91 literal sites + 785 sites through wrappers = 876
- **`panics_and_aborts`:** 463 literal sites + 42 sites through wrappers = 505

- `xtrymalloc` (macro, memory_alloc, primitive): 395 call sites in 132 files -- `common/dotlock.c`
- `xtrycalloc` (macro, memory_alloc, primitive): 224 call sites in 101 files -- `common/dotlock.c`
- `xtrymalloc_secure` (macro, memory_alloc, via gcry_malloc_secure): 36 call sites in 18 files -- `common/util.h`
- `dirmngr_exit` (function, panics_and_aborts, primitive): 20 call sites in 3 files -- `dirmngr/dirmngr.c`
- `gcry_malloc_secure` (function, memory_alloc, primitive): 17 call sites in 8 files -- `tools/no-libgcrypt.c`
- `init_membuf_secure` (function, memory_alloc, via xtrymalloc_secure): 15 call sites in 8 files -- `common/membuf.c`
- `wrong_args` (function, debug_prints, primitive): 11 call sites in 1 files -- `sm/gpgsm.c`
- `dns_p_make` (function, memory_alloc, primitive): 10 call sites in 1 files -- `dirmngr/dns.c`
- `xstrdup` (function, memory_alloc, primitive): 9 call sites in 1 files -- `doc/yat2m.c`
- `wrong_args` (function, debug_prints, primitive): 6 call sites in 1 files -- `g13/g13.c`
- `wrong_args` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `tools/gpg-wks-server.c`
- `xcalloc` (function, memory_alloc, primitive): 6 call sites in 1 files -- `doc/yat2m.c`
*(+39 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 43951 call pairs -- scoped 28.3%, unique 10.3%, ambiguous 1.7%, external 59.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 42084 | 29.1% | 10.7% | 1.7% | 58.5% |
| scheme | 751 | 11.3% | 0.5% | 3.6% | 84.6% |
| livecode | 459 | 0.0% | 0.0% | 0.0% | 100.0% |
| m4 | 356 | 3.1% | 2.0% | 0.0% | 94.9% |
| shell | 274 | 44.2% | 0.0% | 0.7% | 55.1% |
| ruby | 11 | 0.0% | 0.0% | 0.0% | 100.0% |
| makefile | 8 | 0.0% | 0.0% | 0.0% | 100.0% |
| python | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 413 source files by call graph, 147 headers by include count, 427 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `common/stringhelp.c` | 153 (+15 possible) | 534 | 836 |
| `common/sysutils.c` | 80 | 188 | 291 |
| `common/gettime.c` | 74 | 153 | 315 |
| `common/convert.c` | 62 | 127 | 313 |
| `common/homedir.c` | 59 | 118 | 223 |

| Header | Files that include it |
|---|---|
| `common/util.h` | 197 |
| `common/i18n.h` | 165 |
| `common/sysutils.h` | 72 |
| `g10/gpg.h` | 71 |
| `g10/options.h` | 62 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| gnutls | 3 | 50 | 34 |
| bzip2 | 2 | 11 | 6 |
| zlib | 2 | 14 | 8 |
| openssl | 1 | 1 | 0 |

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
