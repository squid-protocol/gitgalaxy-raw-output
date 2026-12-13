# ARCHITECTURAL_BRIEF: ansible
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ansible/ansible` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4667 analyzed artifact(s), 229617 LOC.
- **Load-bearing artifact:** `lib/ansible/module_utils/basic.py` -- 232 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/ansible/module_utils/facts/default_collectors.py` -- pulls in 58 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `test/units/module_utils/urls/fixtures/client.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 5822 |
| Analyzed Artifacts (Scanned) | 4667 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1155 |
| Total LOC | 229617 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 80.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6094 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1674 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.2237 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 161 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| YAML | 2064 | 53263 | 44.2% |
| PYTHON | 1767 | 147504 | 37.9% |
| SHELL | 251 | 4474 | 5.4% |
| POWERSHELL | 192 | 15139 | 4.1% |
| PLAINTEXT | 165 | 1 | 3.5% |
| JSON | 153 | 3341 | 3.3% |
| MARKDOWN | 31 | 0 | 0.7% |
| CSHARP | 17 | 5772 | 0.4% |
| M4 | 17 | 40 | 0.4% |
| CSV | 5 | 17 | 0.1% |
| BATCH | 3 | 5 | 0.1% |
| GO | 1 | 61 | 0.0% |
| XML | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4666 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 67%, Declarative / Non-Code 6%, Large Core Modules (2) 6%, Parameter Forwarders Files 5%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4470 | 95.8% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 195 | 4.2% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1155*

**Composition by Extension & Reason:**
- `no_extension`: 537x Unsupported Format (.undeterminable), 36x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Unresolved Ambiguity (No Retainable Structure)
- `.j2`: 91x Excluded (Unsupported Extension: '.j2'), 39x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 5x Excluded (ignored directory: .github), 5x Excluded (ignored directory: debug), 5x Zero-Density Threshold (LOC: 52, Signals: 0)
- `.py`: 26x Excluded (ignored directory: coverage), 14x Excluded (ignored directory: target), 3x Excluded (ignored directory: .azure-pipelines)
- `.cfg`: 29x Excluded (Unsupported Extension: '.cfg'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 28x Excluded (Unsupported Extension: '.ini')
- `.sh`: 22x Excluded (ignored directory: .azure-pipelines), 3x Excluded (ignored directory: target), 1x Excluded (ignored directory: debug)
- `.stdout`: 24x Excluded (Unsupported Extension: '.stdout')
- `.stderr`: 20x Excluded (Unsupported Extension: '.stderr')
- `.md`: 12x Excluded (ignored directory: .github), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: docs)
- `.expected`: 16x Excluded (Unsupported Extension: '.expected')
- `.output`: 15x Excluded (Unsupported Extension: '.output')
- `.json`: 15x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.template`: 13x Excluded (Unsupported Extension: '.template')
- `.pem`: 11x Excluded (Unsupported Extension: '.pem')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.0 | 22.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 89.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 80.5 | 2.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 24.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4946 | 816 | 2 | `lib/ansible/modules/user.py` |
| cleanup | 2175 | 575 | 1 | `test/units/galaxy/test_collection.py` |
| guards | 11993 | 1141 | 4 | `test/units/cli/test_galaxy.py` |
| danger | 6131 | 961 | 3 | `test/lib/ansible_test/_util/controller/sanity/validate-modules/validate_modules/schema.py` |
| concurrency | 541 | 187 | 0 | `test/integration/targets/ansible-galaxy/runme.sh` |
| connectivity | 11450 | 1514 | 5 | `test/support/windows-integration/plugins/module_utils/Ansible.Service.cs` |
| io | 2201 | 457 | 0 | `test/integration/targets/ansible-galaxy/runme.sh` |
| crypto | 51 | 27 | 0 | `lib/ansible/_internal/_ssh/_ssh_agent.py` |
| ipc | 339 | 73 | 0 | `lib/ansible/plugins/connection/ssh.py` |
| time | 310 | 89 | 0 | `test/support/windows-integration/plugins/modules/win_wait_for.ps1` |
| serialization | 510 | 227 | 0 | `test/units/utils/test_serialization.py` |
| regex | 1372 | 289 | 0 | `test/integration/targets/handlers/runme.sh` |
| events | 128 | 34 | 0 | `test/integration/targets/pause/test-pause.py` |
| tests | 7056 | 352 | 0 | `test/units/parsing/vault/test_vault.py` |
| docs | 6946 | 1189 | 3 | `test/lib/ansible_test/_internal/host_profiles.py` |
| debt | 1780 | 599 | 1 | `test/integration/targets/ansible-doc/runme.sh` |
| mutation | 85831 | 2000 | 37 | `lib/ansible/modules/user.py` |
| dead_code | 3106 | 740 | 1 | `test/units/parsing/vault/test_vault.py` |
| credential | 184 | 52 | 0 | `test/integration/targets/ansible-vault/password-script.py` |
| threat | 73 | 16 | 0 | `test/units/module_utils/urls/test_channel_binding.py` |
| ml_ai | 14 | 7 | 0 | `test/support/windows-integration/plugins/modules/setup.ps1` |
| ui | 61 | 19 | 0 | `lib/ansible/_internal/_templating/_jinja_bits.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/integration/targets/ansible-galaxy/runme.sh` (Hits: 71)
- `test/integration/targets/var_precedence/ansible-var-precedence-check.py` (Hits: 48)
- `test/units/galaxy/test_collection.py` (Hits: 47)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **basic.py** (`lib/ansible/module_utils/basic.py`) — 232 inbound connections
2. **__init__.py** (`lib/ansible/errors/__init__.py`) — 225 inbound connections
3. **converters.py** (`lib/ansible/module_utils/common/text/converters.py`) — 209 inbound connections
4. **display.py** (`lib/ansible/utils/display.py`) — 176 inbound connections
5. **constants.py** (`lib/ansible/constants.py`) — 112 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **default_collectors.py** (`lib/ansible/module_utils/facts/default_collectors.py`) — 58 outbound dependencies
2. **__init__.py** (`lib/ansible/galaxy/collection/__init__.py`) — 50 outbound dependencies
3. **basic.py** (`lib/ansible/module_utils/basic.py`) — 46 outbound dependencies
4. **module_common.py** (`lib/ansible/executor/module_common.py`) — 44 outbound dependencies
5. **galaxy.py** (`lib/ansible/cli/galaxy.py`) — 40 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_validate_argument_spec` **(Many-Argument Workhorses)** (@ `test/lib/ansible_test/_util/controller/sanity/validate-modules/validate_modules/main.py`) -> Impact: **413.8** | LOC: 604
- `run_command` **(Many-Argument Workhorses)** (@ `lib/ansible/module_utils/basic.py`) -> Impact: **329.8** | LOC: 273
- `present` **(Many-Argument Workhorses)** (@ `lib/ansible/modules/lineinfile.py`) -> Impact: **249.6** | LOC: 211
- `Add-CSharpType` **(Many-Argument Workhorses)** (@ `lib/ansible/module_utils/powershell/Ansible.ModuleUtils.AddType.psm1`) -> Impact: **223.3** | LOC: 450
  * *Intent:* # Copyright (c) 2018 Ansible Project # Simplified BSD License (see licenses/simplified_bsd.txt or https://opensource.org/licenses/BSD-2-Clause)
- `Get-AnsibleWebRequest` **(Many-Argument Workhorses)** (@ `lib/ansible/module_utils/powershell/Ansible.ModuleUtils.WebRequest.psm1`) -> Impact: **210.0** | LOC: 350
  * *Intent:* # Copyright (c) 2019 Ansible Project # Simplified BSD License (see licenses/simplified_bsd.txt or https://opensource.org/licenses/BSD-2-Clause)
- `Get-AnsibleWindowsWebRequest` **(Many-Argument Workhorses)** (@ `test/support/windows-integration/collections/ansible_collections/ansible/windows/plugins/module_utils/WebRequest.psm1`) -> Impact: **209.8** | LOC: 346
  * *Intent:* # Copyright (c) 2020 Ansible Project # Simplified BSD License (see licenses/simplified_bsd.txt or https://opensource.org/licenses/BSD-2-Clause)
- `get_virtual_facts` **(Compute Cores)** (@ `lib/ansible/module_utils/facts/virtual/linux.py`) -> Impact: **203.8** | LOC: 371
  * *Intent:* # For more information, check: http://people.redhat.com/~rjones/virt-what/
- `get_config_value_and_origin` **(Many-Argument Workhorses)** (@ `lib/ansible/config/manager.py`) -> Impact: **202.8** | LOC: 155
  * *Intent:* """ Given a config key figure out the actual value and report on the origin of the settings """
- `_process_pending_results` **(Many-Argument Workhorses)** (@ `lib/ansible/plugins/strategy/__init__.py`) -> Impact: **202.3** | LOC: 244
  * *Intent:* """ Reads results off the final queue and takes appropriate action based on the result (executing callbacks, updating state, etc.). """
- `install` **(Many-Argument Workhorses)** (@ `lib/ansible/modules/apt.py`) -> Impact: **196.0** | LOC: 126

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/ansible/modules` | 73 | 24737.78 | 41.81% | 8.07% |
| `test/lib/ansible_test/_internal` | 44 | 10681.56 | 16.03% | 0.0% |
| `lib/ansible/cli` | 11 | 7508.22 | 62.74% | 16.6% |
| `lib/ansible/plugins/action` | 29 | 5134.96 | 53.8% | 32.83% |
| `test/units/module_utils/urls/fixtures` | 3 | 5000.0 | 0.0% | 0.0% |
| `lib/ansible/executor` | 9 | 4782.36 | 56.08% | 16.9% |
| `lib/ansible/module_utils` | 15 | 4723.6 | 33.45% | 13.73% |
| `lib/ansible/playbook` | 20 | 4296.16 | 48.29% | 8.08% |
| `test/lib/ansible_test/_util/controller/sanity/validate-modules/validate_modules` | 7 | 3876.76 | 51.17% | 0.0% |
| `test/support/windows-integration/plugins/modules` | 35 | 3442.16 | 38.21% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/ansible/module_utils/_internal/_patches/_dataclass_annotation_patch.py` -> **100.0%** Exposure
- `lib/ansible/plugins/httpapi/__init__.py` -> **100.0%** Exposure
- `lib/ansible/utils/unsafe_proxy.py` -> **100.0%** Exposure
- `lib/ansible/utils/version.py` -> **100.0%** Exposure
- `lib/ansible/_internal/_plugins/_cache.py` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `hacking/azp/download.py` -> **100.0%** Exposure
- `hacking/azp/get_recent_coverage_runs.py` -> **100.0%** Exposure
- `hacking/azp/incidental.py` -> **100.0%** Exposure
- `hacking/backport/backport_of_line_adder.py` -> **100.0%** Exposure
- `hacking/report.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/units/parsing/vault/test_vault.py` -> **87** Orphaned Functions | **0** Duplicates
- `test/units/_internal/templating/test_templar.py` -> **82** Orphaned Functions | **4** Duplicates
- `test/units/cli/test_galaxy.py` -> **71** Orphaned Functions | **9** Duplicates
- `test/units/playbook/test_base.py` -> **53** Orphaned Functions | **0** Duplicates
- `test/units/galaxy/test_collection.py` -> **51** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/integration/targets/ansible-vault/password-script.py` -> **100.0%** Exposure
- `test/units/modules/test_known_hosts.py` -> **100.0%** Exposure
- `test/integration/targets/become_unprivileged/setup_unpriv_users.yml` -> **99.9997%** Exposure
- `test/integration/targets/user/tasks/test_create_user_password.yml` -> **99.9986%** Exposure
- `lib/ansible/modules/known_hosts.py` -> **99.6651%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `8604` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `test/units/module_utils/urls/fixtures/client.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/ansible/modules/user.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.587)
- **Top Global Matches:** file_cluster_8: 6.587, file_cluster_6: 10.825, file_cluster_4: 19.45
- **Magnitude:** 4461.64 | **LOC:** 3554 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 28.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.116; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.1481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `modify_user_usermod` **(Compute Cores)** (Impact: 107.2)
  * `create_user_useradd` **(Compute Cores)** (Impact: 80.9)
  * `modify_user` **(Compute Cores)** (Impact: 76.3)
  * `modify_user_usermod` **(Compute Cores)** (Impact: 65.0)
  * `modify_user` **(Compute Cores)** (Impact: 61.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 947 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 2974
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 649`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1080`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 68`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, ansible.module_utils, ansible.module_utils.basic, ansible.module_utils.common.locale, ansible.module_utils.common.sys_info, ansible.module_utils.common.text.converters, calendar, ctypes.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/ansible_test/_util/controller/sanity/validate-modules/validate_modules/main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.693)
- **Top Global Matches:** file_cluster_4: 6.693, file_cluster_6: 9.918, file_cluster_12: 12.418
- **Magnitude:** 2790.34 | **LOC:** 2648 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (92.4%), Guard Balance (formerly Safety Score) (74.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.8%), Connectivity (formerly Api Exposure) (24.8%)
- **Documentation Coverage:** 73.5043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_argument_spec` **(Many-Argument Workhorses)** (Impact: 413.8)
  * `_validate_docs` **(Many-Argument Workhorses)** (Impact: 83.6)
  * `_validate_required_if` **(Many-Argument Workhorses)** (Impact: 71.6)
  * `validate` **(Compute Cores)** (Impact: 54.0)
  * `_ensure_imports_below_docs` **(Many-Argument Workhorses)** (Impact: 47.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 419 instances
* *State Mutation (weighted view):* 1323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 487`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 485`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 42`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 124`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 16):` .constants, .module_args, .schema, .utils, __future__, abc, ansible, ansible.executor.module_common...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/basic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.684)
- **Top Global Matches:** file_cluster_4: 7.684, file_cluster_12: 9.52, file_cluster_5: 11.752
- **Magnitude:** 2336.36 | **LOC:** 2211 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **232** in-repo importer(s); it depends on **46**; blast radius 19.634; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (74.4%)
- **Documentation Coverage:** 68.0851% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_command` **(Many-Argument Workhorses)** (Impact: 329.8)
  * `atomic_move` **(Many-Argument Workhorses)** (Impact: 79.3)
    * *Intent:* """atomically move src to dest, copying attributes from dest, returns true on success it uses os.ren...
  * `set_mode_if_different` **(Many-Argument Workhorses)** (Impact: 59.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 43.2)
  * `set_attributes_if_different` **(Many-Argument Workhorses)** (Impact: 41.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 334 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 1100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 311`, Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 432`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 60`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 127`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.634
  * `Betweenness (structural):` 0.002925 | `Closeness (structural):` 0.07698
  * `Imports (Out-Degree: 21):` ._internal, .common.text.converters, __future__, __main__, ansible.module_utils.common, ansible.module_utils.common._utils, ansible.module_utils.common.arg_spec, ansible.module_utils.common.file...
  * `Imported By (In-Degree: 232):` (Excluded from Brief to save tokens)

### `lib/ansible/cli/doc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.333)
- **Top Global Matches:** file_cluster_4: 9.333, file_cluster_6: 9.422, file_cluster_12: 14.287
- **Magnitude:** 2144.42 | **LOC:** 1677 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **33**; blast radius 0.14; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 74.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_fields` **(Many-Argument Workhorses)** (Impact: 123.9)
  * `get_man_text` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* # Create a copy so we don't modify the original doc = dict(doc) DocCLI.IGNORE = DocCLI.IGNORE + (con...
  * `run` **(Compute Cores)** (Impact: 63.3)
  * `get_role_man_text` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* """Generate text for the supplied role suitable for display. This is similar to get_man_text(), but ...
  * `_add_seealso` **(Many-Argument Workhorses)** (Impact: 44.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 387 instances
* *State Mutation (weighted view):* 1264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 490`, TODO / Stub Markers `planned_debt: 11`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 20`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.14
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 23):` __future__, ansible, ansible._internal, ansible._internal._templating, ansible._internal._yaml._loader, ansible.cli, ansible.cli.arguments, ansible.collections.list...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/plugins/loader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.127)
- **Top Global Matches:** file_cluster_4: 8.127, file_cluster_6: 11.011, file_cluster_12: 11.703
- **Magnitude:** 1814.26 | **LOC:** 1880 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **35**; blast radius 5.156; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (58.7%)
- **Documentation Coverage:** 57.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `all` **(Many-Argument Workhorses)** (Impact: 65.5)
    * *Intent:* """ Iterate through all plugins of this type, in configured paths (no collections) A plugin loader i...
  * `_resolve_plugin_step` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `_find_plugin_legacy` **(Many-Argument Workhorses)** (Impact: 56.4)
    * *Intent:* """Search library and various *_plugins paths in order to find the file. This was behavior prior to ...
  * `get_with_context` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* # FUTURE: now that the resulting plugins are closer, refactor base class method with some extra # ho...
  * `_find_fq_plugin` **(Many-Argument Workhorses)** (Impact: 50.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 286 instances
* *State Mutation (weighted view):* 971
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 399`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 19`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 38`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.156
  * `Betweenness (structural):` 0.001497 | `Closeness (structural):` 0.065333
  * `Imports (Out-Degree: 21):` .._internal._plugins, ._AnsiblePluginInfoMixin, .filter, .test, __future__, ansible, ansible._internal, ansible._internal._datatag...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `lib/ansible/modules/service.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.946)
