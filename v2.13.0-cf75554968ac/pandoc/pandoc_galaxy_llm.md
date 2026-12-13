# ARCHITECTURAL_BRIEF: pandoc
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jgm/pandoc.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1739 analyzed artifact(s), 106617 LOC.
- **Load-bearing artifact:** `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/Text.hs` -- 292 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `test/test-pandoc.hs` -- pulls in 55 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/Text/Pandoc/Writers/HTML.hs` at magnitude 883.58 (structural weight, not risk).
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
| Total Artifacts | 2771 |
| Analyzed Artifacts (Scanned) | 1739 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1032 |
| Total LOC | 106617 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 62.8% |
| Dominant Lang | HASKELL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3143 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2258 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.134 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 1125 | 0 | 64.7% |
| HASKELL | 363 | 97370 | 20.9% |
| YAML | 130 | 2850 | 7.5% |
| LUA | 46 | 3194 | 2.6% |
| XML | 23 | 0 | 1.3% |
| PLAINTEXT | 17 | 0 | 1.0% |
| HTML | 11 | 1834 | 0.6% |
| SHELL | 9 | 288 | 0.5% |
| MAKEFILE | 3 | 314 | 0.2% |
| NIX | 3 | 74 | 0.2% |
| PERL | 3 | 161 | 0.2% |
| CSV | 2 | 6 | 0.1% |
| CSS | 1 | 200 | 0.1% |
| M4 | 1 | 29 | 0.1% |
| RUBY | 1 | 3 | 0.1% |
| PYTHON | 1 | 294 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1739 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 77%, State Mutators Files 6%, Large Core Modules (3) 6%, Declarative / Non-Code 4%, Large Core Modules (2) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 597 | 34.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1142 | 65.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1032*

**Composition by Extension & Reason:**
- `.native`: 254x Excluded (Unsupported Extension: '.native')
- `.docx`: 128x Excluded (Explicitly Denied Extension: '.docx')
- `.pptx`: 107x Excluded (Explicitly Denied Extension: '.pptx')
- `.odt`: 52x Excluded (Explicitly Denied Extension: '.odt')
- `no_extension`: 26x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (Unsupported Extension: '.jats_archiving'), 5x Unsupported Format (.undeterminable)
- `.strings`: 48x Excluded (Unsupported Extension: '.strings')
- `.xml`: 33x Excluded (Saturation: Line 2 exceeds 500 chars), 1x Excluded (Static Asset Blob without Intent: 1134 LOC), 1x Excluded (Static Asset Blob without Intent: 1461 LOC)
- `.csl`: 27x Excluded (Unsupported Extension: '.csl'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rels`: 22x Excluded (Unsupported Extension: '.rels')
- `.json`: 18x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.latex`: 17x Excluded (Unsupported Extension: '.latex')
- `.rtf`: 15x Excluded (Unsupported Extension: '.rtf')
- `.fb2`: 14x Excluded (Unsupported Extension: '.fb2')
- `.yaml`: 8x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.epub`: 10x Excluded (Unsupported Extension: '.epub')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 73.7 | 4.2 | 2.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 3.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.7 | 6.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 48.8 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 57.3 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.1 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 96.4 | 3.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.4 | 33.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 198 | 53 | 0 | `src/Text/Pandoc/ImageSize.hs` |
| cleanup | 77 | 22 | 0 | `src/Text/Pandoc/Readers/Pod.hs` |
| guards | 3157 | 358 | 3 | `src/Text/Pandoc/Readers/Markdown.hs` |
| danger | 404 | 96 | 0 | `pandoc-lua-engine/test/Tests/Lua/Writer.hs` |
| concurrency | 32 | 8 | 0 | `src/Text/Pandoc/Process.hs` |
| connectivity | 1094 | 385 | 1 | `Makefile` |
| io | 354 | 60 | 0 | `test/html-reader.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 32 | 11 | 0 | `Makefile` |
| time | 24 | 11 | 0 | `src/Text/Pandoc/Class/PandocMonad.hs` |
| serialization | 72 | 29 | 0 | `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/JSON.hs` |
| regex | 73 | 20 | 0 | `macos/uninstall-pandoc.pl` |
| events | 126 | 23 | 0 | `src/Text/Pandoc/Parsing/General.hs` |
| tests | 1051 | 80 | 0 | `pandoc-lua-engine/test/lua/module/pandoc.lua` |
| docs | 2664 | 258 | 3 | `src/Text/Pandoc/Extensions.hs` |
| debt | 342 | 110 | 0 | `Makefile` |
| mutation | 20211 | 426 | 27 | `src/Text/Pandoc/Writers/Powerpoint/Output.hs` |
| dead_code | 145 | 56 | 0 | `pandoc-lua-engine/test/sample.lua` |
| credential | 6 | 3 | 0 | `test/Tests/Readers/JATS.hs` |
| threat | 18 | 5 | 0 | `data/translations/fa.yaml` |
| ml_ai | 48 | 14 | 0 | `src/Text/Pandoc/PDF.hs` |
| ui | 52 | 8 | 0 | `test/html-reader.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/html-reader.html` (Hits: 66)
- `src/Text/Pandoc/UTF8.hs` (Hits: 44)
- `linux/make_artifacts.sh` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Text.hs** (`pandoc-lua-engine/src/Text/Pandoc/Lua/Module/Text.hs`) — 292 inbound connections
2. **PandocMonad.hs** (`src/Text/Pandoc/Class/PandocMonad.hs`) — 138 inbound connections
3. **Options.hs** (`src/Text/Pandoc/Options.hs`) — 138 inbound connections
4. **Shared.hs** (`src/Text/Pandoc/Shared.hs`) — 130 inbound connections
5. **List.hs** (`test/Tests/Readers/Org/Block/List.hs`) — 119 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test-pandoc.hs** (`test/test-pandoc.hs`) — 55 outbound dependencies
2. **Readers.hs** (`src/Text/Pandoc/Readers.hs`) — 53 outbound dependencies
3. **Writers.hs** (`src/Text/Pandoc/Writers.hs`) — 52 outbound dependencies
4. **HTML.hs** (`src/Text/Pandoc/Writers/HTML.hs`) — 49 outbound dependencies
5. **Output.hs** (`src/Text/Pandoc/Writers/Powerpoint/Output.hs`) — 43 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `blockToMarkdown'` **(Compute Cores)** (@ `src/Text/Pandoc/Writers/Markdown.hs`) -> Impact: **297.0** | LOC: 398
- `inlineToMarkdown` **(Many-Argument Workhorses)** (@ `src/Text/Pandoc/Writers/Markdown/Inline.hs`) -> Impact: **289.8** | LOC: 393
  * *Intent:* -- | Convert Pandoc inline element to markdown.
