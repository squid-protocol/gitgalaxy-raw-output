# ARCHITECTURAL_BRIEF: mall
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/macrozheng/mall.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 669 analyzed artifact(s), 66820 LOC.
- **Load-bearing artifact:** `mall-common/src/main/java/com/macro/mall/common/api/CommonResult.java` -- 50 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `mall-search/src/main/java/com/macro/mall/search/service/impl/EsProductServiceImpl.java` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` at magnitude 1641.28 (structural weight, not risk).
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
| Total Artifacts | 719 |
| Analyzed Artifacts (Scanned) | 669 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 50 |
| Total LOC | 66820 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 93.0% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.765 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0301 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3427 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 88 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 526 | 65769 | 78.6% |
| XML | 114 | 0 | 17.0% |
| YAML | 11 | 461 | 1.6% |
| MARKDOWN | 9 | 0 | 1.3% |
| SHELL | 4 | 69 | 0.6% |
| JSON | 2 | 516 | 0.3% |
| PLAINTEXT | 2 | 0 | 0.3% |
| DOCKERFILE | 1 | 5 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 669 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Declarative / Non-Code 20%, State Mutators Files 14%, Parameter Forwarders Files 13%, Type Conversions Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 658 | 98.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 1.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 50*

**Composition by Extension & Reason:**
- `.jpg`: 12x Excluded (Explicitly Denied Extension: '.jpg')
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.emmx`: 7x Excluded (Unsupported Extension: '.emmx')
- `.pos`: 3x Excluded (Unsupported Extension: '.pos')
- `.rp`: 2x Excluded (Unsupported Extension: '.rp')
- `.conf`: 2x Excluded (Unsupported Extension: '.conf')
- `.gif`: 2x Excluded (Explicitly Denied Extension: '.gif')
- `.pdb`: 1x Excluded (Unsupported Extension: '.pdb')
- `.pdm`: 1x Excluded (Unsupported Extension: '.pdm')
- `.sql`: 1x Excluded (Massive Static Asset Blob: 3258 LOC)
- `.yml`: 1x Zero-Density Threshold (LOC: 52, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 80.1 | 4.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.9 | 24.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.1 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 97.1 | 28.0 | 10.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 74.6 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 25.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 19.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.9 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 86.0 | 1.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.1 | 88.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8330 | 94 | 36 | `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` |
| cleanup | 92 | 89 | 1 | `mall-admin/src/main/java/com/macro/mall/controller/OmsOrderController.java` |
| guards | 3489 | 334 | 25 | `mall-mbg/src/main/java/com/macro/mall/model/OmsOrder.java` |
| danger | 9372 | 134 | 47 | `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` |
| concurrency | 2 | 2 | 0 | `mall-portal/src/main/java/com/macro/mall/portal/component/OrderTimeOutCancelTask.java` |
| connectivity | 15308 | 527 | 86 | `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` |
| io | 9 | 3 | 0 | `mall-demo/src/main/java/com/macro/mall/demo/controller/RestTemplateDemoController.java` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `document/sh/Dockerfile` |
| time | 70 | 26 | 0 | `mall-admin/src/main/java/com/macro/mall/service/impl/OmsOrderServiceImpl.java` |
| serialization | 11 | 3 | 0 | `mall-common/src/main/java/com/macro/mall/common/config/BaseRedisConfig.java` |
| regex | 11 | 7 | 0 | `document/sh/mall-admin.sh` |
| events | 39 | 19 | 0 | `mall-portal/src/main/java/com/macro/mall/portal/service/impl/AlipayServiceImpl.java` |
| tests | 17 | 10 | 0 | `mall-admin/src/test/com/macro/mall/PmsDaoTests.java` |
| docs | 772 | 294 | 3 | `mall-common/src/main/java/com/macro/mall/common/service/RedisService.java` |
| debt | 31 | 12 | 0 | `document/sh/run.sh` |
| mutation | 5948 | 295 | 33 | `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPortalOrderServiceImpl.java` |
| dead_code | 779 | 168 | 5 | `mall-admin/src/main/java/com/macro/mall/service/impl/UmsAdminServiceImpl.java` |
| credential | 12 | 3 | 0 | `document/postman/mall-admin.postman_collection.json` |
| threat | 1 | 1 | 0 | `mall-admin/src/main/java/com/macro/mall/service/impl/PmsProductServiceImpl.java` |
| ml_ai | 795 | 50 | 0 | `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `mall-demo/src/main/java/com/macro/mall/demo/controller/RestTemplateDemoController.java` (Hits: 7)
- `document/sh/Dockerfile` (Hits: 1)
- `mall-admin/src/main/java/com/macro/mall/controller/MinioController.java` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **CommonResult.java** (`mall-common/src/main/java/com/macro/mall/common/api/CommonResult.java`) — 50 inbound connections
2. **CommonPage.java** (`mall-common/src/main/java/com/macro/mall/common/api/CommonPage.java`) — 34 inbound connections
3. **PmsProduct.java** (`mall-mbg/src/main/java/com/macro/mall/model/PmsProduct.java`) — 25 inbound connections
4. **PmsBrand.java** (`mall-mbg/src/main/java/com/macro/mall/model/PmsBrand.java`) — 14 inbound connections
5. **UmsMember.java** (`mall-mbg/src/main/java/com/macro/mall/model/UmsMember.java`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **EsProductServiceImpl.java** (`mall-search/src/main/java/com/macro/mall/search/service/impl/EsProductServiceImpl.java`) — 42 outbound dependencies
2. **UmsAdminServiceImpl.java** (`mall-admin/src/main/java/com/macro/mall/service/impl/UmsAdminServiceImpl.java`) — 35 outbound dependencies
3. **UmsMemberServiceImpl.java** (`mall-portal/src/main/java/com/macro/mall/portal/service/impl/UmsMemberServiceImpl.java`) — 30 outbound dependencies
4. **WebLogAspect.java** (`mall-common/src/main/java/com/macro/mall/common/log/WebLogAspect.java`) — 27 outbound dependencies
5. **UmsAdminController.java** (`mall-admin/src/main/java/com/macro/mall/controller/UmsAdminController.java`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `search` **(Many-Argument Workhorses)** (@ `mall-search/src/main/java/com/macro/mall/search/service/impl/EsProductServiceImpl.java`) -> Impact: **45.4** | LOC: 62
- `generateOrder` **(Compute Cores)** (@ `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPortalOrderServiceImpl.java`) -> Impact: **41.8** | LOC: 158
- `listCart` **(Compute Cores)** (@ `mall-portal/src/main/java/com/macro/mall/portal/service/impl/UmsMemberCouponServiceImpl.java`) -> Impact: **41.0** | LOC: 57
- `search` **(Many-Argument Workhorses)** (@ `mall-portal/src/main/java/com/macro/mall/portal/service/impl/PmsPortalProductServiceImpl.java`) -> Impact: **30.5** | LOC: 28
- `getCouponOrderItemByRelation` **(Stateful Encapsulated Methods)** (@ `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPortalOrderServiceImpl.java`) -> Impact: **25.4** | LOC: 29
  * *Intent:* /** * 获取与优惠券有关系的下单商品 * */
- `calcCartPromotion` **(Compute Cores)** (@ `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPromotionServiceImpl.java`) -> Impact: **25.4** | LOC: 83
- `getRequestIp` **(Defensive Guards)** (@ `mall-common/src/main/java/com/macro/mall/common/util/RequestUtil.java`) -> Impact: **22.7** | LOC: 30
  * *Intent:* /** * 获取请求真实IP地址 */
- `getParameter` **(Stateful Encapsulated Methods)** (@ `mall-common/src/main/java/com/macro/mall/common/log/WebLogAspect.java`) -> Impact: **18.9** | LOC: 31
  * *Intent:* /** * 根据方法和传入的参数获取请求参数 */
- `list` **(Many-Argument Workhorses)** (@ `mall-admin/src/main/java/com/macro/mall/service/impl/SmsHomeAdvertiseServiceImpl.java`) -> Impact: **16.4** | LOC: 34
- `list` **(Many-Argument Workhorses)** (@ `mall-admin/src/main/java/com/macro/mall/service/impl/PmsProductServiceImpl.java`) -> Impact: **15.3** | LOC: 26

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `mall-mbg/src/main/java/com/macro/mall/model` | 152 | 37372.4 | 7.65% | 0.0% |
| `mall-mbg/src/main/java/com/macro/mall/mapper` | 76 | 1517.76 | 0.0% | 47.37% |
| `mall-portal/src/main/java/com/macro/mall/portal/service/impl` | 15 | 1333.3 | 24.95% | 73.9% |
| `mall-admin/src/main/java/com/macro/mall/service/impl` | 31 | 1210.18 | 15.12% | 84.71% |
| `mall-admin/src/main/java/com/macro/mall/controller` | 31 | 853.82 | 5.15% | 62.17% |
| `mall-mbg/src/main/resources/com/macro/mall/mapper` | 76 | 799.52 | 0.0% | 0.0% |
| `mall-admin/src/main/java/com/macro/mall/service` | 31 | 482.68 | 0.0% | 0.0% |
| `mall-admin/src/main/java/com/macro/mall/dto` | 29 | 475.94 | 0.0% | 0.0% |
| `mall-portal/src/main/java/com/macro/mall/portal/controller` | 13 | 341.78 | 4.87% | 81.36% |
| `mall-portal/src/main/java/com/macro/mall/portal/domain` | 19 | 309.2 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsHelpCategoryMapper.java` -> **100.0%** Exposure
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsHelpMapper.java` -> **100.0%** Exposure
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsPrefrenceAreaProductRelationMapper.java` -> **100.0%** Exposure
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsSubjectCategoryMapper.java` -> **100.0%** Exposure
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsSubjectCommentMapper.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `mall-admin/src/main/java/com/macro/mall/service/impl/OmsOrderReturnApplyServiceImpl.java` -> **100.0%** Exposure
- `mall-common/src/main/java/com/macro/mall/common/api/CommonPage.java` -> **100.0%** Exposure
- `mall-common/src/main/java/com/macro/mall/common/config/BaseRedisConfig.java` -> **100.0%** Exposure
- `mall-common/src/main/java/com/macro/mall/common/exception/GlobalExceptionHandler.java` -> **100.0%** Exposure
- `mall-common/src/main/java/com/macro/mall/common/log/WebLogAspect.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `mall-admin/src/main/java/com/macro/mall/service/impl/UmsAdminServiceImpl.java` -> **11** Orphaned Functions | **0** Duplicates
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsHelpMapper.java` -> **11** Orphaned Functions | **0** Duplicates
- `mall-mbg/src/main/java/com/macro/mall/mapper/CmsTopicMapper.java` -> **11** Orphaned Functions | **0** Duplicates
- `mall-mbg/src/main/java/com/macro/mall/mapper/PmsCommentMapper.java` -> **11** Orphaned Functions | **0** Duplicates
- `mall-admin/src/main/java/com/macro/mall/service/impl/UmsAdminCacheServiceImpl.java` -> **9** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `document/postman/mall-admin.postman_collection.json` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2952` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 11.613)
- **Top Global Matches:** file_cluster_14: 11.613, file_cluster_7: 12.567, file_cluster_5: 12.767
- **Magnitude:** 1641.28 | **LOC:** 3011 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 1.646; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (93.7%), Guard Balance (formerly Safety Score) (80.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (15.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 605`, Calls & Signatures With Arguments `args: 594`, Function Declarations `func_start: 594`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 570`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 602`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.646
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004783
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsProductExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 11.187)
- **Top Global Matches:** file_cluster_14: 11.187, file_cluster_7: 12.137, file_cluster_5: 12.343
- **Magnitude:** 1422.72 | **LOC:** 2601 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **4**; blast radius 2.085; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.1%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 523`, Calls & Signatures With Arguments `args: 512`, Function Declarations `func_start: 512`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 488`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 520`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.085
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010463
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderReturnApplyExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.538)
- **Top Global Matches:** file_cluster_14: 10.538, file_cluster_7: 11.457, file_cluster_5: 11.703
- **Magnitude:** 1087.24 | **LOC:** 1971 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.586; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.6%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (20.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 386`, Function Declarations `func_start: 386`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 362`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 394`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.586
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00299
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/OmsOrderItemExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.201)
- **Top Global Matches:** file_cluster_14: 10.201, file_cluster_7: 11.07, file_cluster_5: 11.28
- **Magnitude:** 857.94 | **LOC:** 1540 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.5; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.5%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (26.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 300`, Function Declarations `func_start: 300`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 276`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 308`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.5
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003363
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsMemberExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.029)
- **Top Global Matches:** file_cluster_14: 10.029, file_cluster_7: 10.818, file_cluster_5: 10.959
- **Magnitude:** 820.4 | **LOC:** 1447 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.608; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (86.7%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (30.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterionForJDBCDate` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `addCriterionForJDBCDate` **(Encapsulated Accessors)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 279`, Function Declarations `func_start: 279`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 256`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 287`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007867
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.Iterator, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/OmsCartItemExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.935)
- **Top Global Matches:** file_cluster_14: 9.935, file_cluster_7: 10.736, file_cluster_5: 10.94
- **Magnitude:** 762.08 | **LOC:** 1361 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.543; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (87.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 264`, Function Declarations `func_start: 264`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 240`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 272`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.543
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003417
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/SmsCouponExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.945)
- **Top Global Matches:** file_cluster_14: 9.945, file_cluster_7: 10.738, file_cluster_5: 10.9
- **Magnitude:** 735.28 | **LOC:** 1311 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 1.599; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (31.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 254`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 230`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 262`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.599
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004671
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsMemberStatisticsInfoExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.811)
- **Top Global Matches:** file_cluster_14: 9.811, file_cluster_7: 10.536, file_cluster_5: 10.653
- **Magnitude:** 655.28 | **LOC:** 1161 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.461; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.7%), Mutation Surface (formerly State Flux) (35.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 224`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 200`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 232`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/CmsSubjectExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.764)
- **Top Global Matches:** file_cluster_14: 9.764, file_cluster_7: 10.466, file_cluster_5: 10.627
- **Magnitude:** 650.1 | **LOC:** 1150 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.814; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.3%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (36.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 222`, Function Declarations `func_start: 222`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 198`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 230`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.814
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsCommentExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.72)
- **Top Global Matches:** file_cluster_14: 9.72, file_cluster_7: 10.393, file_cluster_5: 10.556
- **Magnitude:** 623.5 | **LOC:** 1100 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.461; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.1%), Mutation Surface (formerly State Flux) (38.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 188`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 220`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsMemberLevelExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.694)
- **Top Global Matches:** file_cluster_14: 9.694, file_cluster_7: 10.327, file_cluster_5: 10.429
- **Magnitude:** 570.1 | **LOC:** 1000 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.898; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (87.5%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (42.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 168`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 200`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.898
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009043
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/SmsHomeAdvertiseExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.639)
- **Top Global Matches:** file_cluster_14: 9.639, file_cluster_7: 10.217, file_cluster_5: 10.33
- **Magnitude:** 548.86 | **LOC:** 960 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.814; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (83.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (45.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 160`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 192`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.814
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsProductAttributeExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.643)
- **Top Global Matches:** file_cluster_14: 9.643, file_cluster_7: 10.212, file_cluster_5: 10.298
- **Magnitude:** 538.12 | **LOC:** 939 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.683; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.8%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (46.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 156`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 188`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.683
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsProductOperateLogExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.792)
- **Top Global Matches:** file_cluster_14: 9.792, file_cluster_7: 10.381, file_cluster_5: 10.45
- **Magnitude:** 532.8 | **LOC:** 931 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.461; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.2%), Mutation Surface (formerly State Flux) (46.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 178`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 154`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 186`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsProductCategoryExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.608)
- **Top Global Matches:** file_cluster_14: 9.608, file_cluster_7: 10.139, file_cluster_5: 10.237
- **Magnitude:** 516.88 | **LOC:** 899 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.611; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.8%), Mutation Surface (formerly State Flux) (48.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 148`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 180`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.611
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/CmsTopicExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.61)
- **Top Global Matches:** file_cluster_14: 9.61, file_cluster_7: 10.125, file_cluster_5: 10.206
- **Magnitude:** 511.54 | **LOC:** 890 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.461; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.6%), Mutation Surface (formerly State Flux) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 146`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 178`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsSkuStockExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.68)
- **Top Global Matches:** file_cluster_14: 9.68, file_cluster_7: 10.229, file_cluster_5: 10.31
- **Magnitude:** 511.54 | **LOC:** 890 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.766; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 146`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 178`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.766
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.math.BigDecimal, java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/SmsCouponHistoryExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.61)
- **Top Global Matches:** file_cluster_14: 9.61, file_cluster_7: 10.125, file_cluster_5: 10.206
- **Magnitude:** 511.54 | **LOC:** 890 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 1.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 146`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 178`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006228
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/OmsCompanyAddressExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.572)
- **Top Global Matches:** file_cluster_14: 9.572, file_cluster_7: 10.069, file_cluster_5: 10.196
- **Magnitude:** 501.0 | **LOC:** 869 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.752; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.8%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (50.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 142`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 174`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.752
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00299
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsMemberReceiveAddressExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.572)
- **Top Global Matches:** file_cluster_14: 9.572, file_cluster_7: 10.069, file_cluster_5: 10.196
- **Magnitude:** 501.0 | **LOC:** 869 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.612; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.8%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (50.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 142`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 174`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003417
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsAdminExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.574)
- **Top Global Matches:** file_cluster_14: 9.574, file_cluster_7: 10.054, file_cluster_5: 10.164
- **Magnitude:** 495.66 | **LOC:** 860 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.806; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.6%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (51.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 140`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 172`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.806
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsPermissionExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.583)
- **Top Global Matches:** file_cluster_14: 9.583, file_cluster_7: 10.043, file_cluster_5: 10.119
- **Magnitude:** 484.94 | **LOC:** 840 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.461; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.9%), Mutation Surface (formerly State Flux) (53.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 136`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 168`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/PmsBrandExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.583)
- **Top Global Matches:** file_cluster_14: 9.583, file_cluster_7: 10.051, file_cluster_5: 10.128
- **Magnitude:** 484.92 | **LOC:** 839 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.824; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 136`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 168`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.824
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004484
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPortalOrderServiceImpl.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.323)
- **Top Global Matches:** file_cluster_5: 7.323, file_cluster_12: 9.119, file_cluster_7: 10.952
- **Magnitude:** 473.48 | **LOC:** 795 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 1.2; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (45.7%)
- **Documentation Coverage:** 54.7619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateOrder` **(Compute Cores)** (Impact: 41.8)
  * `getCouponOrderItemByRelation` **(Stateful Encapsulated Methods)** (Impact: 25.4)
    * *Intent:* /** * 获取与优惠券有关系的下单商品 * */
  * `getUseIntegrationAmount` **(Stateful Encapsulated Methods)** (Impact: 14.7)
    * *Intent:* /** * 获取可用积分抵扣金额 * */
  * `list` **(Generic / Templated Code)** (Impact: 12.1)
  * `cancelOrder` **(Compute Cores)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 117`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 19`
* *Defense:* Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.2
  * `Betweenness (structural):` 0.000126 | `Closeness (structural):` 0.001495
  * `Imports (Out-Degree: 26):` cn.hutool.core.bean.BeanUtil, cn.hutool.core.collection.CollUtil, com.github.pagehelper.PageHelper, com.macro.mall.common.api.CommonPage, com.macro.mall.common.exception.Asserts, com.macro.mall.common.service.RedisService, com.macro.mall.mapper.*, com.macro.mall.model.*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mall-mbg/src/main/java/com/macro/mall/model/UmsMenuExample.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.573)
- **Top Global Matches:** file_cluster_14: 9.573, file_cluster_7: 9.944, file_cluster_5: 9.978
- **Magnitude:** 447.62 | **LOC:** 770 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.679; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.7%), Mutation Surface (formerly State Flux) (58.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCriterion` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 4.3)
  * `addCriterion` **(Encapsulated Accessors)** (Impact: 3.1)
  * `Criterion` **(Stateful Encapsulated Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 122`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 154`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.679
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00299
  * `Imports (Out-Degree: 0):` java.util.ArrayList, java.util.Date, java.util.List
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `mall-portal/src/main/java/com/macro/mall/portal/domain/ConfirmOrderResult.java` (JAVA) | Magnitude: 17.72 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Decorators, Annotations & Attributes (decorators: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Private Scope (private/static/_name) (encapsulation: 10)
- `mall-admin/src/main/java/com/macro/mall/service/impl/OmsOrderReturnApplyServiceImpl.java` (JAVA) | Magnitude: 73.5 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 17), Imports & Includes (import: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `mall-admin/src/main/java/com/macro/mall/service/impl/UmsResourceServiceImpl.java` (JAVA) | Magnitude: 30.12 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 11), Decorators, Annotations & Attributes (decorators: 9)
- `mall-admin/src/main/java/com/macro/mall/service/impl/SmsFlashPromotionProductRelationServiceImpl.java` (JAVA) | Magnitude: 23.02 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 10), Decorators, Annotations & Attributes (decorators: 9)
- `mall-portal/src/main/java/com/macro/mall/portal/service/OmsPortalOrderReturnApplyService.java` (JAVA) | Magnitude: 3.6 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `mall-admin/src/main/java/com/macro/mall/controller/UmsMemberLevelController.java` (JAVA) | Magnitude: 20.58 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 13), Decorators, Annotations & Attributes (decorators: 9), Space Indentation (indent_spaces: 9)
- `mall-admin/src/main/java/com/macro/mall/service/OmsOrderSettingService.java` (JAVA) | Magnitude: 6.42 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `mall-mbg/src/main/java/com/macro/mall/model/UmsMemberRuleSettingExample.java` (JAVA) | Magnitude: 367.62 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 485), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Public / Exported Surface (api: 124), Calls & Signatures With Arguments (args: 116)
- `mall-mbg/src/main/java/com/macro/mall/model/CmsHelpExample.java` (JAVA) | Magnitude: 378.34 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 501), Structural Keywords (return/def/void/export) (structural_boundaries: 130), Public / Exported Surface (api: 128), Calls & Signatures With Arguments (args: 120)
- `mall-mbg/src/main/java/com/macro/mall/model/SmsFlashPromotionLogExample.java` (JAVA) | Magnitude: 378.34 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 501), Structural Keywords (return/def/void/export) (structural_boundaries: 130), Public / Exported Surface (api: 128), Calls & Signatures With Arguments (args: 120)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsRoleExample.java` (JAVA) | Magnitude: 378.34 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 501), Structural Keywords (return/def/void/export) (structural_boundaries: 130), Public / Exported Surface (api: 128), Calls & Signatures With Arguments (args: 120)
- `mall-mbg/src/main/java/com/macro/mall/model/CmsSubjectCommentExample.java` (JAVA) | Magnitude: 383.7 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 509), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Public / Exported Surface (api: 130), Calls & Signatures With Arguments (args: 122)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `mall-search/src/main/java/com/macro/mall/search/service/impl/EsProductServiceImpl.java` (JAVA) | Magnitude: 151.22 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Variable Declarations (core_var_decl: 55), Imports & Includes (import: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `mall-demo/src/main/java/com/macro/mall/demo/config/SecurityConfig.java` (JAVA) | Magnitude: 20.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 16), Decorators, Annotations & Attributes (decorators: 7)
- `mall-mbg/src/main/java/com/macro/mall/model/PmsAlbumExample.java` (JAVA) | Magnitude: 351.72 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 461), Structural Keywords (return/def/void/export) (structural_boundaries: 119), Public / Exported Surface (api: 118), Calls & Signatures With Arguments (args: 110)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsAdminLoginLogExample.java` (JAVA) | Magnitude: 351.74 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 461), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Public / Exported Surface (api: 118), Calls & Signatures With Arguments (args: 110)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsResourceExample.java` (JAVA) | Magnitude: 351.74 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 461), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Public / Exported Surface (api: 118), Calls & Signatures With Arguments (args: 110)
- `mall-mbg/src/main/java/com/macro/mall/model/CmsHelpCategoryExample.java` (JAVA) | Magnitude: 346.36 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 453), Structural Keywords (return/def/void/export) (structural_boundaries: 117), Public / Exported Surface (api: 116), Calls & Signatures With Arguments (args: 108)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `mall-portal/src/main/java/com/macro/mall/portal/controller/UmsMemberController.java` (JAVA) | Magnitude: 38.88 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Decorators, Annotations & Attributes (decorators: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 17)
- `mall-security/src/main/java/com/macro/mall/security/component/JwtAuthenticationTokenFilter.java` (JAVA) | Magnitude: 18.08 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 16), Private Scope (private/static/_name) (encapsulation: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `mall-admin/src/main/java/com/macro/mall/controller/PmsProductCategoryController.java` -> Churn: **85.96%** | Cog Load: 6.7928% | Debt: 79.9552%
- `mall-admin/src/main/java/com/macro/mall/controller/SmsCouponController.java` -> Churn: **80.59%** | Cog Load: 5.2607% | Debt: 96.4329%

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `mall-portal/src/main/java/com/macro/mall/portal/service/impl/UmsMemberServiceImpl.java` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 97.3403%)
- `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPortalOrderServiceImpl.java` -> **Severity: 0.013** (Bridge: 0.0001 * Flux: 99.9993%)
- `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsCartItemServiceImpl.java` -> **Severity: 0.005** (Bridge: 0.0 * Flux: 99.9832%)
- `mall-portal/src/main/java/com/macro/mall/portal/service/impl/UmsMemberCouponServiceImpl.java` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 99.9523%)
- `mall-portal/src/main/java/com/macro/mall/portal/service/impl/OmsPromotionServiceImpl.java` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.9788%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `mall-common/src/main/java/com/macro/mall/common/api/CommonResult.java` -> **Severity: 4.693** (Embedded: 0.0747 * Error Risk: 62.7869%)
- `mall-common/src/main/java/com/macro/mall/common/api/CommonPage.java` -> **Severity: 2.982** (Embedded: 0.0512 * Error Risk: 58.2975%)
- `mall-mbg/src/main/java/com/macro/mall/model/PmsProduct.java` -> **Severity: 2.24** (Embedded: 0.0406 * Error Risk: 55.1794%)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsMember.java` -> **Severity: 1.202** (Embedded: 0.022 * Error Risk: 54.5986%)
- `mall-mbg/src/main/java/com/macro/mall/model/PmsBrand.java` -> **Severity: 1.17** (Embedded: 0.0216 * Error Risk: 54.1886%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `mall-mbg/src/main/java/com/macro/mall/model/PmsProduct.java` -> **Severity: 923.7** (Blast Radius: 9.237 * Doc Risk: 100.0%)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsMember.java` -> **Severity: 780.5** (Blast Radius: 7.805 * Doc Risk: 100.0%)
- `mall-common/src/main/java/com/macro/mall/common/api/CommonPage.java` -> **Severity: 655.5** (Blast Radius: 7.866 * Doc Risk: 83.3333%)
- `mall-mbg/src/main/java/com/macro/mall/model/UmsResource.java` -> **Severity: 611.9** (Blast Radius: 6.119 * Doc Risk: 100.0%)
- `mall-mbg/src/main/java/com/macro/mall/model/PmsProductCategory.java` -> **Severity: 611.3** (Blast Radius: 6.113 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13829 call pairs -- scoped 75.4%, unique 0.0%, ambiguous 2.1%, external 22.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 13825 | 75.4% | 0.0% | 2.1% | 22.5% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 437 source files by call graph, 0 headers by include count, 232 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `mall-common/src/main/java/com/macro/mall/common/api/CommonResult.java` | 46 | 157 | 161 |
| `mall-portal/src/main/java/com/macro/mall/portal/service/impl/UmsMemberServiceImpl.java` | 10 (+1 possible) | 36 | 2 |
| `mall-mbg/src/main/java/com/macro/mall/model/OmsCartItem.java` | 6 (+1 possible) | 14 | 4 |
| `mall-mbg/src/main/java/com/macro/mall/model/PmsProductExample.java` | 6 | 12 | 0 |
| `mall-mbg/src/main/java/com/macro/mall/model/UmsMember.java` | 5 (+5 possible) | 5 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.springframework | 181 | 600 | 0 |
| io.swagger | 165 | 265 | 0 |
| org.apache.ibatis | 102 | 102 | 0 |
| lombok.Getter | 35 | 35 | 0 |
| cn.hutool | 34 | 43 | 0 |
| lombok.Setter | 34 | 34 | 0 |
| com.github | 28 | 28 | 0 |
| lombok.Data | 19 | 19 | 0 |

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
