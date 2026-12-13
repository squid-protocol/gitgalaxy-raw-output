# ARCHITECTURAL_BRIEF: mcp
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
- **Scope:** 400 analyzed artifact(s), 40529 LOC.
- **Load-bearing artifact:** `mcp-1.27.0/src/mcp/types.py` -- 169 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `mcp-1.27.0/src/mcp/server/fastmcp/server.py` -- pulls in 41 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `mcp-1.27.0/tests/server/fastmcp/test_server.py` at magnitude 1816.14 (structural weight, not risk).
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
| Total Artifacts | 432 |
| Analyzed Artifacts (Scanned) | 400 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 32 |
| Total LOC | 40529 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4581 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1812 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.6714 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 28 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 356 | 40122 | 89.0% |
| MARKDOWN | 27 | 0 | 6.8% |
| YAML | 13 | 371 | 3.2% |
| SHELL | 2 | 24 | 0.5% |
| PLAINTEXT | 1 | 0 | 0.2% |
| JSON | 1 | 12 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 400 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 32%, Large Core Modules (2) 22%, Large Core Modules (3) 12%, Declarative / Non-Code 8%, Generic / Templated Code Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 372 | 93.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 28 | 7.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 32*

**Composition by Extension & Reason:**
- `.toml`: 20x Excluded (Unsupported Extension: '.toml')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.example`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.db`: 1x Excluded (Unsupported Extension: '.db')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.yml`: 1x Zero-Density Threshold (LOC: 119, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 24.0 | 5.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.2 | 42.5 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 17.8 | 9.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 54.3 | 85.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 32.7 | 17.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 397 | 102 | 3 | `mcp-1.27.0/tests/client/test_auth.py` |
| cleanup | 1032 | 160 | 6 | `mcp-1.27.0/tests/shared/test_streamable_http.py` |
| guards | 4742 | 210 | 30 | `mcp-1.27.0/tests/server/fastmcp/test_server.py` |
| danger | 1578 | 197 | 12 | `mcp-1.27.0/src/mcp/cli/cli.py` |
| concurrency | 5329 | 218 | 40 | `mcp-1.27.0/tests/shared/test_streamable_http.py` |
| connectivity | 3510 | 301 | 22 | `mcp-1.27.0/src/mcp/types.py` |
| io | 300 | 61 | 2 | `mcp-1.27.0/tests/client/test_auth.py` |
| crypto | 5 | 5 | 0 | `mcp-1.27.0/src/mcp/client/auth/oauth2.py` |
| ipc | 49 | 13 | 0 | `mcp-1.27.0/src/mcp/os/win32/utilities.py` |
| time | 85 | 32 | 0 | `mcp-1.27.0/tests/server/fastmcp/auth/test_auth_integration.py` |
| serialization | 49 | 23 | 0 | `mcp-1.27.0/tests/shared/test_streamable_http.py` |
| regex | 14 | 8 | 0 | `mcp-1.27.0/tests/shared/test_streamable_http.py` |
| events | 516 | 69 | 3 | `mcp-1.27.0/src/mcp/server/streamable_http.py` |
| tests | 2514 | 108 | 19 | `mcp-1.27.0/tests/experimental/tasks/test_spec_compliance.py` |
| docs | 2700 | 304 | 15 | `mcp-1.27.0/src/mcp/types.py` |
| debt | 525 | 91 | 4 | `mcp-1.27.0/examples/snippets/clients/url_elicitation_client.py` |
| mutation | 17082 | 289 | 112 | `mcp-1.27.0/tests/client/test_auth.py` |
| dead_code | 1220 | 159 | 9 | `mcp-1.27.0/tests/experimental/tasks/test_spec_compliance.py` |
| credential | 18 | 5 | 0 | `mcp-1.27.0/tests/client/auth/extensions/test_client_credentials.py` |
| threat | 2 | 1 | 0 | `mcp-1.27.0/examples/servers/everything-server/mcp_everything_server/server.py` |
| ml_ai | 5 | 2 | 0 | `mcp-1.27.0/examples/fastmcp/memory.py` |
| ui | 18 | 6 | 0 | `mcp-1.27.0/tests/server/fastmcp/prompts/test_base.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2154**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `mcp-1.27.0/tests/client/test_auth.py` (Hits: 75)
- `mcp-1.27.0/tests/shared/test_streamable_http.py` (Hits: 35)
- `mcp-1.27.0/tests/server/test_sse_security.py` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **types.py** (`mcp-1.27.0/src/mcp/types.py`) — 169 inbound connections
2. **server.py** (`mcp-1.27.0/src/mcp/server/fastmcp/server.py`) — 89 inbound connections
3. **__init__.py** (`mcp-1.27.0/src/mcp/server/fastmcp/__init__.py`) — 74 inbound connections
4. **server.py** (`mcp-1.27.0/src/mcp/server/lowlevel/server.py`) — 56 inbound connections
5. **session.py** (`mcp-1.27.0/src/mcp/client/session.py`) — 53 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **server.py** (`mcp-1.27.0/src/mcp/server/fastmcp/server.py`) — 41 outbound dependencies
2. **test_streamable_http.py** (`mcp-1.27.0/tests/shared/test_streamable_http.py`) — 32 outbound dependencies
3. **server.py** (`mcp-1.27.0/src/mcp/server/lowlevel/server.py`) — 27 outbound dependencies
4. **test_sse.py** (`mcp-1.27.0/tests/shared/test_sse.py`) — 26 outbound dependencies
5. **streamable_http.py** (`mcp-1.27.0/src/mcp/server/streamable_http.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/server/fastmcp/server.py`) -> Impact: **78.9** | LOC: 96
- `_handle_post_request` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/server/streamable_http.py`) -> Impact: **69.4** | LOC: 212
  * *Intent:* """Handle POST requests containing JSON-RPC messages."""
- `func_metadata` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/server/fastmcp/utilities/func_metadata.py`) -> Impact: **61.5** | LOC: 151
- `main` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/examples/servers/simple-pagination/mcp_simple_pagination/server.py`) -> Impact: **51.9** | LOC: 172
- `install` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/cli/cli.py`) -> Impact: **48.6** | LOC: 126
- `update_claude_config` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/cli/claude.py`) -> Impact: **44.4** | LOC: 105
- `handle` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/server/auth/handlers/token.py`) -> Impact: **43.8** | LOC: 149
- `async_auth_flow` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/client/auth/oauth2.py`) -> Impact: **41.5** | LOC: 137
  * *Intent:* """HTTPX auth flow integration."""
- `handle` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/server/auth/handlers/authorize.py`) -> Impact: **40.7** | LOC: 156
  * *Intent:* # implements authorization requests for grant_type=code; # see https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1 state = None redirect_uri =...