- `obfuscateLink` **(Many-Argument Workhorses)** (@ `src/Text/Pandoc/Writers/HTML.hs`) -> Impact: **171.2** | LOC: 249
  * *Intent:* -- | Obfuscate a "mailto:" link.
- `blockToLaTeX` **(Compute Cores)** (@ `src/Text/Pandoc/Writers/LaTeX.hs`) -> Impact: **165.6** | LOC: 342
  * *Intent:* -- | Convert Pandoc block element to LaTeX.
- `inlineToHtml` **(Many-Argument Workhorses)** (@ `src/Text/Pandoc/Writers/HTML.hs`) -> Impact: **145.1** | LOC: 269
  * *Intent:* -- | Convert Pandoc inline element to HTML.
- `inlineToLaTeX` **(Compute Cores)** (@ `src/Text/Pandoc/Writers/LaTeX.hs`) -> Impact: **141.5** | LOC: 341
  * *Intent:* -- | Convert inline element to LaTeX
- `isCJK` **(Compute Cores)** (@ `src/Text/Pandoc/Char.hs`) -> Impact: **137.6** | LOC: 36
  * *Intent:* -- | Returns True if character is CJK. Matches anything in: -- -- * CJK Unified Ideographs Basic Block: U+4E00 - U+9FFF -- * CJK Unified Ideographs Ex...
- `blockToAsciiDoc` **(Compute Cores)** (@ `src/Text/Pandoc/Writers/AsciiDoc.hs`) -> Impact: **134.1** | LOC: 257
  * *Intent:* -- | Convert Pandoc block element to asciidoc.
- `convertWithOpts'` **(Many-Argument Workhorses)** (@ `src/Text/Pandoc/App.hs`) -> Impact: **133.2** | LOC: 205
- `escapeText` **(Compute Cores)** (@ `src/Text/Pandoc/Writers/RST.hs`) -> Impact: **117.2** | LOC: 57
  * *Intent:* -- | Escape special characters for RST.

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/Text/Pandoc/Writers` | 49 | 11667.86 | 8.38% | 6.08% |
| `src/Text/Pandoc/Readers` | 43 | 5402.32 | 6.59% | 8.76% |
| `src/Text/Pandoc` | 42 | 3294.18 | 5.46% | 8.35% |
| `test/command` | 1080 | 1669.0 | 0.0% | 0.0% |
| `data/translations` | 107 | 1645.48 | 0.0% | 0.0% |
| `src/Text/Pandoc/Readers/Org` | 9 | 1167.47 | 3.94% | 9.65% |
| `src/Text/Pandoc/Writers/Powerpoint` | 2 | 1145.6 | 8.67% | 9.14% |
| `pandoc-lua-engine/src/Text/Pandoc/Lua/Marshal` | 12 | 1039.18 | 2.47% | 0.0% |
| `__monolith__` | 15 | 1011.48 | 0.42% | 1.3% |
| `src/Text/Pandoc/Readers/LaTeX` | 8 | 823.84 | 6.92% | 2.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Text/Pandoc/Chunks.hs` -> **99.6345%** Exposure
- `man/manfilter.lua` -> **99.593%** Exposure
- `xml-light/Text/Pandoc/XML/Light.hs` -> **98.7249%** Exposure
- `src/Text/Pandoc/Sources.hs` -> **98.1139%** Exposure
- `.github/workflows/nightly.yml` -> **95.7628%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `tools/moduledeps.lua` -> **100.0%** Exposure
- `tools/parseTimings.pl` -> **100.0%** Exposure
- `tools/update-translations.py` -> **100.0%** Exposure
- `tools/validate-docx.sh` -> **99.9999%** Exposure
- `tools/diff-zip.sh` -> **99.997%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pandoc-lua-engine/test/sample.lua` -> **39** Orphaned Functions | **2** Duplicates
- `src/Text/Pandoc/Chunks.hs` -> **0** Orphaned Functions | **12** Duplicates
- `src/Text/Pandoc/Writers/HTML.hs` -> **10** Orphaned Functions | **0** Duplicates
- `src/Text/Pandoc/XML.hs` -> **7** Orphaned Functions | **0** Duplicates
- `src/Text/Pandoc/Readers/Pod.hs` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4971` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/Text/Pandoc/Writers/HTML.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.754)
- **Top Global Matches:** file_cluster_4: 6.754, file_cluster_15: 8.211, file_cluster_12: 9.456
- **Magnitude:** 883.58 | **LOC:** 1825 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **49**; blast radius 0.686; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.9%), Mutation Surface (formerly State Flux) (21.3%)
- **Documentation Coverage:** 64.8936% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obfuscateLink` **(Many-Argument Workhorses)** (Impact: 171.2)
    * *Intent:* -- | Obfuscate a "mailto:" link.
  * `inlineToHtml` **(Many-Argument Workhorses)** (Impact: 145.1)
    * *Intent:* -- | Convert Pandoc inline element to HTML.
  * `pandocToHtml` **(Many-Argument Workhorses)** (Impact: 58.5)
    * *Intent:* -- result is (title, authors, date, toc, body, new variables)
  * `footnoteSection` **(Many-Argument Workhorses)** (Impact: 38.7)
    * *Intent:* -- | Convert list of Note blocks to a footnote <div>. -- Assumes notes are sorted.
  * `blockListToNote` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 406`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 45`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.686
  * `Betweenness (structural):` 0.000406 | `Closeness (structural):` 0.060365
  * `Imports (Out-Degree: 29):` Control.Monad, Control.Monad.Except, Control.Monad.State.Strict, Control.Monad.Trans, Data.Char, Data.Containers.ListUtils, Data.List, Data.List.NonEmpty...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Powerpoint/Output.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_15: 7.309, file_cluster_0: 7.667, file_cluster_10: 8.832
- **Magnitude:** 818.86 | **LOC:** 2870 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **43**; blast radius 2.194; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.0%), Mutation Surface (formerly State Flux) (9.4%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `metadataToElement` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `graphicToElement` **(Compute Cores)** (Impact: 32.3)
  * `makePicElements` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `presentationToPresentationElement` **(Compute Cores)** (Impact: 23.7)
  * `getContentType` **(Compute Cores)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 426`, Calls & Signatures With Arguments `args: 288`, Function Declarations `func_start: 219`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* State Mutation `state_mutation: 4`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.194
  * `Betweenness (structural):` 0.001944 | `Closeness (structural):` 0.077155
  * `Imports (Out-Degree: 26):` Codec.Archive.Zip, Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.Reader, Control.Monad.State, Data.Bifunctor, Data.ByteString.Lazy...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/LaTeX.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_4: 6.815, file_cluster_15: 9.997, file_cluster_10: 10.793
