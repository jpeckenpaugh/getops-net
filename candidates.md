# GetOps Migration Candidates

Generated 2026-12-14 from `git_inventory.md` (124 public repos).

Scope: projects worth moving under the **GetOps** properties —

- **getops.net** — Enterprise: Development Operations, SDLC, data preparation, AI/ML training & evaluation tooling.
- **getops.org** — Educational / academic: teaching labs, reference curricula, research write-ups.

This is a *candidate* list, not a final allocation. Repos already claimed by another property (Livive, Lodolite, SeekDepth) are marked so we don't cannibalize them.

## Relevance tiers

| Tier | Meaning |
|---|---|
| **1** | Direct fit for the GetOps mission. Move/rebrand first; strongest product story. |
| **2** | Adjacent or repackageable. Needs renaming, generalization, or a narrower audience. |
| **3** | Weak fit, one-off, or belongs to another property. Keep where it is. |

---

## Tier 1 — Best candidates

| # | Category | Candidate repos | Target | Why it fits |
|---|---|---|---|---|
| 1 | **Agentic SDLC & workflow orchestration** | `open-code-workflows`, `sm3`, `gemini_bootstrap`, `tool-ops-livive-net` | getops.net | The clearest enterprise story: role-based build/enhance/debug agent pipelines, a SQLite-backed state machine for agent sprints, CLI bootstrapping, and a versioned tool registry with sandboxed evaluation. These are tooling, not demos. |
| 2 | **Repository & artifact intelligence** | `grail-livive-net`, `snap-cite-livive-net` | getops.net | Git-history indexing with as-of queries and deterministic provenance; offline grounding/citation reports for agent-authored claims. Directly serves SDLC traceability and AI output verification. |
| 3 | **MLOps lifecycle reference** | `mo-lab-livive-net` | getops.net | End-to-end reference architecture: versioned synthetic data, deterministic training, promotion gates, serving, drift detection, retraining, rollback. This is the flagship "how GetOps does ML" repo. |
| 4 | **Model comparison & evaluation labs** | `fourcast-livive-net`, `ocr-livive-net`, `trot-livive-net` | getops.net, getops.org | Four CV paradigms with live holdout metrics; four transparent from-scratch OCR classifiers; a 417-parameter trainer that trains live in the browser. Strong benchmarking/eval material and strong teaching material. |
| 5 | **Synthetic data & corpus preparation** | `rag-data-synthesizer`, `cm-livive-net`, `c3pa-sentence-label-parser` | getops.net | Realistic document-corpus generation for RAG eval, supervised multi-agent corpus synthesis, and an annotation→sentence-dataset pipeline. Core "data preparation" capability. |
| 6 | **Data provenance & lineage** | `lexd-sl-src`, `lexd-livive-net`, `tbb-livive-net` | getops.net, getops.org | SHA-256 provenance for every upstream artifact, coordinate-indexed keyframe reservoir, and a master repo/corpus builder. Good data-governance narrative; also a reproducibility case study. |
| 7 | **RL environments & policy evaluation** | `mines-sm`, `rl-livive-net`, `mines-livive-net` | getops.net, getops.org | A deterministic eight-by-eight environment, ONNX policy races, and nine-checkpoint comparison. Repackage as a generic "evaluate policies side by side" suite; the game skin is optional. Engine crates already live in Lodolite. |
| 8 | **Teaching & academic labs** | `tc-livive-org`, `wasm-livive-net`, `docker-sql-lessons`, `python_classes`, `fast-ttt`, `tiny-rs-livive-net` | getops.org | Training-vs-inference lab, WebAssembly field guide, Docker/SQL lessons, OOP demos, plain-text HTTP teaching app, and the TINY 2.1 transformer. Clear, coherent curriculum with almost no commercial overlap. |

**Suggested first wave:** `open-code-workflows`, `sm3`, `tool-ops-livive-net`, `grail-livive-net`, `mo-lab-livive-net`, `rag-data-synthesizer`, `mines-sm`, `tc-livive-org`.

---

## Tier 2 — Maybes / repackageable