- `sse_client` **(Many-Argument Workhorses)** (@ `mcp-1.27.0/src/mcp/client/sse.py`) -> Impact: **40.6** | LOC: 134

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `mcp-1.27.0/tests/server/fastmcp` | 10 | 4984.16 | 18.47% | 0.0% |
| `mcp-1.27.0/tests/experimental/tasks/server` | 8 | 3862.12 | 51.15% | 84.98% |
| `mcp-1.27.0/tests/client` | 16 | 3555.62 | 21.22% | 0.0% |
| `mcp-1.27.0/tests/shared` | 12 | 3248.24 | 28.44% | 0.0% |
| `mcp-1.27.0/tests/server` | 16 | 2819.38 | 21.95% | 0.0% |
| `mcp-1.27.0/src/mcp/server` | 12 | 2338.32 | 49.4% | 1.53% |
| `mcp-1.27.0/src/mcp/client` | 7 | 1864.18 | 57.02% | 1.2% |
| `mcp-1.27.0/tests/experimental/tasks/client` | 5 | 1864.02 | 46.27% | 80.0% |
| `mcp-1.27.0/tests/experimental/tasks` | 6 | 1779.16 | 10.06% | 83.33% |
| `mcp-1.27.0/tests/issues` | 16 | 1263.56 | 16.6% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `mcp-1.27.0/tests/experimental/tasks/client/test_capabilities.py` -> **100.0%** Exposure
- `mcp-1.27.0/tests/experimental/tasks/client/test_handlers.py` -> **100.0%** Exposure
- `mcp-1.27.0/tests/experimental/tasks/client/test_poll_task.py` -> **100.0%** Exposure
- `mcp-1.27.0/tests/experimental/tasks/client/test_tasks.py` -> **100.0%** Exposure
- `mcp-1.27.0/tests/experimental/tasks/server/test_context.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `mcp-1.27.0/scripts/update_doc_snippets.py` -> **100.0%** Exposure
- `mcp-1.27.0/src/mcp/cli/claude.py` -> **100.0%** Exposure
- `mcp-1.27.0/src/mcp/client/auth/oauth2.py` -> **100.0%** Exposure
- `mcp-1.27.0/src/mcp/client/auth/utils.py` -> **100.0%** Exposure
- `mcp-1.27.0/src/mcp/server/auth/middleware/client_auth.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `mcp-1.27.0/tests/experimental/tasks/test_spec_compliance.py` -> **101** Orphaned Functions | **8** Duplicates
- `mcp-1.27.0/tests/server/fastmcp/test_server.py` -> **89** Orphaned Functions | **14** Duplicates
- `mcp-1.27.0/tests/client/test_auth.py` -> **59** Orphaned Functions | **22** Duplicates
- `mcp-1.27.0/tests/server/fastmcp/test_tool_manager.py` -> **54** Orphaned Functions | **16** Duplicates
- `mcp-1.27.0/tests/shared/test_streamable_http.py` -> **54** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `mcp-1.27.0/tests/client/auth/extensions/test_client_credentials.py` -> **100.0%** Exposure
- `mcp-1.27.0/tests/shared/test_progress_notifications.py` -> **100.0%** Exposure
- `mcp-1.27.0/src/mcp/client/auth/extensions/client_credentials.py` -> **63.0315%** Exposure
- `mcp-1.27.0/tests/client/test_auth.py` -> **15.7576%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2175` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `mcp-1.27.0/tests/server/fastmcp/test_server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.115)
- **Top Global Matches:** file_cluster_12: 9.115, file_cluster_13: 9.734, file_cluster_15: 10.33
- **Magnitude:** 1816.14 | **LOC:** 1493 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.2%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 47.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_starlette_routes_with_mount_path` **(Defensive Guards)** (Impact: 14.4)
    * *Intent:* """Test that Starlette routes are correctly configured with mount path."""
  * `test_tool_structured_output_dict_str_any` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* """Test tool with dict[str, Any] structured output"""
  * `test_tool_structured_output_basemodel` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Test tool with structured output returning BaseModel"""
  * `test_streamable_http_no_redirect` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """Test that streamable HTTP routes are correctly configured."""
  * `test_tool_mixed_content` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 180 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 1092
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 710`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 228`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 89`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 142`, Async & Concurrency `concurrency: 192`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 341`, Documentation Blocks `doc: 75`, Test Assertions `test: 165`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` base64, mcp.server.fastmcp, mcp.server.fastmcp.exceptions, mcp.server.fastmcp.prompts.base, mcp.server.fastmcp.resources, mcp.server.fastmcp.utilities.types, mcp.server.session, mcp.server.transport_security...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/shared/test_streamable_http.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.353)
- **Top Global Matches:** file_cluster_12: 7.353, file_cluster_5: 8.698, file_cluster_15: 10.237
- **Magnitude:** 1782.74 | **LOC:** 2397 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (59.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 40.4494% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 38.2)
  * `handle_call_tool` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `replay_events_after` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `test_streamable_http_client_resumption` **(Defensive Guards)** (Impact: 17.4)
    * *Intent:* """Test client session resumption using sync primitives for reliable coordination."""
  * `handle_call_tool` **(Type Conversions)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 136 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 911
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 689`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 220`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 231`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 268`, Documentation Blocks `doc: 72`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` anyio, collections.abc, datetime, httpx, httpx_sse, json, mcp.client.session, mcp.client.streamable_http...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/client/test_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.655)
- **Top Global Matches:** file_cluster_12: 7.655, file_cluster_15: 8.948, file_cluster_13: 8.951
- **Magnitude:** 1341.62 | **LOC:** 2116 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_403_insufficient_scope_updates_scope_from_header` **(Many-Argument Workhorses)** (Impact: 9.0)
  * `test_oauth_discovery_fallback_conditions` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* """Test the conditions during which an AS metadata discovery fallback will be attempted."""
  * `test_auth_flow_with_no_tokens` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """Test auth flow when no tokens are available, triggering the full OAuth flow."""
  * `test_legacy_server_with_different_prm_and_root_urls` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `test_root_based_fallback_after_path_based_404` **(Many-Argument Workhorses)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 99 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 641
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 302`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* File & Network I/O `io: 75`, Public / Exported Surface `api: 108`, Async & Concurrency `concurrency: 146`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 197`, Documentation Blocks `doc: 75`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` base64, httpx, inline_snapshot, mcp.client.auth, mcp.client.auth.exceptions, mcp.client.auth.utils, mcp.server.auth.routes, mcp.server.auth.settings...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/src/mcp/server/streamable_http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.587)
- **Top Global Matches:** file_cluster_12: 7.587, file_cluster_5: 9.117, file_cluster_4: 9.683
- **Magnitude:** 1064.5 | **LOC:** 1074 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **20**; blast radius 5.216; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_post_request` **(Many-Argument Workhorses)** (Impact: 69.4)
    * *Intent:* """Handle POST requests containing JSON-RPC messages."""
  * `connect` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `_handle_get_request` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* """ Handle GET request to establish SSE. This allows the server to communicate to the client without...
  * `_replay_events` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* """ Replays events that would have been sent after the specified event ID. Only used when resumabili...
  * `handle_request` **(Many-Argument Workhorses)** (Impact: 17.1)
    * *Intent:* """Application entry point that handles all HTTP requests"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 60 instances
* *Amplified Cascading Flux:* 79 instances
* *Async & Concurrency (weighted view):* 410
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 136`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 110`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.216
  * `Betweenness (structural):` 0.000498 | `Closeness (structural):` 0.160512
  * `Imports (Out-Degree: 4):` abc, anyio, anyio.streams.memory, collections.abc, contextlib, dataclasses, http, json...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/tests/server/fastmcp/auth/test_auth_integration.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.757)
- **Top Global Matches:** file_cluster_12: 7.757, file_cluster_5: 8.362, file_cluster_0: 9.538
- **Magnitude:** 1039.12 | **LOC:** 1578 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 1.418; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (71.3%), Connectivity (formerly Api Exposure) (67.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revoke_token` **(Compute Cores)** (Impact: 11.1)
  * `test_token_expired_auth_code` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `exchange_refresh_token` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `auth_code` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `test_authorization_get` **(Many-Argument Workhorses)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 81 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 518
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 199`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 113`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 184`, Documentation Blocks `doc: 42`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.418
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.0025
  * `Imports (Out-Degree: 3):` base64, hashlib, httpx, mcp.server.auth.provider, mcp.server.auth.routes, mcp.shared.auth, pydantic, pytest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/tests/experimental/tasks/client/test_handlers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.951)
- **Top Global Matches:** file_cluster_15: 7.951, file_cluster_13: 8.187, file_cluster_11: 8.213
- **Magnitude:** 928.12 | **LOC:** 879 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Complexity Load (formerly Cognitive Load) (83.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_client_task_augmented_sampling` **(Defensive Guards)** (Impact: 8.5)
    * *Intent:* """Test that client can handle task-augmented sampling request from server."""
  * `test_client_task_augmented_elicitation` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Test that client can handle task-augmented elicitation request from server."""
  * `test_client_handles_list_tasks_request` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* """Test that client can respond to ListTasksRequest from server."""
  * `test_client_handles_get_task_request` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """Test that client can respond to GetTaskRequest from server."""
  * `test_client_returns_error_for_unhandled_task_request` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """Test that client returns error when no handler is registered for task request."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 97 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 642
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 124`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 157`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 16`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` anyio, anyio.abc, anyio.streams.memory, collections.abc, dataclasses, mcp.client.experimental.task_handlers, mcp.client.session, mcp.shared.context...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/server/fastmcp/test_tool_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.713)
- **Top Global Matches:** file_cluster_12: 7.713, file_cluster_5: 9.105, file_cluster_13: 9.561
- **Magnitude:** 843.56 | **LOC:** 923 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 33.9623% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_tools_with_different_metadata` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* """Test multiple tools with different metadata values."""
  * `test_call_tool_with_complex_model` **(Defensive Guards)** (Impact: 4.0)
  * `test_tool_with_dataclass_output` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* """Test tool with dataclass return type."""
  * `test_call_tool_with_list_str_or_str_input` **(Defensive Guards)** (Impact: 3.6)
  * `name_shrimp` **(Generic / Templated Code)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 348
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 137`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 73`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 138`, Documentation Blocks `doc: 73`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` dataclasses, json, logging, mcp.server.fastmcp, mcp.server.fastmcp.exceptions, mcp.server.fastmcp.tools, mcp.server.fastmcp.utilities.func_metadata, mcp.server.session...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/experimental/tasks/server/test_server_task_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_13: 7.457, file_cluster_11: 7.88, file_cluster_2: 8.718
- **Magnitude:** 811.76 | **LOC:** 710 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.0%), Debt Markers (formerly Tech Debt) (79.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%)
- **Documentation Coverage:** 21.7391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_message_queues_request_and_waits_for_response` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """Test that create_message() queues request and waits for response."""
  * `test_elicit_restores_status_on_cancellation` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Test that elicit() restores task status to working when cancelled."""
  * `test_create_message_restores_status_on_cancellation` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Test that create_message() restores task status to working when cancelled."""
  * `test_elicit_queues_request_and_waits_for_response` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* """Test that elicit() queues request and waits for response."""
  * `test_elicit_url_queues_request_and_waits_for_response` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* """Test that elicit_url() queues request and waits for response."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 94 instances
* *Async & Concurrency (weighted view):* 573
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 149`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 103`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 19`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` anyio, asyncio, mcp.server.experimental.task_context, mcp.server.experimental.task_result_handler, mcp.shared.exceptions, mcp.shared.experimental.tasks.in_memory_task_store, mcp.shared.experimental.tasks.message_queue, mcp.types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/experimental/tasks/server/test_store.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_13: 8.04, file_cluster_15: 9.83, file_cluster_10: 9.891
- **Magnitude:** 766.42 | **LOC:** 407 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Complexity Load (formerly Cognitive Load) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_terminal_status_transition_rejected` **(Annotated & Test Methods)** (Impact: 5.3)
    * *Intent:* """Test that transitions from terminal states are rejected. Per spec: Terminal states (completed, fa...
  * `test_list_tasks` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """Test InMemoryTaskStore list operation."""
  * `test_list_tasks_pagination` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Test InMemoryTaskStore pagination."""
  * `test_task_expiration_cleanup` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* """Test that expired tasks are cleaned up lazily."""
  * `test_task_with_null_ttl_never_expires` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """Test that tasks with null TTL never expire during cleanup."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 98 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 610
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 120`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 30`, Test Assertions `test: 69`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, datetime, mcp.shared.exceptions, mcp.shared.experimental.tasks.helpers, mcp.shared.experimental.tasks.in_memory_task_store, mcp.types, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/src/mcp/server/lowlevel/server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.07)
- **Top Global Matches:** file_cluster_5: 6.07, file_cluster_12: 8.205, file_cluster_7: 9.904
- **Magnitude:** 765.44 | **LOC:** 825 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **27**; blast radius 20.928; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Connectivity (formerly Api Exposure) (77.6%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_request` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `call_tool` **(Defensive Guards)** (Impact: 30.9)
    * *Intent:* """Register a tool call handler. Args: validate_input: If True, validates input against inputSchema....
  * `decorator` **(Defensive Guards)** (Impact: 25.3)
  * `handler` **(Defensive Guards)** (Impact: 24.4)
  * `read_resource` **(Type Conversions)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 160
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 82`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.928
  * `Betweenness (structural):` 0.015087 | `Closeness (structural):` 0.23266
  * `Imports (Out-Degree: 12):` __future__, anyio, anyio.streams.memory, base64, collections.abc, contextlib, contextvars, importlib.metadata...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/src/mcp/server/fastmcp/server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.033)