- **Magnitude:** 770.96 | **LOC:** 1512 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **36**; blast radius 0.565; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.9%), Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (26.2%)
- **Documentation Coverage:** 79.661% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToLaTeX` **(Compute Cores)** (Impact: 165.6)
    * *Intent:* -- | Convert Pandoc block element to LaTeX.
  * `inlineToLaTeX` **(Compute Cores)** (Impact: 141.5)
    * *Intent:* -- | Convert inline element to LaTeX
  * `pandocToLaTeX` **(Many-Argument Workhorses)** (Impact: 81.8)
  * `sectionHeader` **(Many-Argument Workhorses)** (Impact: 61.7)
    * *Intent:* -- | Craft the section header, inserting the section reference, if supplied.
  * `listItemToLaTeX` **(Compute Cores)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 106`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.565
  * `Betweenness (structural):` 0.000413 | `Closeness (structural):` 0.058628
  * `Imports (Out-Degree: 30):` Control.Applicative, Control.Monad, Control.Monad.State.Strict, Crypto.Hash, Data.Attoparsec.Text, Data.Char, Data.Containers.ListUtils, Data.List...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/RST.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_4: 6.059, file_cluster_15: 10.4, file_cluster_12: 11.195
- **Magnitude:** 743.3 | **LOC:** 991 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.37; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Mutation Surface (formerly State Flux) (21.9%), Complexity Load (formerly Cognitive Load) (16.9%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `escapeText` **(Compute Cores)** (Impact: 117.2)
    * *Intent:* -- | Escape special characters for RST.
  * `blockToRST` **(Compute Cores)** (Impact: 89.9)
    * *Intent:* -- | Convert Pandoc block element to RST.
  * `inlineToRST` **(Compute Cores)** (Impact: 46.9)
    * *Intent:* -- | Convert Pandoc inline element to RST.
  * `escapeString'` **(Compute Cores)** (Impact: 38.0)
  * `simpleTable` **(Many-Argument Workhorses)** (Impact: 35.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.37
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.047119
  * `Imports (Out-Degree: 18):` Control.Monad, Control.Monad.State.Strict, Data.Char, Data.List, Data.List.NonEmpty, Data.Maybe, Data.Text, Safe...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Markdown.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.817)
- **Top Global Matches:** file_cluster_4: 7.817, file_cluster_15: 8.39, file_cluster_16: 9.827
- **Magnitude:** 669.06 | **LOC:** 969 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **27**; blast radius 0.692; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%), Complexity Load (formerly Cognitive Load) (17.3%)
- **Documentation Coverage:** 64.4068% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToMarkdown'` **(Compute Cores)** (Impact: 297.0)
  * `pandocToMarkdown` **(Defensive Guards)** (Impact: 37.4)
    * *Intent:* -- | Return markdown representation of document.
  * `blockListToMarkdown` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* -- | Convert list of Pandoc block elements to markdown.
  * `definitionListItemToMarkdown` **(Compute Cores)** (Impact: 22.4)
    * *Intent:* -- | Convert definition list item (label, list of blocks) to markdown.
  * `valToYaml` **(Compute Cores)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.692
  * `Betweenness (structural):` 0.000571 | `Closeness (structural):` 0.047591
  * `Imports (Out-Degree: 23):` Control.Monad, Control.Monad.Reader, Control.Monad.State.Strict, Data.Char, Data.Default, Data.List, Data.List.NonEmpty, Data.Map...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `changelog.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 587.04 | **LOC:** 29352 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.289; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` foo, url, README.html, Simplify, image.jpg, link, me@bar.baz, pandoc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Text/Pandoc/Writers/EPUB.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.458)