| # | Category | Candidate repos | Target | Why it's a maybe |
|---|---|---|---|---|
| 1 | **Interpretability & research notebooks** | `qsbc`, `ai_chat_distil_01`, `reflections` | getops.org | Real research and good academic narrative, but narrow topics, notebook-heavy, and not productized. Fit getops.org better than getops.net. |
| 2 | **API knowledge bases for agents** | `roblox-api-database` | getops.net | Excellent "version-pinned source of truth for an agent" pattern, but currently Roblox-specific. Would need generalizing to a vendor-neutral API knowledge-base product. |
| 3 | **Data governance / compliance demos** | `snow-cuad`, `snow-compliance-demo` | getops.net | Strong enterprise data-governance story (RBAC, masking, audit) but tied to Snowflake and CUAD. Good case study, not a core tool. |
| 4 | **Structured data packing & transport** | `ll-pact-livive-net`, `ll-padr-livive-net` | getops.net | Deterministic manifests, canonical JSON, lossless packing, verification. Real data-engineering utility, but overlaps the Lodolite/LodaLite lineage and needs a home decision. |
| 5 | **WASM / appliance developer tools** | `wasm-fb-livive-net`, `llw-livive-net`, `app-livive-net` | getops.net | Deterministic framebuffer appliances, multi-resolution test console, text-browser appliance. Strong engineering, but closer to Lodolite's compute story than to GetOps operations. |
| 6 | **Vision & pose R&D** | `ckpe-livive-net`, `rigd-livive-net` | getops.net | Interesting kinematics/pose work, but domain-specific with no obvious DevOps/SDLC hook. Could support an applied-AI R&D line. |
| 7 | **Voice & audio data pipelines** | `chtbx-livive-net`, `rasp-livive-net`, `dgen-livive-net` | getops.net, getops.org | Voice cloning, seeded voice transformation, and a reproducible 1,404-line TTS bake. Useful as data-generation examples; privacy/consent and model-licensing questions need answers first. |
| 8 | **Dataset explorer / QA** | `c3pa-explorer` | getops.net, getops.org | Client-side dataset auditing is a good demo of verifiable data prep, but it is one-dataset-specific. |
| 9 | **Reference business applications** | `company-hub`, `kpi-livive-net`, `cp-livive-net`, `driver-hub-prototype`, `executive-assistant`, `vid-factory`, `robot-motion-studio` | getops.net | Useful as "built with GetOps workflows" case studies, but they are apps, not operations tooling. Could become portfolio proof rather than products. |
| 10 | **Language / NLP utilities** | `nexttext`, `apertiasm-en-es` | getops.org | Small, useful academic/language tools. Better as supporting material than headline projects. |
| 11 | **Consumer language tutors** | `kor-livive-net`, `hebrew-language-tutor`, `vibe-hindi-language-tutor`, `yds-livive-net` | getops.org | Genuinely educational, but consumer-facing and already part of the Livive showcase. Moving them would blur the property split. |
| 12 | **RAG teaching demo** | `rag-poc` | getops.org | Good client-side RAG explainer; pairs well with `rag-data-synthesizer`, but is a demo rather than a tool. |

---

## Tier 3 — Less likely / not a fit

| Category | Repos | Disposition |
|---|---|---|
| **Games & interactive entertainment** | `aom`, `cupcake-livive-net`, `game-pending`, `gemini-chess`, `EuchreGame`, `gm-livive-net`, `lumentera`, `lokarta`, `lokarta-v2`, `lokarta-v3`, `lokarta-v4`, `pp-livive-net`, `pri-livive-net`, `rj-livive-net`, `seekdepth-game`, `threat-sweep`, `vt-livive-net`, `wwyd-livive-net`, `vibe-tic-tac-toe`, `p2p-ttt` | Keep on **Livive** / **SeekDepth**. No ops/SDLC fit. |
| **Lodolite deterministic stack** | `ldlt-arm-core`, `ldlt-arm-devs`, `ldlt-arm9p`, `ldlt-brix`, `ldlt-bym`, `ldlt-checkers`, `ldlt-chess`, `ldlt-color-cube`, `ldlt-fiveseven`, `ldlt-gles`, `ldlt-gpu`, `ldlt-gpu-device`, `ldlt-gpu-protocol`, `ldlt-kiln`, `ldlt-mines`, `ldlt-npu`, `ldlt-sql`, `ldlt-theseus`, `ldlt-ttt`, `ldlt-umpire`, `lterm`, `lodolite-gpu-livive-net`, `lodolite-livive-net`, `lodalite-sql-livive-net`, `lodolite-net`, `lodolite-studio` | Already assigned to **Lodolite**. Do not move; cross-link `ldlt-kiln`, `ldlt-sql`, and `ldlt-npu` from GetOps where relevant. |
| **SeekDepth / CDE content** | `cde`, `cde-seekdepth-org`, `cde-book-workflow`, `seekdepth-game`, `seekdepth.org` | Already assigned to **SeekDepth**. |
| **Portfolio & site scaffolding** | `jpeckenpaugh`, `jpeckenpaugh.github.io`, `www-livive-net`, `tech-livive-net`, `sd-langtutor.github.io`, `ch`, `getops-net` | Personal/site infrastructure; not migration candidates. `getops-net` is the target repo itself. |
| **Network infrastructure (keep as GetOps ops)** | `idx-getops-net` | Already powers `idx.getops.net`. Keep as internal infrastructure, not a public product. |
| **One-off utilities / experiments** | `dwarf`, `herons-fountain` | No meaningful GetOps angle. |
| **Creative / game-content tooling** | `sprites-livive-net`, `oblique-livive-net` | Asset and world-building workshops. Fun, but game-content oriented rather than operations. |
| **Livive game engines already extracted to Lodolite** | `arm-rs-livive-net`, `bym-livive-net`, `cc-livive-net`, `chk-livive-net`, `chs-livive-net`, `theseus-livive-net`, `umpire-livive-net`, `mines-livive-net` (engine), `mines-sm` (engine) | Keep demos on **Livive**; crates on **Lodolite**. `mines-sm` / `rl-livive-net` are the exception as the eval harness noted in Tier 1. |

---

## Property guardrails

1. **Don't move Lodolite or SeekDepth repos.** Their domains, crates, and demos are already separated. GetOps should link to them, not absorb them.
2. **Rename on migration.** Any `*-livive-net` repo moved to GetOps should become `getops-*` (or a product name); leaving "livive" in the repo name undermines the property split.
3. **Games stay on Livive.** If a game contains reusable AI/ML infrastructure, extract the engine (as Lodolite did) and leave the playable demo behind.
4. **Split GetOps by audience.** Automation, pipelines, eval harnesses, and governance go to **getops.net**; curricula, labs, notebooks, and research write-ups go to **getops.org**.
5. **Keep one canonical copy.** Several repos are duplicates of the same project (`lodalite-sql-livive-net` vs `ldlt-sql`, `lodolite-livive-net` vs `ldlt-npu`). Archive the old name and redirect rather than migrating both.