- **Top Global Matches:** file_cluster_5: 6.033, file_cluster_12: 7.429, file_cluster_7: 9.721
- **Magnitude:** 704.36 | **LOC:** 1350 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **89** in-repo importer(s); it depends on **41**; blast radius 39.985; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.6%)
- **Documentation Coverage:** 46.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 78.9)
  * `resource` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `sse_app` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* """Return an instance of the SSE server app."""
  * `streamable_http_app` **(Compute Cores)** (Impact: 21.8)
    * *Intent:* """Return an instance of the StreamableHTTP server app."""
  * `decorator` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* # Check if this should be a template sig = inspect.signature(fn) has_uri_params = "{" in uri and "}"...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 75`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 39.985
  * `Betweenness (structural):` 0.038602 | `Closeness (structural):` 0.220692
  * `Imports (Out-Degree: 30):` __future__, anyio, collections.abc, contextlib, inspect, mcp.server.auth.middleware.auth_context, mcp.server.auth.middleware.bearer_auth, mcp.server.auth.provider...
  * `Imported By (In-Degree: 89):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/tests/experimental/tasks/server/test_server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.593)
- **Top Global Matches:** file_cluster_12: 7.593, file_cluster_5: 7.961, file_cluster_7: 9.336
- **Magnitude:** 703.42 | **LOC:** 966 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Complexity Load (formerly Cognitive Load) (80.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 62.7451% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_default_task_handlers_via_enable_tasks` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* """Test that enable_tasks() auto-registers working default handlers. This exercises the default hand...
  * `test_task_metadata_is_task_property` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* """Test that RequestContext.experimental.is_task works correctly."""
  * `test_task_metadata_in_call_tool_request` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* """Test that task metadata is accessible via RequestContext when calling a tool."""
  * `test_response_routing_skips_non_matching_routers` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* """Test that routing continues to next router when first doesn't match."""
  * `test_error_routing_skips_non_matching_routers` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* """Test that error routing continues to next router when first doesn't match."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Async & Concurrency (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 102`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 131`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 101`, Documentation Blocks `doc: 20`, Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` anyio, datetime, mcp.client.session, mcp.server, mcp.server.lowlevel, mcp.server.models, mcp.server.session, mcp.shared.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/experimental/tasks/test_elicitation_scenarios.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.307)
- **Top Global Matches:** file_cluster_5: 7.307, file_cluster_12: 8.547, file_cluster_7: 8.62
- **Magnitude:** 702.44 | **LOC:** 738 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scenario4_task_augmented_tool_task_augmented_elicitation` **(Defensive Guards)** (Impact: 11.4)
    * *Intent:* """ Scenario 4: Task-augmented tool call with task-augmented elicitation. Client calls tool as task....
  * `test_scenario3_task_augmented_tool_normal_elicitation` **(Defensive Guards)** (Impact: 9.9)
    * *Intent:* """ Scenario 3: Task-augmented tool call with normal elicitation. Client calls tool as task. Inside ...
  * `test_scenario4_sampling_task_augmented_tool_task_augmented_sampling` **(Defensive Guards)** (Impact: 9.0)
    * *Intent:* """ Scenario 4 for sampling: Task-augmented tool call with task-augmented sampling. Client calls too...
  * `test_scenario1_normal_tool_normal_elicitation` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """ Scenario 1: Normal tool call with normal elicitation. Server calls session.elicit() directly, cl...
  * `test_scenario2_normal_tool_task_augmented_elicitation` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """ Scenario 2: Normal tool call with task-augmented elicitation. Server calls session.experimental....
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 367
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 86`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 102`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 15`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` anyio, mcp.client.experimental.task_handlers, mcp.client.session, mcp.server, mcp.server.experimental.task_context, mcp.server.lowlevel, mcp.shared.context, mcp.shared.experimental.tasks.helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/server/fastmcp/test_integration.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_12: 7.568, file_cluster_15: 8.432, file_cluster_13: 9.146
- **Magnitude:** 665.04 | **LOC:** 689 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.7%), Complexity Load (formerly Cognitive Load) (28.9%)
- **Documentation Coverage:** 28.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_server_with_transport` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* """Run server with specified transport."""
  * `handle_generic_notification` **(Defensive Guards)** (Impact: 11.0)
  * `test_tool_progress` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* """Test tool progress reporting."""
  * `create_client_for_transport` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* # Helper function to create client based on transport """Create the appropriate client context manag...
  * `test_basic_prompts` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Test basic prompt functionality."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 362
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 67`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 21`, Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` anyio.streams.memory, collections.abc, examples.snippets.servers, json, mcp.client.session, mcp.client.sse, mcp.client.streamable_http, mcp.shared.context...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/src/mcp/client/streamable_http.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_12: 7.291, file_cluster_5: 8.094, file_cluster_7: 10.003
- **Magnitude:** 662.68 | **LOC:** 723 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **16**; blast radius 4.512; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 71.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_sse_event` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `post_writer` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `_handle_reconnection` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `handle_get_stream` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 54 instances
* *Async & Concurrency (weighted view):* 200
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 83`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 65`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.512
  * `Betweenness (structural):` 0.00023 | `Closeness (structural):` 0.059727
  * `Imports (Out-Degree: 3):` anyio, anyio.abc, anyio.streams.memory, collections.abc, contextlib, dataclasses, datetime, httpx...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/src/mcp/client/auth/oauth2.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.054)
- **Top Global Matches:** file_cluster_12: 8.054, file_cluster_4: 8.786, file_cluster_5: 9.208
- **Magnitude:** 648.68 | **LOC:** 628 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **18**; blast radius 3.577; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%)
- **Documentation Coverage:** 18.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `async_auth_flow` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* """HTTPX auth flow integration."""
  * `prepare_token_auth` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `_perform_authorization_code_grant` **(Stateful Encapsulated Methods)** (Impact: 21.0)
    * *Intent:* """Perform the authorization redirect and get auth code."""
  * `_refresh_token` **(Stateful Encapsulated Methods)** (Impact: 14.2)
    * *Intent:* """Build token refresh request."""
  * `_exchange_token_authorization_code` **(Stateful Encapsulated Methods)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 32 instances
* *Amplified Cascading Flux:* 58 instances
* *Async & Concurrency (weighted view):* 202
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.577
  * `Betweenness (structural):` 0.000253 | `Closeness (structural):` 0.020167
  * `Imports (Out-Degree: 5):` anyio, base64, collections.abc, dataclasses, hashlib, httpx, logging, mcp.client.auth.exceptions...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/tests/experimental/tasks/client/test_tasks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.553)
- **Top Global Matches:** file_cluster_5: 7.553, file_cluster_12: 8.413, file_cluster_7: 8.855
- **Magnitude:** 584.38 | **LOC:** 484 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (92.6%), Concurrency Surface (formerly Concurrency) (85.0%), Guard Balance (formerly Safety Score) (64.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_session_experimental_list_tasks` **(I/O & Config Routines)** (Impact: 9.7)
    * *Intent:* """Test TaskClient.list_tasks() method."""
  * `test_session_experimental_cancel_task` **(I/O & Config Routines)** (Impact: 8.8)
    * *Intent:* """Test TaskClient.cancel_task() method."""
  * `test_session_experimental_get_task` **(I/O & Config Routines)** (Impact: 8.4)
    * *Intent:* """Test session.experimental.get_task() method."""
  * `test_session_experimental_get_task_result` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """Test session.experimental.get_task_result() method."""
  * `handle_call_tool` **(Generic / Templated Code)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 353
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 62`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 88`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 6`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` anyio, anyio.abc, dataclasses, mcp.client.session, mcp.server, mcp.server.lowlevel, mcp.server.models, mcp.server.session...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/experimental/tasks/server/test_run_task_flow.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.89)
- **Top Global Matches:** file_cluster_12: 7.89, file_cluster_5: 8.918, file_cluster_13: 9.865
- **Magnitude:** 578.86 | **LOC:** 543 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (52.4%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_run_task_basic_flow` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* """ Test the basic run_task flow without elicitation. 1. enable_tasks() sets up handlers 2. Client c...
  * `test_run_task_auto_fails_on_exception` **(Annotated & Test Methods)** (Impact: 7.2)
    * *Intent:* """ Test that run_task automatically fails the task when work raises. """
  * `test_run_task_doesnt_complete_if_already_terminal` **(Annotated & Test Methods)** (Impact: 6.2)
    * *Intent:* """Test that run_task doesn't auto-complete if work manually completed the task."""
  * `test_run_task_doesnt_fail_if_already_terminal` **(Annotated & Test Methods)** (Impact: 6.2)
    * *Intent:* """Test that run_task doesn't auto-fail if work manually failed/cancelled the task."""
  * `handle_call_tool` **(Type Conversions)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 51 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 344
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 59`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 13`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` anyio, mcp.client.session, mcp.server, mcp.server.experimental.request_context, mcp.server.experimental.task_context, mcp.server.experimental.task_support, mcp.server.lowlevel, mcp.shared.experimental.tasks.in_memory_task_store...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/src/mcp/client/session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.987)
- **Top Global Matches:** file_cluster_12: 6.987, file_cluster_5: 7.917, file_cluster_16: 9.521
- **Magnitude:** 549.08 | **LOC:** 616 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **15**; blast radius 13.919; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (63.9%), Connectivity (formerly Api Exposure) (62.8%)
- **Documentation Coverage:** 74.3902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.6)
  * `_received_request` **(Stateful Encapsulated Methods)** (Impact: 23.3)
  * `list_tools` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `list_resources` **(Many-Argument Workhorses)** (Impact: 13.3)
  * `list_resource_templates` **(Many-Argument Workhorses)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 167
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.919
  * `Betweenness (structural):` 0.003421 | `Closeness (structural):` 0.156741
  * `Imports (Out-Degree: 8):` anyio.lowlevel, anyio.streams.memory, datetime, jsonschema, logging, mcp.client.experimental, mcp.client.experimental.task_handlers, mcp.shared.context...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `mcp-1.27.0/tests/experimental/tasks/test_message_queue.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.547)
- **Top Global Matches:** file_cluster_12: 8.547, file_cluster_13: 8.923, file_cluster_15: 9.398
- **Magnitude:** 525.48 | **LOC:** 332 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (85.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.3%)
- **Documentation Coverage:** 29.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fifo_ordering` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """Messages are dequeued in FIFO order."""
  * `test_wait_for_message_double_check_race_condition` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* """wait_for_message returns early if message arrives after event creation but before wait."""
  * `test_separate_queues_per_task` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* """Each task has its own queue."""
  * `is_empty_with_injection` **(Compute Cores)** (Impact: 4.6)
  * `test_wait_for_message_blocks_until_message` **(Type Conversions)** (Impact: 2.9)
    * *Intent:* """wait_for_message blocks until a message is enqueued."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 357
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 82`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 24`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` anyio, datetime, mcp.shared.experimental.tasks.message_queue, mcp.shared.experimental.tasks.resolver, mcp.types, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/shared/test_sse.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.14)
- **Top Global Matches:** file_cluster_12: 8.14, file_cluster_5: 8.84, file_cluster_0: 9.093
- **Magnitude:** 516.0 | **LOC:** 605 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_request_context_isolation` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Test that request contexts are isolated between different SSE clients."""
  * `test_raw_sse_connection` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* # Tests """Test the SSE connection establishment simply with an HTTP client."""
  * `handle_call_tool` **(Generic / Templated Code)** (Impact: 7.7)
  * `__init__` **(Generic / Templated Code)** (Impact: 7.6)
  * `connection_test` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 257
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 67`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 10`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` anyio, collections.abc, httpx, httpx_sse, inline_snapshot, json, mcp.client.session, mcp.client.sse...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/server/fastmcp/test_url_elicitation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.435)
- **Top Global Matches:** file_cluster_13: 7.435, file_cluster_15: 8.234, file_cluster_11: 9.016
- **Magnitude:** 503.52 | **LOC:** 395 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.3%), Guard Balance (formerly Safety Score) (28.2%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_elicit_url_typed_results` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Test that elicit_url returns properly typed result objects."""
  * `test_deprecated_elicit_method` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """Test the deprecated elicit() method for backward compatibility."""
  * `use_deprecated_elicit` **(Annotated & Test Methods)** (Impact: 4.7)
    * *Intent:* # Use the deprecated elicit() method which should call elicit_form() result = await ctx.session.elic...
  * `test_decline` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_cancel` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Async & Concurrency (weighted view):* 348
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 35`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 78`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 12`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` anyio, mcp, mcp.client.session, mcp.server.elicitation, mcp.server.fastmcp, mcp.server.session, mcp.shared.context, mcp.shared.memory...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/client/test_session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.976)
- **Top Global Matches:** file_cluster_12: 6.976, file_cluster_15: 7.834, file_cluster_13: 8.675
- **Magnitude:** 500.94 | **LOC:** 771 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.3%), Guard Balance (formerly Safety Score) (41.9%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_client_tool_call_with_meta` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* """Test that client tool call requests can include metadata"""
  * `mock_server` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* # Receive initialization request from client session_message = await client_to_server_receive.receiv...
  * `test_client_session_initialize` **(Defensive Guards)** (Impact: 6.2)
  * `test_client_capabilities_with_custom_callbacks` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """Test that client capabilities are properly set with custom callbacks"""
  * `test_client_capabilities_with_sampling_tools` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """Test that sampling capabilities with tools are properly advertised"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 39 instances