- **Top Global Matches:** file_cluster_6: 5.946, file_cluster_8: 12.379, file_cluster_4: 12.68
- **Magnitude:** 1793.72 | **LOC:** 1613 | **CtrlFlow:** 39.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `service_enable` **(Compute Cores)** (Impact: 120.9)
  * `execute_command` **(Many-Argument Workhorses)** (Impact: 48.4)
    * *Intent:* # =========================================== # Generic methods that should be used on all platforms...
  * `get_service_status` **(Compute Cores)** (Impact: 41.2)
  * `service_control` **(Compute Cores)** (Impact: 40.1)
    * *Intent:* # Decide what command to run svc_cmd = '' arguments = self.arguments if self.svc_cmd: if not self.sv...
  * `get_service_tools` **(Compute Cores)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 335 instances
* *State Mutation (weighted view):* 1049
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 334`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 379`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 53`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 7):` __future__, ansible.module_utils.basic, ansible.module_utils.common.locale, ansible.module_utils.common.sys_info, ansible.module_utils.common.text.converters, ansible.module_utils.compat.version, ansible.module_utils.service, glob...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/cli/galaxy.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.003)
- **Top Global Matches:** file_cluster_4: 7.003, file_cluster_6: 7.507, file_cluster_12: 13.779
- **Magnitude:** 1667.64 | **LOC:** 1890 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **40**; blast radius 0.546; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (59.5%)
- **Documentation Coverage:** 58.2524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_execute_install_role` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `execute_init` **(Compute Cores)** (Impact: 59.3)
    * *Intent:* """ Creates the skeleton framework of a role or collection that complies with the Galaxy metadata fo...
  * `_parse_requirements_file` **(Many-Argument Workhorses)** (Impact: 54.1)
    * *Intent:* """ Parses an Ansible requirement.yml file and returns all the roles and/or collections defined in i...
  * `execute_install` **(Many-Argument Workhorses)** (Impact: 47.7)
    * *Intent:* """ Install one or more roles(``ansible-galaxy role install``), or one or more collections(``ansible...
  * `execute_list_collection` **(Many-Argument Workhorses)** (Impact: 40.8)
    * *Intent:* """ List all collections installed on the local system :param artifacts_manager: Artifacts manager. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 252 instances
* *State Mutation (weighted view):* 878
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 374`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 46`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.546
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.002304
  * `Imports (Out-Degree: 26):` __future__, ansible, ansible._internal._datatag._tags, ansible._internal._templating._engine, ansible.cli, ansible.cli.arguments, ansible.constants, ansible.errors...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `lib/ansible/galaxy/collection/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.539)
