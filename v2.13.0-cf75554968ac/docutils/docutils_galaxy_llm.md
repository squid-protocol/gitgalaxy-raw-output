# ARCHITECTURAL_BRIEF: docutils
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
- **Scope:** 475 analyzed artifact(s), 73638 LOC.
- **Load-bearing artifact:** `docutils-0.22.4/docutils/nodes.py` -- 150 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docutils-0.22.4/docutils/writers/odf_odt/__init__.py` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `docutils-0.22.4/docutils/writers/odf_odt/__init__.py` at magnitude 3666.4 (structural weight, not risk).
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
| Total Artifacts | 765 |
| Analyzed Artifacts (Scanned) | 475 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 290 |
| Total LOC | 73638 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3697 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0435 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5182 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 28 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 349 | 45414 | 73.5% |
| CSS | 43 | 4643 | 9.1% |
| PLAINTEXT | 39 | 0 | 8.2% |
| HTML | 23 | 21931 | 4.8% |
| XML | 14 | 0 | 2.9% |
| JAVASCRIPT | 3 | 1548 | 0.6% |
| SHELL | 1 | 80 | 0.2% |
| MARKDOWN | 1 | 0 | 0.2% |
| CSV | 1 | 5 | 0.2% |
| MAKEFILE | 1 | 17 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 474 |
| utf-16-be | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 28%, Compute Cores Files 24%, Data / Markup / Trivial 24%, Parameter Forwarders Files 11%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 435 | 91.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 40 | 8.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 290*

**Composition by Extension & Reason:**
- `.rst`: 184x Excluded (Unsupported Extension: '.rst')
- `.el`: 24x Excluded (Unsupported Extension: '.el')
- `.tex`: 21x Excluded (Unsupported Extension: '.tex')
- `.png`: 18x Excluded (Explicitly Denied Extension: '.png')
- `.odt`: 14x Excluded (Explicitly Denied Extension: '.odt')
- `.html`: 1x Excluded (Saturation: Line 61 exceeds 500 chars), 1x Excluded (Saturation: Line 15 exceeds 500 chars), 1x Excluded (Saturation: Line 22 exceeds 500 chars)
- `no_extension`: 4x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.docutils-update')
- `.dtd`: 3x Excluded (Unsupported Extension: '.dtd')
- `.conf`: 3x Excluded (Unsupported Extension: '.conf')
- `.css`: 3x Excluded (Machine-Generated Source Code Signature: 12 LOC)
- `.swf`: 1x Excluded (Unsupported Extension: '.swf')
- `.mp4`: 1x Excluded (Explicitly Denied Extension: '.mp4')
- `.sty`: 1x Excluded (Unsupported Extension: '.sty')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 26 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 89.1 | 15.7 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.9 | 49.9 | 52.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.2 | 3.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 15.6 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 13.5 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 46.7 | 28.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 409 | 182 | 2 | `docutils-0.22.4/test/test_nodes.py` |
| cleanup | 479 | 176 | 2 | `docutils-0.22.4/test/test_nodes.py` |
| guards | 1367 | 124 | 5 | `docutils-0.22.4/docutils/nodes.py` |
| danger | 1150 | 242 | 4 | `docutils-0.22.4/docutils/nodes.py` |
| concurrency | 50 | 15 | 0 | `docutils-0.22.4/docutils/nodes.py` |
| connectivity | 4605 | 252 | 17 | `docutils-0.22.4/test/functional/expected/standalone_rst_html5.html` |
| io | 2416 | 63 | 2 | `docutils-0.22.4/test/functional/expected/standalone_rst_html5.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 14 | 3 | 0 | `docutils-0.22.4/docutils/utils/math/tex2mathml_extern.py` |
| time | 12 | 6 | 0 | `docutils-0.22.4/docutils/writers/odf_odt/__init__.py` |
| serialization | 21 | 10 | 0 | `docutils-0.22.4/docutils/writers/odf_odt/__init__.py` |
| regex | 150 | 27 | 0 | `docutils-0.22.4/docutils/parsers/rst/states.py` |
| events | 11 | 7 | 0 | `docutils-0.22.4/docutils/core.py` |
| tests | 2014 | 152 | 5 | `docutils-0.22.4/test/test_nodes.py` |
| docs | 1641 | 322 | 5 | `docutils-0.22.4/docutils/nodes.py` |
| debt | 285 | 74 | 1 | `docutils-0.22.4/docutils/writers/latex2e/__init__.py` |
| mutation | 27342 | 363 | 88 | `docutils-0.22.4/test/functional/expected/mathematics_mathml_blahtexml.html` |
| dead_code | 870 | 191 | 2 | `docutils-0.22.4/docutils/writers/manpage.py` |
| credential | 4 | 3 | 0 | `docutils-0.22.4/test/functional/expected/misc_rst_html5.html` |
| threat | 34 | 6 | 0 | `docutils-0.22.4/docutils/utils/punctuation_chars.py` |
| ml_ai | 6995 | 11 | 0 | `docutils-0.22.4/test/functional/expected/mathematics_mathml.html` |
| ui | 421 | 39 | 0 | `docutils-0.22.4/test/functional/expected/standalone_rst_html5.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docutils-0.22.4/test/functional/expected/standalone_rst_html5.html` (Hits: 609)
- `docutils-0.22.4/test/functional/expected/standalone_rst_html4css1.html` (Hits: 452)
- `docutils-0.22.4/docs/user/rst/quickref.html` (Hits: 279)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **nodes.py** (`docutils-0.22.4/docutils/nodes.py`) — 150 inbound connections
2. **__init__.py** (`docutils-0.22.4/docutils/utils/__init__.py`) — 143 inbound connections
3. **frontend.py** (`docutils-0.22.4/docutils/frontend.py`) — 126 inbound connections
4. **__init__.py** (`docutils-0.22.4/docutils/parsers/__init__.py`) — 116 inbound connections
5. **__init__.py** (`docutils-0.22.4/docutils/parsers/rst/__init__.py`) — 100 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`docutils-0.22.4/docutils/writers/odf_odt/__init__.py`) — 25 outbound dependencies
2. **buildhtml.py** (`docutils-0.22.4/tools/buildhtml.py`) — 17 outbound dependencies
3. **nodes.py** (`docutils-0.22.4/docutils/nodes.py`) — 16 outbound dependencies
4. **__init__.py** (`docutils-0.22.4/docutils/utils/__init__.py`) — 15 outbound dependencies
5. **_html_base.py** (`docutils-0.22.4/docutils/writers/_html_base.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handle_cmd` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/utils/math/latex2mathml.py`) -> Impact: **165.3** | LOC: 306
  * *Intent:* # math(msub(mi('x'), mtext('in'))) # >>> parse_latex_math(math(), '2⌘') # Traceback (most recent call last): # docutils.utils.math.MathError: Unsuppor...
- `from_string` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/utils/_roman_numerals.py`) -> Impact: **69.1** | LOC: 101
  * *Intent:* """Create a ``RomanNumeral`` from a well-formed string representation. Returns ``RomanNumeral`` or raises ``InvalidRomanNumeralError``. >>> answer = R...
- `__init__` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/writers/latex2e/__init__.py`) -> Impact: **63.8** | LOC: 195
- `parse_directive_block` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/parsers/rst/states.py`) -> Impact: **63.5** | LOC: 45
- `phrase_ref` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/parsers/rst/states.py`) -> Impact: **61.9** | LOC: 74
  * *Intent:* # `text` is ignored (since 0.16) match = self.patterns.embedded_link.search(escaped) if match: # embedded <URI> or <alias_> text = escaped[:match.star...
- `starttag` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/writers/_html_base.py`) -> Impact: **61.5** | LOC: 65
  * *Intent:* """ Construct and return a start tag given a node (id & class attributes are extracted), tag name, and optional attributes. """
- `findall` **(Many-Argument Workhorses)** (@ `docutils-0.22.4/docutils/nodes.py`) -> Impact: **59.9** | LOC: 87
- `keys` **(Compute Cores)** (@ `docutils-0.22.4/docutils/writers/s5_html/themes/default/slides.js`) -> Impact: **59.7** | LOC: 62
  * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
- `keys` **(Compute Cores)** (@ `docutils-0.22.4/test/functional/expected/ui/default/slides.js`) -> Impact: **59.7** | LOC: 62
  * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
- `keys` **(Compute Cores)** (@ `docutils-0.22.4/test/functional/expected/ui/small-black/slides.js`) -> Impact: **59.7** | LOC: 62
  * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `docutils-0.22.4/docutils` | 8 | 4758.04 | 33.91% | 10.57% |
| `docutils-0.22.4/docutils/parsers/rst` | 4 | 4445.82 | 37.62% | 4.6% |
| `docutils-0.22.4/docutils/utils/math` | 8 | 4312.18 | 30.36% | 5.81% |
| `docutils-0.22.4/docutils/writers` | 6 | 4093.7 | 37.41% | 56.83% |
| `docutils-0.22.4/docutils/writers/odf_odt` | 3 | 3874.22 | 67.77% | 2.78% |
| `docutils-0.22.4/docutils/writers/latex2e` | 1 | 3525.76 | 75.84% | 13.69% |
| `docutils-0.22.4/docutils/transforms` | 9 | 2434.2 | 38.21% | 26.56% |
| `docutils-0.22.4/test/functional/expected` | 23 | 2237.51 | 0.15% | 0.0% |
| `docutils-0.22.4/docutils/parsers/rst/directives` | 9 | 2027.62 | 39.55% | 12.67% |
| `docutils-0.22.4/test` | 20 | 1876.58 | 14.09% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `docutils-0.22.4/docutils/writers/html4css1/__init__.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/writers/html5_polyglot/__init__.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/writers/manpage.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/writers/docutils_xml.py` -> **99.5033%** Exposure
- `docutils-0.22.4/docutils/parsers/rst/languages/pl.py` -> **97.8918%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docutils-0.22.4/docutils/languages/__init__.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/parsers/docutils_xml.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/parsers/recommonmark_wrapper.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/parsers/rst/directives/admonitions.py` -> **100.0%** Exposure
- `docutils-0.22.4/docutils/parsers/rst/directives/body.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `docutils-0.22.4/docutils/writers/manpage.py` -> **164** Orphaned Functions | **0** Duplicates
- `docutils-0.22.4/docutils/writers/html4css1/__init__.py` -> **80** Orphaned Functions | **0** Duplicates
- `docutils-0.22.4/test/test_nodes.py` -> **59** Orphaned Functions | **0** Duplicates
- `docutils-0.22.4/docutils/writers/html5_polyglot/__init__.py` -> **34** Orphaned Functions | **0** Duplicates
- `docutils-0.22.4/test/test_utils/test__init__.py` -> **26** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1458` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `docutils-0.22.4/docutils/writers/odf_odt/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.873)
- **Top Global Matches:** file_cluster_15: 5.873, file_cluster_12: 6.159, file_cluster_16: 8.012
- **Magnitude:** 3666.4 | **LOC:** 3462 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **25**; blast radius 1.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.2%), Guard Balance (formerly Safety Score) (79.9%), Connectivity (formerly Api Exposure) (77.4%)
- **Documentation Coverage:** 94.8718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_field_element` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `generate_image` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `visit_image` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* # Capture the image file. source = node['uri'] uri_parts = urllib.parse.urlparse(source) if uri_part...
  * `update_stylesheet` **(Many-Argument Workhorses)** (Impact: 27.0)
    * *Intent:* """Update xml style sheet element with language and region/country."""
  * `add_header_footer` **(Compute Cores)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 522 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 2013
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 357`, Structural Keywords (return/def/void/export) `structural_boundaries: 472`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 276`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 969`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 275`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.086
  * `Betweenness (structural):` 0.000167 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 12):` .pygmentsformatter, __future__, configparser, copy, docutils, docutils.parsers.rst.directives.images, docutils.readers, docutils.transforms...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/writers/latex2e/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.608)
- **Top Global Matches:** file_cluster_12: 6.608, file_cluster_4: 7.919, file_cluster_15: 8.155
- **Magnitude:** 3525.76 | **LOC:** 3418 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 1.881; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Complexity Load (formerly Cognitive Load) (75.8%), Connectivity (formerly Api Exposure) (70.0%)
- **Documentation Coverage:** 87.5764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 63.8)
  * `encode` **(Many-Argument Workhorses)** (Impact: 49.3)
    * *Intent:* """Return text with 'problematic' characters escaped. * Escape the special printing characters ``# $...
  * `visit_literal_block` **(Many-Argument Workhorses)** (Impact: 45.5)
    * *Intent:* """Render a literal block. Corresponding rST elements: literal block, parsed-literal, code. """
  * `depart_docinfo_item` **(Defensive Guards)** (Impact: 35.0)
  * `visit_contents` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* """Write the table of contents. Called from visit_topic() for "contents" topics. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 517 instances
* *State Mutation (weighted view):* 1819
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 424`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 245`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 785`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 29`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 246`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.881
  * `Betweenness (structural):` 0.000257 | `Closeness (structural):` 0.01085
  * `Imports (Out-Degree: 10):` __future__, docutils, docutils.transforms, docutils.utils._roman_numerals, docutils.utils.math, pathlib, re, string...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/parsers/rst/states.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.658)
- **Top Global Matches:** file_cluster_12: 6.658, file_cluster_15: 8.052, file_cluster_4: 8.538
- **Magnitude:** 3468.5 | **LOC:** 3267 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **10**; blast radius 23.206; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (83.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.8%)
- **Documentation Coverage:** 51.9713% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_directive_block` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `phrase_ref` **(Many-Argument Workhorses)** (Impact: 61.9)
    * *Intent:* # `text` is ignored (since 0.16) match = self.patterns.embedded_link.search(escaped) if match: # emb...
  * `nested_parse` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `parse_enumerator` **(Many-Argument Workhorses)** (Impact: 32.7)
    * *Intent:* """ Analyze an enumerator and return the results. :Return: - the enumerator format ('period', 'paren...
  * `substitution_def` **(Many-Argument Workhorses)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 542 instances
* *State Mutation (weighted view):* 2000
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 354`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 916`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 162`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 106`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.206
  * `Betweenness (structural):` 0.008688 | `Closeness (structural):` 0.207339
  * `Imports (Out-Degree: 12):` __future__, docutils, docutils.nodes, docutils.parsers.rst, docutils.statemachine, docutils.utils, docutils.utils._roman_numerals, re...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/utils/math/math2html.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.821)