* *Async & Concurrency (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 94`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 87`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 7`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` anyio, mcp.client.session, mcp.shared.context, mcp.shared.message, mcp.shared.session, mcp.shared.version, mcp.types, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/examples/fastmcp/memory.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.476)
- **Top Global Matches:** file_cluster_0: 7.476, file_cluster_15: 8.04, file_cluster_11: 8.85
- **Magnitude:** 492.98 | **LOC:** 334 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (95.5%), Guard Balance (formerly Safety Score) (65.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_importance` **(Compute Cores)** (Impact: 8.0)
  * `save` **(Compute Cores)** (Impact: 6.9)
  * `merge_with` **(Compute Cores)** (Impact: 6.8)
  * `add_memory` **(Compute Cores)** (Impact: 5.9)
  * `display_memory_tree` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 50 instances
* *Amplified Cascading Flux:* 20 instances
* *Api Near Db Sink:* 4 instances
* *Async & Concurrency (weighted view):* 319
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` asyncio, asyncpg, dataclasses, datetime, math, mcp.server.fastmcp, numpy, openai...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mcp-1.27.0/tests/server/fastmcp/test_elicitation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.226)
- **Top Global Matches:** file_cluster_12: 7.226, file_cluster_5: 8.283, file_cluster_7: 9.849
- **Magnitude:** 443.02 | **LOC:** 406 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 75.8621% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_elicitation_with_optional_fields` **(Defensive Guards)** (Impact: 19.6)
    * *Intent:* """Test that Optional fields work correctly in elicitation schemas."""
  * `test_elicitation_with_enum_titles` **(I/O & Config Routines)** (Impact: 16.1)
    * *Intent:* """Test elicitation with enum schemas using oneOf/anyOf for titles."""
  * `call_tool_and_assert` **(Defensive Guards)** (Impact: 11.8)
  * `enum_callback` **(Compute Cores)** (Impact: 10.8)
  * `ask_user` **(Compute Cores)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 184
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 23`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 9`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` mcp, mcp.client.session, mcp.server.fastmcp, mcp.server.session, mcp.shared.context, mcp.shared.memory, mcp.types, pydantic...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `mcp-1.27.0/examples/fastmcp/desktop.py` (PYTHON) | Magnitude: 12.3 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Documentation Blocks (doc: 3), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `mcp-1.27.0/tests/server/fastmcp/resources/test_function_resources.py` (PYTHON) | Magnitude: 164.14 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52)
- `mcp-1.27.0/src/mcp/server/auth/middleware/auth_context.py` (PYTHON) | Magnitude: 40.02 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), State Mutation (state_mutation: 5), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `mcp-1.27.0/src/mcp/server/auth/routes.py` (PYTHON) | Magnitude: 105.1 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Variable Declarations (core_var_decl: 65), snake_case Names (design_snake_case: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 53)
- `mcp-1.27.0/src/mcp/client/experimental/tasks.py` (PYTHON) | Magnitude: 74.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 16), Async & Concurrency (concurrency: 12)
- `mcp-1.27.0/examples/servers/simple-auth/mcp_simple_auth/auth_server.py` (PYTHON) | Magnitude: 111.26 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 43)
- `mcp-1.27.0/src/mcp/os/win32/utilities.py` (PYTHON) | Magnitude: 183.84 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 37)
- `mcp-1.27.0/tests/server/fastmcp/resources/test_file_resources.py` (PYTHON) | Magnitude: 77.12 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `mcp-1.27.0/src/mcp/server/auth/handlers/metadata.py` (PYTHON) | Magnitude: 10.42 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 12), Imports & Includes (import: 5), Public / Exported Surface (api: 4)
- `mcp-1.27.0/tests/shared/test_tool_name_validation.py` (PYTHON) | Magnitude: 94.78 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Defensive Checks (assert/try/guards) (safety: 36), Documentation Blocks (doc: 25)
- `mcp-1.27.0/examples/snippets/servers/lifespan_example.py` (PYTHON) | Magnitude: 38.86 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Space Indentation (indent_spaces: 15), Documentation Blocks (doc: 8), Public / Exported Surface (api: 7)
- `mcp-1.27.0/tests/client/auth/extensions/test_client_credentials.py` (PYTHON) | Magnitude: 302.82 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Variable Declarations (core_var_decl: 138), snake_case Names (design_snake_case: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 122)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `mcp-1.27.0/tests/shared/test_exceptions.py` (PYTHON) | Magnitude: 51.1 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `mcp-1.27.0/tests/server/lowlevel/test_helper_types.py` (PYTHON) | Magnitude: 15.76 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `mcp-1.27.0/examples/snippets/servers/elicitation.py` (PYTHON) | Magnitude: 58.24 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 17)
- `mcp-1.27.0/examples/snippets/servers/notifications.py` (PYTHON) | Magnitude: 10.52 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 6), Space Indentation (indent_spaces: 6), Imports & Includes (import: 2)
- `mcp-1.27.0/tests/shared/test_httpx_utils.py` (PYTHON) | Magnitude: 8.94 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 4), State Mutation (state_mutation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `mcp-1.27.0/tests/experimental/tasks/server/test_integration.py` (PYTHON) | Magnitude: 323.72 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 238), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Variable Declarations (core_var_decl: 77), snake_case Names (design_snake_case: 65)
- `mcp-1.27.0/tests/server/lowlevel/test_server_listing.py` (PYTHON) | Magnitude: 139.56 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 31)
- `mcp-1.27.0/.github/actions/conformance/client.py` (PYTHON) | Magnitude: 385.48 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 210), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Variable Declarations (core_var_decl: 78), snake_case Names (design_snake_case: 73)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `mcp-1.27.0/examples/servers/simple-auth/mcp_simple_auth/server.py` (PYTHON) | Magnitude: 32.14 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 26)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `mcp-1.27.0/src/mcp/server/fastmcp/server.py` -> **Severity: 3.837** (Bridge: 0.0386 * Flux: 99.3998%)
- `mcp-1.27.0/src/mcp/server/lowlevel/server.py` -> **Severity: 1.509** (Bridge: 0.0151 * Flux: 99.9937%)
- `mcp-1.27.0/src/mcp/server/session.py` -> **Severity: 0.928** (Bridge: 0.0093 * Flux: 99.5971%)
- `mcp-1.27.0/src/mcp/server/auth/routes.py` -> **Severity: 0.714** (Bridge: 0.0071 * Flux: 99.9849%)
- `mcp-1.27.0/src/mcp/server/lowlevel/experimental.py` -> **Severity: 0.401** (Bridge: 0.004 * Flux: 99.9991%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `mcp-1.27.0/src/mcp/types.py` -> **Severity: 26.534** (Embedded: 0.4715 * Error Risk: 56.2774%)
- `mcp-1.27.0/src/mcp/shared/context.py` -> **Severity: 20.251** (Embedded: 0.2531 * Error Risk: 80.0%)
- `mcp-1.27.0/src/mcp/shared/exceptions.py` -> **Severity: 18.875** (Embedded: 0.2359 * Error Risk: 80.0%)
- `mcp-1.27.0/src/mcp/server/session.py` -> **Severity: 16.436** (Embedded: 0.2665 * Error Risk: 61.6732%)
- `mcp-1.27.0/src/mcp/server/lowlevel/server.py` -> **Severity: 15.385** (Embedded: 0.2327 * Error Risk: 66.1274%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `mcp-1.27.0/src/mcp/shared/auth.py` -> **Severity: 1929.7** (Blast Radius: 19.297 * Doc Risk: 100.0%)
- `mcp-1.27.0/src/mcp/server/lowlevel/server.py` -> **Severity: 1883.52** (Blast Radius: 20.928 * Doc Risk: 90.0%)
- `mcp-1.27.0/src/mcp/server/fastmcp/server.py` -> **Severity: 1877.556** (Blast Radius: 39.985 * Doc Risk: 46.9565%)
- `mcp-1.27.0/src/mcp/server/session.py` -> **Severity: 1056.331** (Blast Radius: 15.567 * Doc Risk: 67.8571%)
- `mcp-1.27.0/src/mcp/client/session.py` -> **Severity: 1035.437** (Blast Radius: 13.919 * Doc Risk: 74.3902%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 240 literal sites + 2 sites through wrappers = 242
- **`panics_and_aborts`:** 384 literal sites + 2 sites through wrappers = 386

- `version` (function, debug_prints, primitive): 2 call sites in 2 files -- `mcp-1.27.0/src/mcp/cli/cli.py`
- `version` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `mcp-1.27.0/src/mcp/cli/cli.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10876 call pairs -- scoped 50.4%, unique 0.0%, ambiguous 7.4%, external 42.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 10869 | 50.4% | 0.0% | 7.4% | 42.2% |
| shell | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 283 source files by call graph, 0 headers by include count, 117 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `mcp-1.27.0/src/mcp/server/fastmcp/server.py` | 110 (+9 possible) | 275 | 466 |
| `mcp-1.27.0/src/mcp/server/lowlevel/server.py` | 31 (+24 possible) | 69 | 155 |
| `mcp-1.27.0/src/mcp/shared/memory.py` | 21 | 103 | 104 |
| `mcp-1.27.0/src/mcp/shared/exceptions.py` | 15 | 29 | 49 |
| `mcp-1.27.0/src/mcp/client/streamable_http.py` | 12 | 44 | 71 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 99 | 99 | 0 |
| pydantic | 97 | 101 | 0 |
| anyio | 74 | 107 | 0 |
| starlette | 48 | 128 | 0 |
| httpx | 28 | 28 | 0 |
| uvicorn | 19 | 19 | 0 |
| click | 16 | 16 | 0 |
| typing_extensions | 10 | 10 | 0 |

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