- **Top Global Matches:** file_cluster_15: 6.458, file_cluster_10: 8.048, file_cluster_11: 8.475
- **Magnitude:** 579.0 | **LOC:** 1568 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **41**; blast radius 0.543; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.5%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 92.0455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pandocToEPUB` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `metadataElement` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `createNavEntry` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `addMetadataFromXML` **(Compute Cores)** (Impact: 39.1)
  * `getEPUBMetadata` **(Defensive Guards)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.543
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.051289
  * `Imports (Out-Degree: 27):` Codec.Archive.Zip, Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.State.Strict, Data.ByteString.Lazy, Data.ByteString.Lazy.Char8, Data.Char...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Markdown/Inline.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.187)
- **Top Global Matches:** file_cluster_4: 6.187, file_cluster_15: 10.034, file_cluster_16: 11.028
- **Magnitude:** 567.48 | **LOC:** 738 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 0.314; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (27.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.9%)
- **Documentation Coverage:** 75.7576% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inlineToMarkdown` **(Many-Argument Workhorses)** (Impact: 289.8)
    * *Intent:* -- | Convert Pandoc inline element to markdown.
  * `escapeText` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* -- | Escape special characters for Markdown.
  * `getReference` **(Defensive Guards)** (Impact: 26.4)
    * *Intent:* -- | Get reference for target; if none exists, create unique one and return. -- Prefer label if poss...
  * `avoidBadWraps` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* -- Remove breaking spaces that might cause bad wraps.
  * `go` **(Compute Cores)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 61`
* *Risk/State:* State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.314
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.038619
  * `Imports (Out-Degree: 24):` Control.Monad, Control.Monad.Reader, Control.Monad.State.Strict, Data.Char, Data.Coerce, Data.List, Data.List.NonEmpty, Data.Map...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/AsciiDoc.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.78)
- **Top Global Matches:** file_cluster_12: 7.78, file_cluster_4: 8.091, file_cluster_15: 8.156
- **Magnitude:** 565.8 | **LOC:** 913 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **24**; blast radius 1.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.8%), Mutation Surface (formerly State Flux) (42.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.1%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToAsciiDoc` **(Compute Cores)** (Impact: 134.1)
    * *Intent:* -- | Convert Pandoc block element to asciidoc.
  * `inlineToAsciiDoc` **(Compute Cores)** (Impact: 72.7)
    * *Intent:* -- | Convert Pandoc inline element to asciidoc.
  * `imageArguments` **(Many-Argument Workhorses)** (Impact: 23.2)
    * *Intent:* -- | Provides the arguments for both `image:` and `image::` -- e.g.: sunset.jpg[Sunset,300,200]
  * `escapeString` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* -- | Escape special characters for AsciiDoc.
  * `inlineListToAsciiDoc` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* -- | Convert list of Pandoc inline elements to asciidoc.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.144
  * `Betweenness (structural):` 0.000182 | `Closeness (structural):` 0.069552
  * `Imports (Out-Degree: 21):` Control.Monad, Control.Monad.State.Strict, Data.Char, Data.List, Data.List.NonEmpty, Data.Map, Data.Maybe, Data.Set...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/Docx/Parse.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.98)
- **Top Global Matches:** file_cluster_15: 6.98, file_cluster_10: 7.963, file_cluster_16: 8.899
- **Magnitude:** 563.0 | **LOC:** 1500 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **23**; blast radius 3.113; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.1%), Guard Balance (formerly Safety Score) (47.5%), Connectivity (formerly Api Exposure) (32.5%)
- **Documentation Coverage:** 97.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elemToParPart'` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `elemToBodyPart` **(Defensive Guards)** (Impact: 32.5)
  * `elemToRunElem` **(Defensive Guards)** (Impact: 23.4)
  * `elemToParagraphStyle` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `unwrapElement` **(Compute Cores)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.113
  * `Betweenness (structural):` 0.0012 | `Closeness (structural):` 0.068156
  * `Imports (Out-Degree: 19):` Codec.Archive.Zip, Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.Reader, Control.Monad.State.Strict, Data.Bits, Data.ByteString.Lazy...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Citeproc/BibTeX.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.827)
- **Top Global Matches:** file_cluster_15: 6.827, file_cluster_4: 8.73, file_cluster_10: 8.76
- **Magnitude:** 548.74 | **LOC:** 1374 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **30**; blast radius 0.57; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.9%), Connectivity (formerly Api Exposure) (28.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `itemToReference` **(Many-Argument Workhorses)** (Impact: 96.0)
  * `writeBibtexString` **(Many-Argument Workhorses)** (Impact: 91.6)
    * *Intent:* -- | Write BibTeX or BibLaTeX given given a 'Reference'.
  * `transformKey` **(Many-Argument Workhorses)** (Impact: 30.4)
    * *Intent:* -- transformKey source target key -- derived from Appendix C of bibtex manual
  * `getContentsFor` **(Compute Cores)** (Impact: 16.3)
  * `getXrefFields` **(Many-Argument Workhorses)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.57
  * `Betweenness (structural):` 0.000399 | `Closeness (structural):` 0.055051
  * `Imports (Out-Degree: 24):` Citeproc.Pandoc, Citeproc.Types, Control.Applicative, Control.Monad, Control.Monad.RWS, Data.Char, Data.Default, Data.List...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/Org/BlockStarts.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.136)