- **Top Global Matches:** file_cluster_6: 6.539, file_cluster_4: 7.902, file_cluster_12: 15.125
- **Magnitude:** 1642.06 | **LOC:** 1927 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **50**; blast radius 0.367; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (62.8%)
- **Documentation Coverage:** 83.1325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install_collections` **(Many-Argument Workhorses)** (Impact: 119.3)
    * *Intent:* % (api.name, api.api_server, import_uri))
  * `_resolve_depenency_map` **(Many-Argument Workhorses)** (Impact: 94.9)
  * `verify_local_collection` **(Many-Argument Workhorses)** (Impact: 68.7)
    * *Intent:* # type: (Candidate, t.Optional[Candidate], ConcreteArtifactsManager) -> CollectionVerifyResult """Ve...
  * `verify_collections` **(Many-Argument Workhorses)** (Impact: 59.7)
  * `find_existing_collections` **(Many-Argument Workhorses)** (Impact: 54.7)
    * *Intent:* """Locate all collections under a given path. :param path: Collection dirs layout search path. :para...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 188 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 683
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 307`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 14`
* *Architecture:* File & Network I/O `io: 30`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.367
  * `Betweenness (structural):` 0.000528 | `Closeness (structural):` 0.032719
  * `Imports (Out-Degree: 22):` __future__, ansible.constants, ansible.errors, ansible.galaxy.api, ansible.galaxy.collection.concrete_artifact_manager, ansible.galaxy.collection.galaxy_api_proxy, ansible.galaxy.collection.gpg, ansible.galaxy.dependency_resolution...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib/ansible/modules/apt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_6: 7.56, file_cluster_8: 11.753, file_cluster_4: 14.599
- **Magnitude:** 1633.12 | **LOC:** 1626 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.6%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install` **(Many-Argument Workhorses)** (Impact: 196.0)
  * `upgrade` **(Many-Argument Workhorses)** (Impact: 127.7)
  * `install_deb` **(Many-Argument Workhorses)** (Impact: 102.1)
  * `main` **(I/O & Config Routines)** (Impact: 74.8)
  * `remove` **(Many-Argument Workhorses)** (Impact: 63.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 804
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 298`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 25`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 6):` __future__, ansible.module_utils.basic, ansible.module_utils.common.file, ansible.module_utils.common.locale, ansible.module_utils.common.respawn, ansible.module_utils.common.text.converters, ansible.module_utils.urls, apt...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/executor/module_common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.398)
- **Top Global Matches:** file_cluster_4: 7.398, file_cluster_12: 9.254, file_cluster_5: 9.768
- **Magnitude:** 1586.66 | **LOC:** 1695 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **44**; blast radius 0.423; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.1%)
- **Documentation Coverage:** 77.4648% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_module_utils` **(Many-Argument Workhorses)** (Impact: 129.6)
  * `recursive_finder` **(Many-Argument Workhorses)** (Impact: 87.8)
  * `_get_shebang` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `modify_module` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `visit_ImportFrom` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* """ Handle from ansible.module_utils.MODLIB import [.MODLIBn] [as asname] Also has to handle relativ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 257 instances
* *State Mutation (weighted view):* 860
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 346`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 11`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 24`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.423
  * `Betweenness (structural):` 0.000801 | `Closeness (structural):` 0.040432
  * `Imports (Out-Degree: 30):` __future__, ansible, ansible._internal, ansible._internal._ansiballz, ansible._internal._datatag, ansible._internal._datatag._tags, ansible._internal._powershell, ansible._internal._templating._engine...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lib/ansible/modules/git.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.355)
- **Top Global Matches:** file_cluster_4: 6.355, file_cluster_6: 10.666, file_cluster_12: 11.159
- **Magnitude:** 1530.82 | **LOC:** 1438 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.116; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.6%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clone` **(Many-Argument Workhorses)** (Impact: 106.5)
  * `main` **(I/O & Config Routines)** (Impact: 77.3)
    * *Intent:* # ===========================================
  * `fetch` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* """ updates repo from remote sources """
  * `switch_version` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `get_remote_head` **(Many-Argument Workhorses)** (Impact: 41.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 243 instances
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 288`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 36`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, ansible.module_utils.basic, ansible.module_utils.common.locale, ansible.module_utils.common.process, ansible.module_utils.common.text.converters, ansible.module_utils.compat.version, filecmp, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/ansible/plugins/action/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.47)
- **Top Global Matches:** file_cluster_6: 5.47, file_cluster_4: 11.173, file_cluster_8: 13.907
- **Magnitude:** 1502.04 | **LOC:** 1509 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **37**; blast radius 4.226; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.7%)
- **Documentation Coverage:** 34.4262% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_execute_module` **(Many-Argument Workhorses)** (Impact: 176.4)
  * `_fixup_perms2` **(Many-Argument Workhorses)** (Impact: 74.0)
    * *Intent:* """ We need the files we upload to be readable (and sometimes executable) by the user being sudo'd t...
  * `_low_level_execute_command` **(Many-Argument Workhorses)** (Impact: 67.4)
    * *Intent:* # FIXME: move to connection base
  * `_get_diff_data` **(Many-Argument Workhorses)** (Impact: 67.2)
    * *Intent:* # Note: Since we do not diff the source and destination before we transform from bytes into # text t...
  * `_configure_module` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* """ Handles the loading and templating of the module code through the modify_module() function. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 218 instances
* *State Mutation (weighted view):* 737
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 301`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 16`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.226
  * `Betweenness (structural):` 0.000665 | `Closeness (structural):` 0.040822
  * `Imports (Out-Degree: 28):` .._AnsiblePluginInfoMixin, __future__, abc, ansible, ansible._internal._errors, ansible._internal._templating, ansible.errors, ansible.executor.interpreter_discovery...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `test/lib/ansible_test/_internal/commands/sanity/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.454)
- **Top Global Matches:** file_cluster_4: 9.454, file_cluster_5: 9.606, file_cluster_12: 10.508
- **Magnitude:** 1403.48 | **LOC:** 1317 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **29**; blast radius 0.723; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.9%), Complexity Load (formerly Cognitive Load) (52.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.5%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 9.4017% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `command_sanity` **(Compute Cores)** (Impact: 116.3)
    * *Intent:* """Run sanity tests."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 88.7)
  * `test_script` **(Many-Argument Workhorses)** (Impact: 55.9)
    * *Intent:* """Run the sanity test and return the result."""
  * `filter_targets` **(Compute Cores)** (Impact: 49.9)
    * *Intent:* """Return the given list of test targets, filtered to include only those relevant for the test."""
  * `create_sanity_virtualenv` **(Many-Argument Workhorses)** (Impact: 35.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 217 instances
* *State Mutation (weighted view):* 707
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 273`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 68`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 69`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.723
  * `Betweenness (structural):` 4.2e-05 | `Closeness (structural):` 0.001865
  * `Imports (Out-Degree: 18):` ...ansible_util, ...config, ...constants, ...content_config, ...data, ...encoding, ...executor, ...host_configs...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `lib/ansible/plugins/strategy/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.463)