- **Top Global Matches:** file_cluster_15: 5.821, file_cluster_12: 6.06, file_cluster_16: 8.233
- **Magnitude:** 2668.78 | **LOC:** 3167 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.848; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 99.6416% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readtag` **(Compute Cores)** (Impact: 16.8)
  * `writepos` **(Compute Cores)** (Impact: 16.6)
  * `parseformula` **(Compute Cores)** (Impact: 15.6)
  * `readoption` **(Defensive Guards)** (Impact: 15.2)
  * `read` **(Compute Cores)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 282 instances
* *State Mutation (weighted view):* 1110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 749`, Calls & Signatures With Arguments `args: 305`, Function Declarations `func_start: 293`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 546`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 337`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.848
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.015535
  * `Imports (Out-Degree: 1):` __future__, docutils.utils.math, pathlib, sys, unicodedata
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/writers/_html_base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.997)
- **Top Global Matches:** file_cluster_12: 5.997, file_cluster_7: 8.691, file_cluster_15: 8.768
- **Magnitude:** 2409.92 | **LOC:** 1896 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **14**; blast radius 2.151; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.1%), Connectivity (formerly Api Exposure) (80.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.1923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `starttag` **(Many-Argument Workhorses)** (Impact: 61.5)
    * *Intent:* """ Construct and return a start tag given a node (id & class attributes are extracted), tag name, a...
  * `visit_math` **(Many-Argument Workhorses)** (Impact: 43.3)
    * *Intent:* # Also called from `visit_math_block()`: is_block = isinstance(node, nodes.math_block) format = self...
  * `visit_image` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* # reference/embed images (still images and videos) uri = node['uri'] alt = node.get('alt', uri) mime...
  * `prepare_svg` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* # Parse SVG source `code` (ignoring comments and preamble code), # add relevant attributes from `nod...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 347 instances
* *State Mutation (weighted view):* 1282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 588`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 207`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.151
  * `Betweenness (structural):` 0.001046 | `Closeness (structural):` 0.02345
  * `Imports (Out-Degree: 15):` __future__, base64, docutils, docutils.parsers.rst.directives, docutils.parsers.rst.directives.images, docutils.transforms, docutils.utils.math, mimetypes...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/nodes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.213)
- **Top Global Matches:** file_cluster_5: 7.213, file_cluster_12: 7.846, file_cluster_7: 9.678
- **Magnitude:** 1836.82 | **LOC:** 3342 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **150** in-repo importer(s); it depends on **16**; blast radius 118.828; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (96.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 64.9547% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findall` **(Many-Argument Workhorses)** (Impact: 59.9)
  * `set_duplicate_name_id` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `set_id` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `validate_content` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `pformat` **(Defensive Guards)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 176 instances
* *State Mutation (weighted view):* 610
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 537`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 136`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, State Mutation `state_mutation: 258`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 286`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 211`, Immutability (const/readonly/final) `immutability_locks: 81`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 118.828
  * `Betweenness (structural):` 0.009009 | `Closeness (structural):` 0.347396
  * `Imports (Out-Degree: 5):` __future__, collections, collections.abc, docutils.frontend, docutils.transforms, docutils.utils, docutils.utils._typing, os...
  * `Imported By (In-Degree: 150):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/writers/manpage.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_12: 6.652, file_cluster_15: 7.482, file_cluster_16: 8.128
- **Magnitude:** 1364.16 | **LOC:** 1354 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.343; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 94.4304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_start` **(Stateful Encapsulated Methods)** (Impact: 30.8)
  * `astext` **(Compute Cores)** (Impact: 21.4)
    * *Intent:* """Return the final formatted document as a string."""
  * `depart_document` **(Compute Cores)** (Impact: 15.2)
  * `_visit_reference_with_macro` **(Stateful Encapsulated Methods)** (Impact: 13.3)
    * *Intent:* % insert_URI_breakpoints(node['refuri'])) # elif 'refid' in node: # use UR/UE or MT/ME if 'refuri' i...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 135 instances
* *State Mutation (weighted view):* 553
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 283`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 164`
* *Architecture:* Public / Exported Surface `api: 196`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.343
  * `Betweenness (structural):` 0.000104 | `Closeness (structural):` 0.004219
  * `Imports (Out-Degree: 7):` __future__, docutils, docutils.utils._roman_numerals, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/writers/html4css1/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.463)
- **Top Global Matches:** file_cluster_12: 6.463, file_cluster_15: 7.598, file_cluster_4: 9.382
- **Magnitude:** 1165.06 | **LOC:** 965 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 1.792; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.9%), Guard Balance (formerly Safety Score) (83.0%)
- **Documentation Coverage:** 97.8836% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_image` **(Defensive Guards)** (Impact: 48.2)
  * `should_be_compact_paragraph` **(Defensive Guards)** (Impact: 29.2)
    * *Intent:* # Omit <p> tags to produce visually compact lists (less vertical # whitespace) as CSS styling requir...
  * `visit_field_list` **(Defensive Guards)** (Impact: 20.4)
  * `visit_literal` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* # use <tt> (not supported by HTML5), # cater for limited styling options in CSS1 using hard-coded NB...
  * `footnote_backrefs` **(Compute Cores)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 163 instances
* *State Mutation (weighted view):* 603
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 277`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 97`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.792
  * `Betweenness (structural):` 0.000442 | `Closeness (structural):` 0.019636
  * `Imports (Out-Degree: 6):` __future__, docutils, docutils.writers, docutils.writers._html_base, os.path, re
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/statemachine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.611)
- **Top Global Matches:** file_cluster_12: 6.611, file_cluster_15: 8.72, file_cluster_4: 9.54
- **Magnitude:** 1138.42 | **LOC:** 1535 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **5**; blast radius 7.308; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 39.8876% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_indented` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `run` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `check_line` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* """ Examine one line of input for a transition match & execute its method. Parameters: - `context`: ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `get_2D_block` **(Many-Argument Workhorses)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 141 instances
* *State Mutation (weighted view):* 491
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 209`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 103`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 98`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.308
  * `Betweenness (structural):` 0.000263 | `Closeness (structural):` 0.174565
  * `Imports (Out-Degree: 1):` __future__, docutils, re, sys, unicodedata
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/utils/math/latex2mathml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.758)
- **Top Global Matches:** file_cluster_6: 5.758, file_cluster_8: 11.712, file_cluster_4: 13.015
- **Magnitude:** 1050.76 | **LOC:** 1253 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.848; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.3%)
- **Documentation Coverage:** 34.375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_cmd` **(Many-Argument Workhorses)** (Impact: 165.3)
    * *Intent:* # math(msub(mi('x'), mtext('in'))) # >>> parse_latex_math(math(), '2⌘') # Traceback (most recent cal...
  * `parse_latex_math` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* # Test: # >>> tex_optarg(' [optional argument] after whitespace') # ('optional argument', ' after wh...
  * `handle_script_or_limit` **(Defensive Guards)** (Impact: 37.5)
    * *Intent:* # >>> handle_math_alphabet('mathrm', math(), '\\alpha') # (math(mi('α', mathvariant='normal')), '') ...
  * `handle_math_alphabet` **(Defensive Guards)** (Impact: 23.2)
    * *Intent:* # (mover(mo('_', accent='true'), switch=True, accent='false'), '{981}') # >>> handle_cmd('bar', math...
  * `tex_group` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* # Test: # # >>> tex_token('{opening bracket of group}') # ('{', 'opening bracket of group}') # >>> t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 675
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 245`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.848
  * `Betweenness (structural):` 0.000201 | `Closeness (structural):` 0.015535
  * `Imports (Out-Degree: 4):` docutils.utils.math, docutils.utils.math.mathml_elements, re, unicodedata
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/transforms/references.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.02)
- **Top Global Matches:** file_cluster_6: 7.02, file_cluster_8: 12.948, file_cluster_4: 13.43
- **Magnitude:** 919.54 | **LOC:** 991 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **3**; blast radius 2.168; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.4%)
- **Documentation Coverage:** 81.4815% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `apply` **(Defensive Guards)** (Impact: 38.5)
  * `resolve_indirect_target` **(Defensive Guards)** (Impact: 33.3)
  * `visit_reference` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `resolve_indirect_references` **(Defensive Guards)** (Impact: 29.6)
  * `apply` **(Defensive Guards)** (Impact: 25.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 153 instances
* *State Mutation (weighted view):* 516
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 210`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.168
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.038571
  * `Imports (Out-Degree: 3):` __future__, docutils, docutils.transforms
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/frontend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.958)
- **Top Global Matches:** file_cluster_12: 6.958, file_cluster_5: 7.587, file_cluster_7: 9.702
- **Magnitude:** 745.96 | **LOC:** 1179 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **126** in-repo importer(s); it depends on **13**; blast radius 64.027; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `populate_from_components` **(Compute Cores)** (Impact: 22.3)
  * `make_paths_absolute` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `filter_settings_spec` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `validate_math_output` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 118`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 42`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 64.027
  * `Betweenness (structural):` 0.000556 | `Closeness (structural):` 0.313175
  * `Imports (Out-Degree: 4):` __future__, codecs, collections.abc, configparser, docutils, docutils.io, optparse, os...
  * `Imported By (In-Degree: 126):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/test/functional/expected/ui/default/slides.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.985)
- **Top Global Matches:** file_cluster_4: 6.985, file_cluster_15: 10.097, file_cluster_9: 10.825
- **Magnitude:** 606.92 | **LOC:** 559 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.829; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (15.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keys` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
  * `go` **(Compute Cores)** (Impact: 28.9)
  * `getIncrementals` **(Compute Cores)** (Impact: 21.5)
  * `clicker` **(Compute Cores)** (Impact: 19.2)
  * `slideLabel` **(I/O & Config Routines)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 101`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.829
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00211
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/test/functional/expected/ui/small-black/slides.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.985)
- **Top Global Matches:** file_cluster_4: 6.985, file_cluster_15: 10.097, file_cluster_9: 10.825
- **Magnitude:** 606.92 | **LOC:** 559 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.829; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (15.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keys` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
  * `go` **(Compute Cores)** (Impact: 28.9)
  * `getIncrementals` **(Compute Cores)** (Impact: 21.5)
  * `clicker` **(Compute Cores)** (Impact: 19.2)
  * `slideLabel` **(I/O & Config Routines)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 101`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.829
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00211
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/writers/s5_html/themes/default/slides.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_4: 6.983, file_cluster_15: 10.092, file_cluster_9: 10.823
- **Magnitude:** 605.92 | **LOC:** 559 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keys` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
  * `go` **(Compute Cores)** (Impact: 28.9)
  * `getIncrementals` **(Compute Cores)** (Impact: 21.5)
  * `clicker` **(Compute Cores)** (Impact: 19.2)
  * `slideLabel` **(I/O & Config Routines)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 101`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.726
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docutils-0.22.4/docutils/parsers/rst/directives/misc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.133)
- **Top Global Matches:** file_cluster_12: 7.133, file_cluster_15: 7.737, file_cluster_9: 7.892
- **Magnitude:** 601.92 | **LOC:** 691 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 1.42; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%), Connectivity (formerly Api Exposure) (64.6%)
- **Documentation Coverage:** 55.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 21.6)
  * `read_file` **(Defensive Guards)** (Impact: 16.2)
    * *Intent:* """Read text file at `path`. Clip and return content. Provisional. """
  * `as_literal_block` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* """Return list with literal_block containing `text`. Provisional """
  * `run` **(Defensive Guards)** (Impact: 14.0)
    * *Intent:* % ((states.Inliner.simplename,) * 2)) """Dynamically create and register a custom interpreted text r...
  * `run` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* """Include a file as part of the content of this reST file. Depending on the options, the file conte...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 175`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 31`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.42
  * `Betweenness (structural):` 0.000129 | `Closeness (structural):` 0.004219
  * `Imports (Out-Degree: 12):` __future__, docutils, docutils.nodes, docutils.parsers.rst, docutils.parsers.rst.directives.body, docutils.transforms, pathlib, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/test/test_nodes.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.073)
- **Top Global Matches:** file_cluster_15: 7.073, file_cluster_13: 8.391, file_cluster_11: 8.746
- **Magnitude:** 599.56 | **LOC:** 1313 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.726; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.7%), Complexity Load (formerly Cognitive Load) (34.4%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_validate_content` **(I/O & Config Routines)** (Impact: 11.4)
    * *Intent:* """Check, whether an element's children fit into its content model. Return empty lists for valid ele...
  * `test_node_class_names` **(Defensive Guards)** (Impact: 7.6)
  * `test_make_id` **(Compute Cores)** (Impact: 6.2)
  * `test_set_id_custom` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* # Custom prefixes. # Change settings. self.document.settings.id_prefix = 'P-' self.document.settings...
  * `test_set_id_descriptive_auto_id` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* # Use name or tag-name for auto-id. # Change setting. self.document.settings.auto_id_prefix = '%' fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 334
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 254`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`, Test Assertions `test: 355`, Resource Cleanup (close/free/dispose) `cleanup: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.726
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docutils, pathlib, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docutils-0.22.4/docs/user/rst/quickref.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.95)
- **Top Global Matches:** file_cluster_2: 4.95, file_cluster_13: 5.424, file_cluster_17: 6.059
- **Magnitude:** 593.05 | **LOC:** 1360 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 279`, Public / Exported Surface `api: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.726
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docutils-0.22.4/docutils/utils/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.227)
- **Top Global Matches:** file_cluster_5: 7.227, file_cluster_12: 8.587, file_cluster_7: 9.553
- **Magnitude:** 567.56 | **LOC:** 851 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **143** in-repo importer(s); it depends on **15**; blast radius 94.04; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 36.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `system_message` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `extract_name_value` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* """ Return a list of (name, value) from a line of the form "name=value ...". :Exception: `NameValueE...
  * `extract_options` **(Defensive Guards)** (Impact: 14.4)
  * `relative_path` **(Many-Argument Workhorses)** (Impact: 13.0)
    * *Intent:* """ Build and return a path to `target`, relative to `source` (both files). The return value is a `s...
  * `get_stylesheet_list` **(Defensive Guards)** (Impact: 12.0)
    * *Intent:* # Return 'stylesheet' or 'stylesheet_path' arguments as list. # # The original settings arguments ar...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 45`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 94.04
  * `Betweenness (structural):` 0.001797 | `Closeness (structural):` 0.339526
  * `Imports (Out-Degree: 5):` __future__, collections.abc, docutils, docutils.frontend, docutils.nodes, docutils.utils._typing, itertools, os...
  * `Imported By (In-Degree: 143):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/parsers/rst/directives/tables.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.878)
- **Top Global Matches:** file_cluster_12: 6.878, file_cluster_15: 7.852, file_cluster_9: 8.323
- **Magnitude:** 526.72 | **LOC:** 524 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.726; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.1%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_table_from_list` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `run` **(Defensive Guards)** (Impact: 18.9)
  * `check_list_content` **(Defensive Guards)** (Impact: 17.4)
  * `get_csv_data` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* """ Get CSV data from the directive content, from an external file, or from a URL reference. """
  * `check_table_dimensions` **(Many-Argument Workhorses)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 142`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.726
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, csv, docutils, docutils.io, docutils.parsers.rst, docutils.parsers.rst.directives.misc, docutils.utils, urllib.error...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docutils-0.22.4/docutils/parsers/rst/tableparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.129)
- **Top Global Matches:** file_cluster_12: 7.129, file_cluster_7: 8.638, file_cluster_5: 9.988
- **Magnitude:** 521.38 | **LOC:** 544 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 2.659; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 21.9512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_columns` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* """ Check for text in column margins and text overflow in the last column. Raise TableMarkupError if...
  * `scan_left` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* """ Noting column boundaries, look for the bottom-left corner of the cell. It must line up with the ...
  * `structure_from_cells` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* """ From the data collected by `scan_cell()`, convert to the final data structure. """
  * `parse_row` **(Many-Argument Workhorses)** (Impact: 14.7)
    * *Intent:* """ Given the text `lines` of a row, parse it and append to `self.table`. The row is parsed accordin...
  * `parse_table` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* """ Start with a queue of upper-left corners, containing the upper-left corner of the table itself. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 306
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 128`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.659
  * `Betweenness (structural):` 0.000128 | `Closeness (structural):` 0.146119
  * `Imports (Out-Degree: 2):` __future__, docutils, docutils.utils, re, sys
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.047)
- **Top Global Matches:** file_cluster_15: 6.047, file_cluster_12: 6.475, file_cluster_16: 6.963
- **Magnitude:** 498.88 | **LOC:** 856 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **11**; blast radius 14.026; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 92.2078% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `publish_programmatically` **(Many-Argument Workhorses)** (Impact: 35.4)
  * `publish` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `publish_cmdline` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* # TODO: or not to do? cf. https://clig.dev/#help # # Display output on success, but keep it brief. #...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `set_destination` **(Many-Argument Workhorses)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 76`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 37`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.026
  * `Betweenness (structural):` 0.002845 | `Closeness (structural):` 0.092873
  * `Imports (Out-Degree: 9):` __future__, docutils, docutils.frontend, docutils.nodes, docutils.readers, locale, os, pprint...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/test/functional/expected/standalone_rst_html5.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.808)
- **Top Global Matches:** file_cluster_13: 6.808, file_cluster_2: 8.813, file_cluster_11: 9.252
- **Magnitude:** 413.24 | **LOC:** 1939 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.726; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (15.6%), Complexity Load (formerly Cognitive Load) (3.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buttonClick` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 1630`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 609`, Public / Exported Surface `api: 371`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.726
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` minimal.css, plain.css, terms
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docutils-0.22.4/docutils/writers/html5_polyglot/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.332)
- **Top Global Matches:** file_cluster_15: 5.332, file_cluster_12: 6.51, file_cluster_11: 7.99
- **Magnitude:** 399.78 | **LOC:** 399 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **4**; blast radius 1.449; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.0%), Guard Balance (formerly Safety Score) (79.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_inline` **(Defensive Guards)** (Impact: 21.9)
    * *Intent:* # Use `supported_inline_tags` if found in class values
  * `visit_literal` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* # <figcaption> closed in visit_figure() # use HTML5 text-level tags if matching class value found
  * `visit_topic` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* # Use new HTML5 element <aside> or <nav> # Add class value to <body>, if there is a ToC in the docum...
  * `visit_container` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* # If there is exactly one of the "supported block tags" in # the list of class values, use it as tag...
  * `section_title_tags` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* # append self-link
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 101`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.449
  * `Betweenness (structural):` 0.000112 | `Closeness (structural):` 0.014768
  * `Imports (Out-Degree: 4):` __future__, docutils, docutils.writers, pathlib
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `docutils-0.22.4/docutils/io.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.781)
- **Top Global Matches:** file_cluster_12: 6.781, file_cluster_5: 7.795, file_cluster_7: 9.193
- **Magnitude:** 394.62 | **LOC:** 717 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **10**; blast radius 38.075; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.8%), Guard Balance (formerly Safety Score) (60.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.3019% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* # 'wb' for binary (e.g. OpenOffice) files (see also `BinaryFileOutput`). # (Do not use binary mode (...
  * `decode` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* """ Decode `data` if required. Return Unicode `str` instances unchanged (nothing to decode). If `sel...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `write` **(Defensive Guards)** (Impact: 17.8)
    * *Intent:* """Write `data` to a single file, also return it. `data` can be a `str` or `bytes` instance. If writ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 35`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.075
  * `Betweenness (structural):` 0.000109 | `Closeness (structural):` 0.229069
  * `Imports (Out-Degree: 2):` __future__, codecs, docutils, docutils.nodes, locale, os, re, sys...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `docutils-0.22.4/docutils/writers/__init__.py` (PYTHON) | Magnitude: 117.34 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 50), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 25)
- `docutils-0.22.4/test/test_parsers/test_rst/test_character_level_inline_markup.py` (PYTHON) | Magnitude: 37.94 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 19), Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6)
- `docutils-0.22.4/docutils/parsers/rst/directives/parts.py` (PYTHON) | Magnitude: 114.0 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), State Mutation (state_mutation: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 25)
- `docutils-0.22.4/test/test_writers/test_pseudoxml.py` (PYTHON) | Magnitude: 31.24 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `docutils-0.22.4/docutils/utils/smartquotes.py` (PYTHON) | Magnitude: 387.6 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 329), Variable Declarations (core_var_decl: 150), snake_case Names (design_snake_case: 137), State Mutation (state_mutation: 121)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `docutils-0.22.4/test/test_parsers/test_rst/test_directives/test_images.py` (PYTHON) | Magnitude: 44.74 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 10)
- `docutils-0.22.4/test/test_statemachine.py` (PYTHON) | Magnitude: 199.2 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Test Assertions (test: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 59), State Mutation (state_mutation: 45)
- `docutils-0.22.4/test/test_parsers/test_rst/test_targets.py` (PYTHON) | Magnitude: 29.06 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 10), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `docutils-0.22.4/test/test_writers/test_html4css1.py` (PYTHON) | Magnitude: 51.1 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 15)
- `docutils-0.22.4/test/test_writers/test_html5_polyglot.py` (PYTHON) | Magnitude: 75.82 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Variable Declarations (core_var_decl: 30), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `docutils-0.22.4/test/test_parsers/test_rst/test_section_headers.py` (PYTHON) | Magnitude: 29.58 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 10), Imports & Includes (import: 6)
- `docutils-0.22.4/test/test_parsers/test_recommonmark/test_inline_markup.py` (PYTHON) | Magnitude: 35.52 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 12), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `docutils-0.22.4/docutils/transforms/__init__.py` (PYTHON) | Magnitude: 111.9 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), State Mutation (state_mutation: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Documentation Blocks (doc: 22)
- `docutils-0.22.4/docutils/utils/_typing.py` (PYTHON) | Magnitude: 16.28 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 19), Imports & Includes (import: 8), Branches & Conditionals (branch: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `docutils-0.22.4/docutils/nodes.py` -> **Severity: 0.901** (Bridge: 0.009 * Flux: 99.9993%)
- `docutils-0.22.4/docutils/parsers/rst/states.py` -> **Severity: 0.738** (Bridge: 0.0087 * Flux: 85.0%)
- `docutils-0.22.4/docutils/parsers/rst/__init__.py` -> **Severity: 0.451** (Bridge: 0.0045 * Flux: 99.9986%)
- `docutils-0.22.4/docutils/core.py` -> **Severity: 0.284** (Bridge: 0.0028 * Flux: 99.9966%)
- `docutils-0.22.4/docutils/utils/__init__.py` -> **Severity: 0.18** (Bridge: 0.0018 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docutils-0.22.4/docutils/utils/__init__.py` -> **Severity: 26.864** (Embedded: 0.3395 * Error Risk: 79.123%)
- `docutils-0.22.4/docutils/nodes.py` -> **Severity: 23.47** (Embedded: 0.3474 * Error Risk: 67.5609%)
- `docutils-0.22.4/docutils/frontend.py` -> **Severity: 21.24** (Embedded: 0.3132 * Error Risk: 67.8207%)
- `docutils-0.22.4/docutils/transforms/__init__.py` -> **Severity: 18.968** (Embedded: 0.2368 * Error Risk: 80.0911%)
- `docutils-0.22.4/docutils/parsers/rst/states.py` -> **Severity: 17.385** (Embedded: 0.2073 * Error Risk: 83.8484%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docutils-0.22.4/docutils/nodes.py` -> **Severity: 7718.437** (Blast Radius: 118.828 * Doc Risk: 64.9547%)
- `docutils-0.22.4/docutils/__init__.py` -> **Severity: 5430.16** (Blast Radius: 68.782 * Doc Risk: 78.9474%)
- `docutils-0.22.4/docutils/frontend.py` -> **Severity: 4717.778** (Blast Radius: 64.027 * Doc Risk: 73.6842%)
- `docutils-0.22.4/docutils/utils/_typing.py` -> **Severity: 4522.7** (Blast Radius: 45.227 * Doc Risk: 100.0%)
- `docutils-0.22.4/docutils/utils/__init__.py` -> **Severity: 3419.633** (Blast Radius: 94.04 * Doc Risk: 36.3636%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 363 literal sites + 3 sites through wrappers = 366

- `print_mismatch` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `docutils-0.22.4/test/test_CLI.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10827 call pairs -- scoped 43.7%, unique 0.0%, ambiguous 18.5%, external 37.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 10511 | 43.6% | 0.0% | 19.1% | 37.3% |
| javascript | 288 | 49.0% | 0.0% | 0.0% | 51.0% |
| shell | 27 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 231 source files by call graph, 0 headers by include count, 244 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `docutils-0.22.4/docutils/nodes.py` | 151 (+39 possible) | 351 | 383 |
| `docutils-0.22.4/docutils/frontend.py` | 128 (+9 possible) | 140 | 141 |
| `docutils-0.22.4/docutils/core.py` | 43 | 80 | 120 |
| `docutils-0.22.4/docutils/statemachine.py` | 31 (+3 possible) | 149 | 116 |
| `docutils-0.22.4/docutils/utils/__init__.py` | 26 (+116 possible) | 54 | 53 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pygments | 6 | 10 | 0 |
| PYGMENTS_2_14_PLUS | 2 | 2 | 0 |
| Image | 1 | 1 | 0 |
| PIL | 1 | 1 | 0 |
| def_ws | 1 | 1 | 0 |
| recommonmark | 1 | 2 | 0 |
| sphinx | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |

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