- **Top Global Matches:** file_cluster_0: 5.136, file_cluster_13: 7.906, file_cluster_2: 7.984
- **Magnitude:** 533.21 | **LOC:** 160 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 0.376; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (9.0%), Complexity Load (formerly Cognitive Load) (5.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.376
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.044446
  * `Imports (Out-Degree: 6):` Control.Monad, Data.Functor, Data.Text, Text.Pandoc.Definition, Text.Pandoc.Extensions, Text.Pandoc.Parsing, Text.Pandoc.Readers.LaTeX.Math, Text.Pandoc.Readers.Org.Parsing...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/OpenDocument.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.556)
- **Top Global Matches:** file_cluster_15: 7.556, file_cluster_0: 7.744, file_cluster_10: 8.624
- **Magnitude:** 504.86 | **LOC:** 955 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **28**; blast radius 2.56; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (26.0%), Complexity Load (formerly Cognitive Load) (13.1%)
- **Documentation Coverage:** 92.1569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToOpenDocument` **(Compute Cores)** (Impact: 47.3)
    * *Intent:* -- | Convert a Pandoc block element to OpenDocument.
  * `mkLink` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `inlineToOpenDocument` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* -- | Convert an inline element to OpenDocument.
  * `paraStyle` **(Compute Cores)** (Impact: 15.4)
  * `figure` **(Compute Cores)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.56
  * `Betweenness (structural):` 0.000903 | `Closeness (structural):` 0.080102
  * `Imports (Out-Degree: 17):` Control.Arrow, Control.Monad, Control.Monad.State.Strict, Data.Char, Data.Foldable, Data.List, Data.Map, Data.Ord...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Shared.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.988)
- **Top Global Matches:** file_cluster_15: 5.988, file_cluster_11: 7.773, file_cluster_10: 7.852
- **Magnitude:** 474.86 | **LOC:** 929 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **28**; blast radius 19.783; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.0%), Debt Markers (formerly Tech Debt) (22.2%)
- **Documentation Coverage:** 47.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitSentences` **(Compute Cores)** (Impact: 24.0)
  * `isSentenceEnding` **(Compute Cores)** (Impact: 20.4)
  * `rowAndBottom` **(Compute Cores)** (Impact: 18.9)
  * `gridRows` **(Compute Cores)** (Impact: 17.6)
  * `fixDisplayMath` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* -- | Put display math in its own block (for ODT/DOCX).
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.783
  * `Betweenness (structural):` 0.003401 | `Closeness (structural):` 0.101266
  * `Imports (Out-Degree: 22):` Control.Monad, Data.Aeson, Data.ByteString.Lazy, Data.Char, Data.Either, Data.List, Data.List.NonEmpty, Data.Map...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Muse.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.434)
- **Top Global Matches:** file_cluster_4: 8.434, file_cluster_12: 10.489, file_cluster_5: 12.263
- **Magnitude:** 452.26 | **LOC:** 733 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **22**; blast radius 0.448; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (60.9%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (15.1%)
- **Documentation Coverage:** 66.0377% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inlineToMuse` **(Compute Cores)** (Impact: 88.4)
    * *Intent:* -- | Convert Pandoc inline element to Muse.
  * `blockToMuse` **(Callbacks & Closures)** (Impact: 30.3)
    * *Intent:* -- | Convert Pandoc block element to Muse.
  * `fixOrEscape` **(Compute Cores)** (Impact: 28.7)
  * `fixOrEscapeStr` **(Compute Cores)** (Impact: 28.4)
  * `containsNotes` **(Compute Cores)** (Impact: 24.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.448
  * `Betweenness (structural):` 0.000156 | `Closeness (structural):` 0.049611
  * `Imports (Out-Degree: 19):` Control.Monad, Control.Monad.Except, Control.Monad.Reader, Control.Monad.State.Strict, Data.Char, Data.Default, Data.List, Data.List.NonEmpty...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/RST.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.229)
- **Top Global Matches:** file_cluster_0: 7.229, file_cluster_15: 8.12, file_cluster_12: 8.96
- **Magnitude:** 447.26 | **LOC:** 1877 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **26**; blast radius 0.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (43.1%), Debt Markers (formerly Tech Debt) (25.9%), Complexity Load (formerly Cognitive Load) (7.7%)
- **Documentation Coverage:** 91.2088% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `csvTableDirective` **(Defensive Guards)** (Impact: 33.5)
  * `resolveReferences` **(Defensive Guards)** (Impact: 22.6)
  * `addNewRole` **(Compute Cores)** (Impact: 18.4)
    * *Intent:* -- TODO: -- - Only supports :format: fields with a single format for :raw: roles, -- change Text.Pan...
  * `unicodeTransform` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* -- Can contain character codes as decimal numbers or -- hexadecimal numbers, prefixed by 0x, x, \x, ...
  * `listTableDirective` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* -- TODO: :stub-columns:. -- Only the first row becomes the header even if header-rows: > 1, -- since...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.691
  * `Betweenness (structural):` 0.000416 | `Closeness (structural):` 0.061564
  * `Imports (Out-Degree: 31):` Control.Arrow, Control.Monad, Control.Monad.Except, Control.Monad.Identity, Data.Char, Data.List, Data.Map, Data.Maybe...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/LaTeX/Parsing.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.043)
- **Top Global Matches:** file_cluster_0: 8.043, file_cluster_12: 8.213, file_cluster_5: 9.176
- **Magnitude:** 436.96 | **LOC:** 1183 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **22**; blast radius 1.018; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.8%), Guard Balance (formerly Safety Score) (47.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.0%)
- **Documentation Coverage:** 99.2366% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `totoks` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `tokenize` **(Compute Cores)** (Impact: 53.7)
  * `doMacros'` **(Defensive Guards)** (Impact: 23.5)
  * `rawLaTeXParser` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `handleMacros` **(Many-Argument Workhorses)** (Impact: 15.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.018
  * `Betweenness (structural):` 0.000282 | `Closeness (structural):` 0.059212
  * `Imports (Out-Degree: 17):` Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.Trans, Data.Char, Data.Default, Data.IntMap, Data.List...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Shared.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_15: 6.649, file_cluster_12: 7.562, file_cluster_10: 8.004
- **Magnitude:** 427.98 | **LOC:** 853 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **130** in-repo importer(s); it depends on **29**; blast radius 20.697; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.8%), Mutation Surface (formerly State Flux) (8.8%)
- **Documentation Coverage:** 36.1842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeSectionsWithOffsets` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* -- | Like 'makeSections', but with a parameter for number offsets -- (a list of 'Int's, the first of...
  * `textToIdentifier` **(Compute Cores)** (Impact: 30.6)
    * *Intent:* -- | Convert string to plain text identifier.
  * `toRomanNumeral` **(Compute Cores)** (Impact: 24.9)
    * *Intent:* -- | Convert number < 4000 to uppercase roman numeral.
  * `go` **(Compute Cores)** (Impact: 19.5)
  * `isAllowedPunct` **(Compute Cores)** (Impact: 10.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 168`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 55`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.697
  * `Betweenness (structural):` 0.002571 | `Closeness (structural):` 0.111567
  * `Imports (Out-Degree: 12):` Codec.Archive.Zip, Commonmark, Commonmark.Pandoc, Control.Exception, Control.Monad, Control.Monad.State.Strict, Data.ByteString.Lazy, Data.Char...
  * `Imported By (In-Degree: 130):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Docx/OpenXML.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.511)