- **Top Global Matches:** file_cluster_4: 7.463, file_cluster_12: 8.325, file_cluster_5: 9.849
- **Magnitude:** 1384.38 | **LOC:** 1202 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **34**; blast radius 0.238; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%), Complexity Load (formerly Cognitive Load) (73.8%)
- **Documentation Coverage:** 56.1644% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_pending_results` **(Many-Argument Workhorses)** (Impact: 202.3)
    * *Intent:* """ Reads results off the final queue and takes appropriate action based on the result (executing ca...
  * `_execute_meta` **(Many-Argument Workhorses)** (Impact: 151.2)
  * `_queue_task` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* """ handles queueing the task up to be sent to a worker """
  * `inner` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `search_handlers_by_notification` **(Many-Argument Workhorses)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 182 instances
* *Api Near Db Sink:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 620
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 256`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 20`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.238
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.001083
  * `Imports (Out-Degree: 24):` __future__, ansible, ansible._internal._templating._engine, ansible.errors, ansible.executor.play_iterator, ansible.executor.process.worker, ansible.executor.task_queue_manager, ansible.executor.task_result...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/urls.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.189)
- **Top Global Matches:** file_cluster_4: 8.189, file_cluster_12: 9.406, file_cluster_7: 11.294
- **Magnitude:** 1310.48 | **LOC:** 1409 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **35**; blast radius 1.622; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.1%)
- **Documentation Coverage:** 72.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 106.1)
  * `fetch_url` **(Many-Argument Workhorses)** (Impact: 62.7)
  * `redirect_request` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `_configure_auth` **(Many-Argument Workhorses)** (Impact: 48.3)
  * `http_error_401` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* # If we've already attempted the auth and we've reached this again then there was a failure. if self...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 181 instances
* *State Mutation (weighted view):* 635
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 273`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 51`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 31`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.622
  * `Betweenness (structural):` 0.000214 | `Closeness (structural):` 0.029507
  * `Imports (Out-Degree: 4):` __future__, ansible.module_utils.basic, ansible.module_utils.common.collections, ansible.module_utils.common.text.converters, base64, contextlib, cryptography, cryptography.exceptions...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `lib/ansible/utils/collection_loader/_collection_finder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.49)
- **Top Global Matches:** file_cluster_12: 6.49, file_cluster_16: 7.956, file_cluster_15: 8.933
- **Magnitude:** 1247.36 | **LOC:** 1275 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **19**; blast radius 2.274; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.6%), Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 90.2256% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.2)
    * *Intent:* """ Create an AnsibleCollectionRef from components :param collection_name: a collection name of the ...
  * `_get_loader` **(Stateful Encapsulated Methods)** (Impact: 26.0)
  * `_iter_modules_impl` **(Stateful Encapsulated Methods)** (Impact: 22.0)
    * *Intent:* # NB: this currently only iterates what's on disk- redirected modules are not considered if not pref...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 21.8)
    * *Intent:* # TODO: accept metadata loader override self._ansible_pkg_path = _to_text(os.path.dirname(_to_bytes(...
  * `_get_subpackage_search_paths` **(Stateful Encapsulated Methods)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 631
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 237`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 11`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 42`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.274
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.052926
  * `Imports (Out-Degree: 4):` ._collection_config, ._collection_meta, ._to_bytes, ._to_text, __future__, contextlib, importlib, importlib.abc...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `lib/ansible/plugins/connection/ssh.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.08)
- **Top Global Matches:** file_cluster_6: 8.08, file_cluster_4: 8.98, file_cluster_12: 15.473
- **Magnitude:** 1240.8 | **LOC:** 1626 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **32**; blast radius 0.132; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.9%)
- **Documentation Coverage:** 51.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_bare_run` **(Many-Argument Workhorses)** (Impact: 159.4)
    * *Intent:* """ Starts the command and communicates with it until it ends. """
  * `_build_command` **(Many-Argument Workhorses)** (Impact: 65.5)
    * *Intent:* """ Takes an executable (ssh, scp, sftp or wrapper) and optional extra arguments and returns the rem...
  * `_handle_error` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `_file_transport_command` **(Many-Argument Workhorses)** (Impact: 48.3)
    * *Intent:* # scp and sftp require square brackets for IPv6 addresses, but # accept them for hostnames and IPv4 ...
  * `_examine_output` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* # This is separate from _run() because we need to do the same thing for stdout # and stderr. """ Tak...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 192 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 243`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.132
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 13):` __future__, ansible, ansible._internal._powershell, ansible._internal._ssh, ansible.errors, ansible.module_utils.common.text.converters, ansible.plugins.connection, ansible.utils.display...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/csharp/Ansible.Basic.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_4: 6.707, file_cluster_6: 7.945, file_cluster_16: 13.811
- **Magnitude:** 1236.7 | **LOC:** 1850 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 0.51; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckUnsupportedArguments` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `ParseDict` **(Compute Cores)** (Impact: 45.2)
  * `ValidateArgumentSpec` **(Compute Cores)** (Impact: 44.7)
  * `CheckSubOption` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `GetAliases` **(Many-Argument Workhorses)** (Impact: 36.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 121 instances
* *State Mutation (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 159`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 55`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.51
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000843
  * `Imports (Out-Degree: 0):` Microsoft.Win32.SafeHandles, System, System.Collections, System.Collections.Generic, System.ComponentModel, System.Diagnostics, System.IO, System.Linq...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/ansible/executor/task_executor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.376)
- **Top Global Matches:** file_cluster_6: 7.376, file_cluster_4: 10.965, file_cluster_8: 16.381
- **Magnitude:** 1216.24 | **LOC:** 1277 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **35**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 37.8378% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_execute_internal` **(Many-Argument Workhorses)** (Impact: 185.7)
    * *Intent:* """ The primary workhorse of the executor system, this runs the task on the specified host (which ma...
  * `_run_loop` **(Many-Argument Workhorses)** (Impact: 59.1)
    * *Intent:* """ Runs the task with the loop items specified and collates the result into an array named 'results...
  * `run` **(Defensive Guards)** (Impact: 51.4)
    * *Intent:* """ The main executor entrypoint, where we determine if the specified task requires looping and eith...
  * `_poll_async_result` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* """ Polls for the specified JID to be complete """
  * `start_connection` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* """ Starts the persistent connection """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 204 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 676
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 268`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.000443 | `Closeness (structural):` 0.0458
  * `Imports (Out-Degree: 31):` __future__, ansible, ansible._internal, ansible._internal._datatag, ansible._internal._datatag._tags, ansible._internal._errors, ansible._internal._templating._engine, ansible._internal._templating._jinja_plugins...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/lib/ansible_test/_internal/util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.898)
- **Top Global Matches:** file_cluster_5: 7.898, file_cluster_12: 9.222, file_cluster_4: 10.991
- **Magnitude:** 1214.06 | **LOC:** 1256 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **32**; blast radius 4.853; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Complexity Load (formerly Cognitive Load) (18.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.9%)
- **Documentation Coverage:** 11.4035% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raw_command` **(Many-Argument Workhorses)** (Impact: 179.9)
  * `communicate_with_process` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `find_executable` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* """ Find the specified executable and return the full path, or None if it could not be found. If req...
  * `print_message` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `detect_architecture` **(Defensive Guards)** (Impact: 20.8)
    * *Intent:* """Detect the architecture of the specified Python and return a normalized version, or None if it ca...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 167 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 214`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 64`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.853
  * `Betweenness (structural):` 0.000393 | `Closeness (structural):` 0.019756
  * `Imports (Out-Degree: 7):` .constants, .encoding, .io, .locale_util, .thread, __future__, abc, ansible_release...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/facts/system/distribution.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.523)
- **Top Global Matches:** file_cluster_4: 8.523, file_cluster_12: 9.315, file_cluster_7: 10.805
- **Magnitude:** 1164.46 | **LOC:** 743 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 0.622; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.2%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_distribution_file_Debian` **(Many-Argument Workhorses)** (Impact: 95.0)
  * `parse_distribution_file_SUSE` **(Many-Argument Workhorses)** (Impact: 71.9)
  * `parse_distribution_file_Amazon` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `get_distribution_SunOS` **(Compute Cores)** (Impact: 23.5)
  * `parse_distribution_file_ClearLinux` **(Many-Argument Workhorses)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 220 instances
* *State Mutation (weighted view):* 708
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 268`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.622
  * `Betweenness (structural):` 5.9e-05 | `Closeness (structural):` 0.001695
  * `Imports (Out-Degree: 3):` __future__, ansible.module_utils.common.sys_info, ansible.module_utils.facts.collector, ansible.module_utils.facts.utils, os, platform, re, typing
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib/ansible/modules/unarchive.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.433)
- **Top Global Matches:** file_cluster_4: 8.433, file_cluster_6: 9.623, file_cluster_12: 13.344
- **Magnitude:** 1142.34 | **LOC:** 1179 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.3%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 82.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_unarchived` **(Many-Argument Workhorses)** (Impact: 123.2)
    * *Intent:* # BSD unzip doesn't support zipinfo listings with timestamp. if self.zipinfoflag: cmd = [self.zipinf...
  * `is_unarchived` **(Compute Cores)** (Impact: 33.8)
  * `main` **(I/O & Config Routines)** (Impact: 29.2)
  * `files_in_archive` **(Compute Cores)** (Impact: 21.9)
  * `files_in_archive` **(Stateful Encapsulated Methods)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 229 instances
* *State Mutation (weighted view):* 753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 295`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 21`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000211
  * `Imports (Out-Degree: 5):` __future__, ansible.module_utils.basic, ansible.module_utils.common.locale, ansible.module_utils.common.process, ansible.module_utils.common.text.converters, ansible.module_utils.urls, binascii, codecs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/facts/hardware/linux.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.1)
- **Top Global Matches:** file_cluster_4: 9.1, file_cluster_6: 10.093, file_cluster_12: 13.443
- **Magnitude:** 1091.3 | **LOC:** 944 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 0.4; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 86.0465% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_cpu_facts` **(Many-Argument Workhorses)** (Impact: 80.4)
  * `get_device_facts` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `get_mount_facts` **(Compute Cores)** (Impact: 29.3)
  * `get_dmi_facts` **(I/O & Config Routines)** (Impact: 24.9)
    * *Intent:* """ learn dmi facts from system Try /sys first for dmi related facts. If that is not available, fall...
  * `get_memory_facts` **(Compute Cores)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 224 instances
* *State Mutation (weighted view):* 739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 291`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 18`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 6.2e-05 | `Closeness (structural):` 0.00117
  * `Imports (Out-Degree: 8):` __future__, ansible.module_utils._internal, ansible.module_utils._internal._concurrent, ansible.module_utils.common.locale, ansible.module_utils.common.text.converters, ansible.module_utils.common.text.formatters, ansible.module_utils.facts, ansible.module_utils.facts.hardware.base...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/ansible/module_utils/common/parameters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.33)
- **Top Global Matches:** file_cluster_6: 8.33, file_cluster_4: 12.019, file_cluster_8: 16.645
- **Magnitude:** 1030.92 | **LOC:** 934 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **16**; blast radius 1.531; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 32.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_sub_spec` **(Many-Argument Workhorses)** (Impact: 91.9)
  * `_validate_argument_values` **(Many-Argument Workhorses)** (Impact: 56.1)
    * *Intent:* """Ensure all arguments have the requested values, and there are no stray arguments"""
  * `_remove_values_conditions` **(Many-Argument Workhorses)** (Impact: 52.5)
    * *Intent:* """ Helper function for :meth:`remove_values`. :arg value: The value to check for strings that need ...
  * `_validate_argument_types` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* """Validate that parameter types match the type in the argument spec. Determine the appropriate type...
  * `_handle_aliases` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* """Process aliases from an argument_spec including warnings and deprecations. Modify ``parameters`` ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 159 instances
* *State Mutation (weighted view):* 497
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 179`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.531
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.059471
  * `Imports (Out-Degree: 9):` __future__, ansible.module_utils._internal, ansible.module_utils._internal._datatag, ansible.module_utils.common.collections, ansible.module_utils.common.text.converters, ansible.module_utils.common.validation, ansible.module_utils.common.warnings, ansible.module_utils.datatag...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `test/units/plugins/filter/test_mathstuff.py` (PYTHON) | Magnitude: 86.92 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Test Assertions (test: 31), Public / Exported Surface (api: 23)