- **Top Global Matches:** file_cluster_4: 8.511, file_cluster_15: 8.746, file_cluster_0: 8.834
- **Magnitude:** 414.82 | **LOC:** 1141 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **42**; blast radius 0.316; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Mutation Surface (formerly State Flux) (37.3%), Complexity Load (formerly Cognitive Load) (14.6%)
- **Documentation Coverage:** 77.0833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToOpenXML'` **(Many-Argument Workhorses)** (Impact: 89.6)
  * `inlineToOpenXML'` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `writeOpenXML` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* -- | Convert Pandoc document to rendered document contents plus two lists of -- OpenXML elements (fo...
  * `breakIntoChunks` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* -- For motivation see #9817.
  * `listItemToOpenXML` **(Callbacks & Closures)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 59`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.316
  * `Betweenness (structural):` 0.00025 | `Closeness (structural):` 0.038329
  * `Imports (Out-Degree: 31):` Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.Reader, Control.Monad.State, Crypto.Hash, Data.ByteString.Lazy, Data.Char...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/DocBook.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.929)
- **Top Global Matches:** file_cluster_15: 7.929, file_cluster_10: 8.897, file_cluster_4: 8.913
- **Magnitude:** 399.32 | **LOC:** 1503 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.317; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.5%), Mutation Surface (formerly State Flux) (18.1%)
- **Documentation Coverage:** 93.5484% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseBlock` **(Defensive Guards)** (Impact: 84.2)
  * `parseInline` **(Compute Cores)** (Impact: 52.5)
  * `getMediaobject` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* -- function that is used by both mediaobject (in parseBlock) -- and inlinemediaobject (in parseInlin...
  * `addMetadataFromElement` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* --
  * `sectWith` **(Defensive Guards)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.317
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.050064
  * `Imports (Out-Degree: 25):` Control.Applicative, Control.Monad, Control.Monad.Except, Control.Monad.State.Strict, Data.ByteString, Data.Char, Data.Default, Data.Either...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/JATS.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.518)
- **Top Global Matches:** file_cluster_15: 8.518, file_cluster_0: 8.628, file_cluster_10: 9.569
- **Magnitude:** 397.8 | **LOC:** 785 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **24**; blast radius 0.403; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (45.7%), Mutation Surface (formerly State Flux) (22.3%), Complexity Load (formerly Cognitive Load) (14.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseBlock` **(Defensive Guards)** (Impact: 79.4)
  * `wrapWithHeader` **(Defensive Guards)** (Impact: 30.8)
  * `parseInline` **(Compute Cores)** (Impact: 23.7)
  * `isBlockElement` **(Compute Cores)** (Impact: 16.9)
  * `parseRef` **(Defensive Guards)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.403
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.050382
  * `Imports (Out-Degree: 28):` Control.Monad, Control.Monad.Except, Control.Monad.State.Strict, Data.Char, Data.Default, Data.Generics, Data.List, Data.Map...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Readers/Docx.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.776)
- **Top Global Matches:** file_cluster_4: 8.776, file_cluster_15: 8.787, file_cluster_0: 8.949
- **Magnitude:** 385.62 | **LOC:** 920 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **34**; blast radius 0.419; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (35.4%), Complexity Load (formerly Cognitive Load) (16.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyPartToBlocks` **(Compute Cores)** (Impact: 47.9)
  * `parPartToInlines'` **(Compute Cores)** (Impact: 35.1)
  * `runStyleToTransform` **(Compute Cores)** (Impact: 26.0)
  * `go` **(Compute Cores)** (Impact: 21.2)
  * `parStyleToTransform` **(Compute Cores)** (Impact: 16.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.419
  * `Betweenness (structural):` 0.000409 | `Closeness (structural):` 0.055696
  * `Imports (Out-Degree: 29):` Citeproc, Codec.Archive.Zip, Control.Monad, Control.Monad.Except, Control.Monad.Reader, Control.Monad.State.Strict, Data.Aeson, Data.Bifunctor...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Text/Pandoc/Writers/Typst.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.554)
- **Top Global Matches:** file_cluster_4: 6.554, file_cluster_15: 8.463, file_cluster_11: 9.892
- **Magnitude:** 362.24 | **LOC:** 726 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 0.339; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.7%), Complexity Load (formerly Cognitive Load) (13.4%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToTypst` **(Compute Cores)** (Impact: 59.1)
  * `inlineToTypst` **(Compute Cores)** (Impact: 43.5)
  * `escapeTypst` **(Compute Cores)** (Impact: 40.5)
  * `pandocToTypst` **(Compute Cores)** (Impact: 27.3)
  * `mkImage` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* -- see #9104; need box or image is treated as block-level
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.048268
  * `Imports (Out-Degree: 24):` Control.Monad, Control.Monad.State, Data.Bifunctor, Data.ByteString, Data.Char, Data.List, Data.Maybe, Data.Text...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `data/dzslides/template.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_4: 7.118, file_cluster_15: 10.342, file_cluster_12: 10.627
- **Magnitude:** 352.66 | **LOC:** 684 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.289; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.9%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onmessage` **(Compute Cores)** (Impact: 28.2)
  * `onkeydown` **(Compute Cores)** (Impact: 24.8)
  * `setIncremental` **(Compute Cores)** (Impact: 14.3)
  * `setSlide` **(Compute Cores)** (Impact: 12.6)
  * `move` **(Compute Cores)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 69`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` css?family=Oswald
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Text/Pandoc/Writers/ConTeXt.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_4: 7.185, file_cluster_15: 7.731, file_cluster_12: 8.513
- **Magnitude:** 352.38 | **LOC:** 840 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.357; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (20.0%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 67.3469% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockToConTeXt` **(Compute Cores)** (Impact: 50.6)
    * *Intent:* -- | Convert Pandoc block element to ConTeXt.
  * `inlineToConTeXt` **(Compute Cores)** (Impact: 42.9)
    * *Intent:* -- | Convert inline element to ConTeXt
  * `tableCellToConTeXt` **(Compute Cores)** (Impact: 23.9)
  * `sectionLevelToText` **(Many-Argument Workhorses)** (Impact: 19.2)
    * *Intent:* -- | Generate a textual representation of the section level
  * `pandocToConTeXt` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.357
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.047119
  * `Imports (Out-Degree: 18):` Control.Monad, Control.Monad.State.Strict, Data.Char, Data.List, Data.List.NonEmpty, Data.Map.Strict, Data.Maybe, Data.Monoid...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/System.hs` (HASKELL) | Magnitude: 25.92 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Imports & Includes (import: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Decorators, Annotations & Attributes (decorators: 3)
- `src/Text/Pandoc/Scripting.hs` (HASKELL) | Magnitude: 55.01 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Calls & Signatures With Arguments (args: 10), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 6)
- `src/Text/Pandoc/Class/PandocIO.hs` (HASKELL) | Magnitude: 9.84 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 20), camelCase Names (design_camel_case: 16), Imports & Includes (import: 10)
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Run.hs` (HASKELL) | Magnitude: 13.36 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 6)
- `src/Text/Pandoc/Writers.hs` (HASKELL) | Magnitude: 10.5 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Imports & Includes (import: 52), Variable Declarations (core_var_decl: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Writer/Scaffolding.hs` (HASKELL) | Magnitude: 81.34 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Variable Declarations (core_var_decl: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pandoc-cli/src/pandoc.hs` (HASKELL) | Magnitude: 16.14 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Preprocessor Directives & Macros (macros: 17), Imports & Includes (import: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `src/Text/Pandoc/Highlighting.hs` (HASKELL) | Magnitude: 41.68 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Variable Declarations (core_var_decl: 24), camelCase Names (design_camel_case: 18), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/Image.hs` (HASKELL) | Magnitude: 56.71 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Imports & Includes (import: 13), Calls & Signatures With Arguments (args: 5), Variable Declarations (core_var_decl: 5)
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/Types.hs` (HASKELL) | Magnitude: 3.72 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `src/Text/Pandoc/Readers/BibTeX.hs` (HASKELL) | Magnitude: 18.12 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/Log.hs` (HASKELL) | Magnitude: 56.83 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Imports & Includes (import: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5)
- `test/Tests/MediaBag.hs` (HASKELL) | Magnitude: 75.84 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Imports & Includes (import: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/Text/Pandoc/Writers/OOXML.hs` (HASKELL) | Magnitude: 47.08 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 15), Calls & Signatures With Arguments (args: 12), Imports & Includes (import: 12)
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module.hs` (HASKELL) | Magnitude: 13.2 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Imports & Includes (import: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 14)
- `src/Text/Pandoc/Templates.hs` (HASKELL) | Magnitude: 17.6 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 11)
- `test/Tests/Readers/Org/Block/Table.hs` (HASKELL) | Magnitude: 13.22 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Comprehensions & Collection Pipelines (comprehensions: 14), Function Declarations (func_start: 5), Documentation Blocks (doc: 5)
- `src/Text/Pandoc/Emoji.hs` (HASKELL) | Magnitude: 2.82 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Imports & Includes (import: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/Text/Pandoc.hs` (HASKELL) | Magnitude: 16.64 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 12), Decorators, Annotations & Attributes (decorators: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pandoc-lua-engine/src/Text/Pandoc/Lua/Module/JSON.hs` (HASKELL) | Magnitude: 130.05 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Imports & Includes (import: 13), Serialization & Parsing (JSON etc.) (serialization_parsing: 11), Variable Declarations (core_var_decl: 9)
- `src/Text/Pandoc/Readers/Docx/Fields.hs` (HASKELL) | Magnitude: 5.08 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Variable Declarations (core_var_decl: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 22)
- `test/Tests/Writers/Jira.hs` (HASKELL) | Magnitude: 7.28 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Imports & Includes (import: 7), Test Assertions (test: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/Text/Pandoc/Readers/Docx.hs` (HASKELL) | Magnitude: 385.62 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 546), Variable Declarations (core_var_decl: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 169), Branches & Conditionals (branch: 102)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/ci.yml` -> Churn: **72.33%** | Cog Load: 0.0% | Debt: 75.458%
- `.github/workflows/nightly.yml` -> Churn: **55.31%** | Cog Load: 3.552% | Debt: 95.7628%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/Text/Pandoc/Writers/Powerpoint/Output.hs` -> **John MacFarlane** (100.0% isolated ownership) | Magnitude: 818.86
- `src/Text/Pandoc/Writers/LaTeX.hs` -> **Gordon Woodhull** (100.0% isolated ownership) | Magnitude: 770.96
- `src/Text/Pandoc/Writers/Markdown.hs` -> **John MacFarlane** (100.0% isolated ownership) | Magnitude: 669.06
- `src/Text/Pandoc/Writers/Markdown/Inline.hs` -> **John MacFarlane** (100.0% isolated ownership) | Magnitude: 567.48
- `src/Text/Pandoc/Writers/AsciiDoc.hs` -> **John MacFarlane** (100.0% isolated ownership) | Magnitude: 565.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/Text/Pandoc/Writers/Jira.hs` -> **Severity: 0.075** (Bridge: 0.0032 * Flux: 23.1209%)
- `src/Text/Pandoc/Writers/LaTeX.hs` -> **Severity: 0.028** (Bridge: 0.0004 * Flux: 66.9121%)
- `src/Text/Pandoc/Writers/LaTeX/Table.hs` -> **Severity: 0.027** (Bridge: 0.0008 * Flux: 32.7541%)
- `src/Text/Pandoc/Shared.hs` -> **Severity: 0.023** (Bridge: 0.0026 * Flux: 8.832%)
- `src/Text/Pandoc/Writers/OpenDocument.hs` -> **Severity: 0.023** (Bridge: 0.0009 * Flux: 25.9606%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/Text/Pandoc/Error.hs` -> **Severity: 6.233** (Embedded: 0.1141 * Error Risk: 54.6401%)
- `src/Text/Pandoc/Shared.hs` -> **Severity: 5.552** (Embedded: 0.1116 * Error Risk: 49.7615%)
- `src/Text/Pandoc/Writers/Shared.hs` -> **Severity: 4.957** (Embedded: 0.1013 * Error Risk: 48.9504%)
- `src/Text/Pandoc/Sources.hs` -> **Severity: 4.655** (Embedded: 0.0925 * Error Risk: 50.3429%)
- `src/Text/Pandoc/Writers/Jira.hs` -> **Severity: 4.391** (Embedded: 0.0881 * Error Risk: 49.8258%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/Text/Pandoc/Error.hs` -> **Severity: 1852.5** (Blast Radius: 30.875 * Doc Risk: 60.0%)
- `test/Tests/Readers/Org/Block/List.hs` -> **Severity: 1308.3** (Blast Radius: 13.083 * Doc Risk: 100.0%)
- `src/Text/Pandoc/Char.hs` -> **Severity: 1252.1** (Blast Radius: 12.521 * Doc Risk: 100.0%)
- `src/Text/Pandoc/UTF8.hs` -> **Severity: 1151.55** (Blast Radius: 15.354 * Doc Risk: 75.0%)
- `src/Text/Pandoc/Readers/ODT/Generic/SetMap.hs` -> **Severity: 1142.9** (Blast Radius: 11.429 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 129 literal sites + 1 sites through wrappers = 130
- **`panics_and_aborts`:** 88 literal sites + 28 sites through wrappers = 116

- `purely` (function, panics_and_aborts, primitive): 27 call sites in 17 files -- `test/Tests/Helpers.hs`
- `prind` (function, debug_prints, primitive): 1 call sites in 1 files -- `tools/moduledeps.lua`
- `withForkWait` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/Text/Pandoc/Process.hs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 28048 call pairs -- scoped 26.3%, unique 8.1%, ambiguous 2.9%, external 62.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| haskell | 26185 | 28.0% | 8.7% | 3.0% | 60.4% |
| lua | 1602 | 2.6% | 0.0% | 2.1% | 95.3% |
| html | 97 | 0.0% | 0.0% | 0.0% | 100.0% |
| python | 87 | 13.8% | 0.0% | 0.0% | 86.2% |
| shell | 77 | 3.9% | 0.0% | 0.0% | 96.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 354 source files by call graph, 0 headers by include count, 1385 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/Text/Pandoc/Shared.hs` | 103 (+14 possible) | 373 | 417 |
| `src/Text/Pandoc/Readers/ODT/Generic/SetMap.hs` | 90 | 191 | 140 |
| `src/Text/Pandoc/Class/PandocMonad.hs` | 77 (+2 possible) | 181 | 326 |
| `src/Text/Pandoc/Sources.hs` | 74 (+21 possible) | 210 | 409 |
| `src/Text/Pandoc/Writers/Jira.hs` | 51 | 90 | 159 |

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