- `test/lib/ansible_test/_internal/test.py` (PYTHON) | Magnitude: 406.02 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 285), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Variable Declarations (core_var_decl: 76), snake_case Names (design_snake_case: 76)
- `test/units/_internal/templating/test_common_.py` (PYTHON) | Magnitude: 105.5 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Defensive Checks (assert/try/guards) (safety: 27), State Mutation (state_mutation: 17)
- `test/lib/ansible_test/_internal/provider/source/git.py` (PYTHON) | Magnitude: 58.5 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12)
- `test/units/_internal/templating/fixtures/valid_collection/ansible_collections/valid/also_valid/plugins/filter/correct.py` (PYTHON) | Magnitude: 0.01 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 11), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `lib/ansible/module_utils/powershell/Ansible.ModuleUtils.Backup.psm1` (POWERSHELL) | Magnitude: 12.62 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Defensive Checks (assert/try/guards) (safety: 2), Public / Exported Surface (api: 2)
- `lib/ansible/module_utils/powershell/Ansible.ModuleUtils.FileUtil.psm1` (POWERSHELL) | Magnitude: 28.7 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6), Defensive Checks (assert/try/guards) (safety: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/integration/targets/ansible-test-sanity-pylint/ansible_collections/ns/col/plugins/lookup/deprecated.py` (PYTHON) | Magnitude: 49.06 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 41), snake_case Names (design_snake_case: 36)
- `test/integration/targets/ansible-test-config/ansible_collections/ns/col/tests/unit/plugins/module_utils/test_test.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/integration/targets/ansible-test-docker/ansible_collections/ns/col/tests/unit/plugins/module_utils/test_my_util.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/integration/targets/ansible-test-units/ansible_collections/ns/col/tests/unit/plugins/module_utils/test_my_util.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/units/module_utils/_internal/_concurrent/test_daemon_threading.py` (PYTHON) | Magnitude: 7.34 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 3), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/ansible/modules/cron.py` (PYTHON) | Magnitude: 623.24 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), State Mutation (state_mutation: 126), Branches & Conditionals (branch: 116), Variable Declarations (core_var_decl: 102)
- `lib/ansible/module_utils/_internal/_ambient_context.py` (PYTHON) | Magnitude: 24.04 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5)
- `test/units/utils/test_datatag.py` (PYTHON) | Magnitude: 66.98 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 50), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 22)
- `lib/ansible/module_utils/common/respawn.py` (PYTHON) | Magnitude: 55.62 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 14), State Mutation (state_mutation: 11)
- `test/lib/ansible_test/_internal/cli/argparsing/__init__.py` (PYTHON) | Magnitude: 186.9 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/units/plugins/action/test_reboot.py` (PYTHON) | Magnitude: 72.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 25)
- `test/units/config/test_manager.py` (PYTHON) | Magnitude: 115.58 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Defensive Checks (assert/try/guards) (safety: 42), Test Assertions (test: 32)
- `lib/ansible/_internal/ansible_collections/ansible/_protomatter/plugins/filter/true_type.py` (PYTHON) | Magnitude: 5.9 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3), Imports & Includes (import: 3)
- `test/units/_internal/_errors/test_alarm_timeout.py` (PYTHON) | Magnitude: 36.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Resource Cleanup (close/free/dispose) (cleanup: 18), Test Assertions (test: 17)
- `lib/ansible/executor/powershell/psrp_fetch_file.ps1` (POWERSHELL) | Magnitude: 25.66 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 4), State Mutation (state_mutation: 3), Decorators, Annotations & Attributes (decorators: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `test/integration/targets/inventory/inventory_plugins/constructed_with_hostvars.py` (PYTHON) | Magnitude: 21.96 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 8)
- `test/integration/targets/ansible-test-sanity/ansible_collections/ns/col/plugins/lookup/bad.py` (PYTHON) | Magnitude: 7.62 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 4), State Mutation (state_mutation: 3), Space Indentation (indent_spaces: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/units/module_utils/facts/system/test_user.py` (PYTHON) | Magnitude: 6.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), State Mutation (state_mutation: 4), Imports & Includes (import: 3)
- `lib/ansible/module_utils/csharp/Ansible.Privilege.cs` (CSHARP) | Magnitude: 275.38 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 313), Variable Declarations (core_var_decl: 55), Documentation Blocks (doc: 52), Public / Exported Surface (api: 43)
- `test/support/windows-integration/plugins/modules/async_status.ps1` (POWERSHELL) | Magnitude: 41.58 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 10), Defensive Checks (assert/try/guards) (safety: 3)
- `lib/ansible/plugins/action/shell.py` (PYTHON) | Magnitude: 12.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `test/integration/targets/ansible-galaxy-role/files/create-role-archive.py` (PYTHON) | Magnitude: 37.58 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `lib/ansible/plugins/become/__init__.py` (PYTHON) | Magnitude: 110.28 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 55), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 17)
- `test/units/plugins/connection/test_ssh.py` (PYTHON) | Magnitude: 287.76 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 428), State Mutation (state_mutation: 182), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Test Assertions (test: 70)
- `lib/ansible/_internal/_yaml/_constructor.py` (PYTHON) | Magnitude: 157.84 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `lib/ansible/module_utils/facts/default_collectors.py` (PYTHON) | Magnitude: 25.6 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 118), Imports & Includes (import: 59), Space Indentation (indent_spaces: 56), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/integration/targets/task-args/action_plugins/echo_raw.py` (PYTHON) | Magnitude: 6.24 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `test/lib/ansible_test/_internal/commands/integration/posix.py` (PYTHON) | Magnitude: 18.18 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), State Mutation (state_mutation: 7)
- `test/units/plugins/shell/test_powershell.py` (PYTHON) | Magnitude: 6.46 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 5), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 4)
- `test/units/test_no_tty.py` (PYTHON) | Magnitude: 2.32 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 3), File & Network I/O (io: 3), Space Indentation (indent_spaces: 3)
- `test/integration/targets/uri/files/testserver.py` (PYTHON) | Magnitude: 21.32 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 4), State Mutation (state_mutation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `test/lib/ansible_test/_internal/cli/compat.py` (PYTHON) | Magnitude: 584.18 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 336), Variable Declarations (core_var_decl: 121), snake_case Names (design_snake_case: 114), State Mutation (state_mutation: 110)
- `lib/ansible/cli/__init__.py` (PYTHON) | Magnitude: 552.08 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), Structural Keywords (return/def/void/export) (structural_boundaries: 120), State Mutation (state_mutation: 113), Variable Declarations (core_var_decl: 107)
- `lib/ansible/cli/doc.py` (PYTHON) | Magnitude: 2144.42 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1090), State Mutation (state_mutation: 490), Variable Declarations (core_var_decl: 382), snake_case Names (design_snake_case: 350)
- `test/lib/ansible_test/_internal/commands/sanity/__init__.py` (PYTHON) | Magnitude: 1403.48 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 815), State Mutation (state_mutation: 273), Variable Declarations (core_var_decl: 237), Branches & Conditionals (branch: 228)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `lib/ansible/parsing/utils/yaml.py` (PYTHON) | Magnitude: 13.12 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Space Indentation (indent_spaces: 18), Imports & Includes (import: 11), Variable Declarations (core_var_decl: 11)
- `lib/ansible/plugins/become/runas.py` (PYTHON) | Magnitude: 81.86 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 14)
- `test/lib/ansible_test/_internal/classification/csharp.py` (PYTHON) | Magnitude: 84.46 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 17), State Mutation (state_mutation: 13)
- `lib/ansible/_internal/_templating/_marker_behaviors.py` (PYTHON) | Magnitude: 52.04 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 11), State Mutation (state_mutation: 11)
- `lib/ansible/_internal/_templating/_engine.py` (PYTHON) | Magnitude: 431.1 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 336), Structural Keywords (return/def/void/export) (structural_boundaries: 140), Variable Declarations (core_var_decl: 110), snake_case Names (design_snake_case: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `test/lib/ansible_test/_internal/delegation.py` (PYTHON) | Magnitude: 277.62 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 72), State Mutation (state_mutation: 54), Variable Declarations (core_var_decl: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/ansible/utils/helpers.py` (PYTHON) | Magnitude: 42.04 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 7), Short-Circuit Boolean Operators (short_circuit: 5)
- `test/units/module_utils/urls/test_RedirectHandlerFactory.py` (PYTHON) | Magnitude: 70.04 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 37), State Mutation (state_mutation: 31)
- `test/integration/targets/module_tracebacks/library/ansibull.py` (PYTHON) | Magnitude: 22.0 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `lib/ansible/plugins/lookup/unvault.py` (PYTHON) | Magnitude: 25.22 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `test/integration/targets/meta_tasks/runme.sh` (SHELL) | Magnitude: 44.14 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Regex & String Matching (regex_execution: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `test/integration/targets/inventory_cache/plugins/inventory/cache_host.py` (PYTHON) | Magnitude: 47.14 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 10)
- `test/sanity/code-smell/boilerplate.py` (PYTHON) | Magnitude: 43.92 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `lib/ansible/modules/user.py` -> Churn: **80.53%** | Cog Load: 72.9795% | Debt: 11.7549%
- `lib/ansible/plugins/action/__init__.py` -> Churn: **74.72%** | Cog Load: 60.4931% | Debt: 22.7251%
- `lib/ansible/executor/module_common.py` -> Churn: **67.12%** | Cog Load: 57.9498% | Debt: 29.7042%
- `lib/ansible/cli/galaxy.py` -> Churn: **57.81%** | Cog Load: 59.5213% | Debt: 8.1031%
- `lib/ansible/galaxy/collection/concrete_artifact_manager.py` -> Churn: **57.81%** | Cog Load: 63.7344% | Debt: 27.816%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/ansible/plugins/loader.py` -> **Matt Davis** (100.0% isolated ownership) | Magnitude: 1814.26
- `lib/ansible/modules/service.py` -> **zorun** (100.0% isolated ownership) | Magnitude: 1793.72
- `test/lib/ansible_test/_internal/commands/sanity/__init__.py` -> **Patrick Kingston** (100.0% isolated ownership) | Magnitude: 1403.48
- `lib/ansible/plugins/strategy/__init__.py` -> **Abhijeet Kasurde** (100.0% isolated ownership) | Magnitude: 1384.38
- `lib/ansible/utils/collection_loader/_collection_finder.py` -> **sivel / Matt Martz** (100.0% isolated ownership) | Magnitude: 1247.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/ansible/utils/display.py` -> **Severity: 0.475** (Bridge: 0.0048 * Flux: 100.0%)
- `lib/ansible/module_utils/basic.py` -> **Severity: 0.292** (Bridge: 0.0029 * Flux: 100.0%)
- `lib/ansible/executor/process/worker.py` -> **Severity: 0.19** (Bridge: 0.0019 * Flux: 99.9875%)
- `lib/ansible/executor/task_queue_manager.py` -> **Severity: 0.185** (Bridge: 0.0019 * Flux: 100.0%)
- `lib/ansible/cli/arguments/option_helpers.py` -> **Severity: 0.172** (Bridge: 0.0017 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/ansible/module_utils/_internal/_traceback.py` -> **Severity: 6.213** (Embedded: 0.0797 * Error Risk: 77.9518%)
- `lib/ansible/module_utils/compat/typing.py` -> **Severity: 6.076** (Embedded: 0.076 * Error Risk: 80.0%)
- `lib/ansible/module_utils/basic.py` -> **Severity: 6.073** (Embedded: 0.077 * Error Risk: 78.8878%)
- `lib/ansible/utils/display.py` -> **Severity: 5.729** (Embedded: 0.0765 * Error Risk: 74.906%)
- `lib/ansible/module_utils/_internal/_dataclass_validation.py` -> **Severity: 5.676** (Embedded: 0.0655 * Error Risk: 86.6169%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/integration/targets/config/lookup_plugins/types.py` -> **Severity: 2076.7** (Blast Radius: 20.767 * Doc Risk: 100.0%)
- `lib/ansible/module_utils/common/text/converters.py` -> **Severity: 1603.104** (Blast Radius: 18.596 * Doc Risk: 86.2069%)
- `lib/ansible/module_utils/basic.py` -> **Severity: 1336.783** (Blast Radius: 19.634 * Doc Risk: 68.0851%)
- `lib/ansible/plugins/__init__.py` -> **Severity: 1316.46** (Blast Radius: 14.232 * Doc Risk: 92.5%)
- `lib/ansible/utils/display.py` -> **Severity: 1263.355** (Blast Radius: 15.441 * Doc Risk: 81.8182%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 874 literal sites + 12 sites through wrappers = 886
- **`panics_and_aborts`:** 2581 literal sites + 11 sites through wrappers = 2592

- `info` (function, debug_prints, primitive): 9 call sites in 1 files -- `hacking/create-bulk-issues.py`
- `_raise_terms_error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/ansible/plugins/lookup/subelements.py`
- `_unhexlify` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/ansible/parsing/vault/__init__.py`
- `read_file` (function, debug_prints, primitive): 2 call sites in 1 files -- `test/sanity/code-smell/ansible-requirements.py`
- `function_catches_all_exceptions` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test/units/module_utils/facts/test_timeout.py`
- `human_to_bytes` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/ansible/plugins/filter/mathstuff.py`
- `jdump` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/ansible/cli/doc.py`
- `prompt_add` (function, debug_prints, primitive): 1 call sites in 1 files -- `hacking/backport/backport_of_line_adder.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 44495 call pairs -- scoped 39.6%, unique 0.1%, ambiguous 17.4%, external 42.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 42080 | 40.9% | 0.0% | 18.1% | 41.0% |
| csharp | 960 | 34.1% | 0.0% | 10.9% | 55.0% |
| shell | 763 | 3.5% | 0.0% | 0.0% | 96.5% |
| powershell | 681 | 5.4% | 7.0% | 0.1% | 87.4% |
| go | 11 | 36.4% | 0.0% | 0.0% | 63.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1471 source files by call graph, 0 headers by include count, 3196 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/ansible/module_utils/basic.py` | 227 (+46 possible) | 310 | 341 |
| `lib/ansible/utils/display.py` | 113 (+59 possible) | 342 | 781 |
| `lib/ansible/_internal/_datatag/_tags.py` | 112 | 165 | 360 |
| `lib/ansible/errors/__init__.py` | 109 (+5 possible) | 302 | 566 |
| `lib/ansible/module_utils/urls.py` | 61 (+97 possible) | 136 | 203 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 215 | 215 | 0 |
| jinja2 | 18 | 31 | 0 |
| pytest_mock | 15 | 15 | 0 |
| argcomplete | 10 | 11 | 0 |
| cryptography | 7 | 23 | 0 |
| pexpect | 6 | 6 | 0 |
| requests | 6 | 7 | 0 |
| BaseFactsTest | 4 | 4 | 0 |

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
