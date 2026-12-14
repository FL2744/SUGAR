<p>
  <img src="sugar-logo.png" alt="L1001 visual" width="375">
</p>

# SUGAR

**System for User-Generated Content Gathering, Analysis, and Representation**

SUGAR is a cross-platform public-source research system for collecting social-media material, preserving provenance, organizing evidence, conducting spatial and structured analysis, and producing reviewable research products. The public engine is target-neutral; project-specific targets, query plans, and case data belong in non-public project configuration.

Current package version: **2.0.0**.

License: **Apache License 2.0**. Copyright 2026 Alejandro Grenier, William Taggart, and contributors from Diplomacy Lab.

Authors: **Alejandro Grenier** and **William Taggart**. Developed in connection with **Virginia Tech Diplomacy Lab** coursework and research (see the project-context note at the end of this README).

## Research workbench (plain-language research)

Type a request the way you would say it — *“Search democracy in the Middle East on all platforms.”* — and SUGAR interprets it into a structured, editable research plan, shows you that plan (with every assumption it made), then runs it while you watch: searches, sources, downloads, language detection, live translations, duplicates, and rejections stream into an Activity view. One failing platform does not end the run; the result states explicitly what is incomplete. Every item keeps its provenance and an evidence chain (search result → fetched document → extracted paragraph → translated paragraph → coded finding), and every run is saved as a reproducible record that can be exported with hashes.

- **Interpretation:** an optional LLM provider (OpenAI, OpenAI-compatible, Anthropic, Virginia Tech ARC, or a local endpoint) produces schema-constrained output that is validated and repaired; a deterministic interpreter needs no model and accepts ordinary sentences.
- **Providers and credentials:** Provider → Credential → Model → Advanced options, with *Test connection*. Keychain integration is removed. Credentials default to session memory, with an owner-only, unencrypted file available only through explicit configuration (or `.env.local` for development) and never in projects, logs, or Git.
- **Optional setup:** Open **Setup**, above Settings in the sidebar, for all setup questions on one page. It never opens automatically and is not required to collect or review results. Model names retain their entered casing.
- **Downloads:** Results → **Download** saves a ZIP of the selected run, including its results and provenance.
- **Post locations:** New runs use the configured AI provider, within the run’s model-call budget, to suggest broad locations for otherwise unmapped posts. On the Map, **Infer post locations** also processes existing results (up to 20 model calls per click). Suggestions retain a supporting quote, rationale, and estimated confidence; the confidence filter also applies to map exports. These are places a post concerns or public-profile context, not verified posting origins, and confidence is not a calibrated probability. Unsupported locations remain unmapped.
- **Five distinct refresh operations:** Reinterpret request, Rebuild plan, Refresh sources, Reprocess results, Rerun.
- See [`docs/research-workbench.md`](docs/research-workbench.md). An offline demo with simulated platforms: `python tools/demo_workbench_server.py`.

## What SUGAR does

SUGAR keeps one shared Python research core and is moving its Windows and macOS desktop interfaces to one Tauri 2 / React frontend. The shared MapLibre map and React workflows run in the same shell on both operating systems, with the Python engine packaged as a sidecar. The supported pipeline is:

**Collect → Normalize → Enrich/triage → Human review → Evidence dataset → Spatial/analytic products → Refresh**

The core currently supports collection/workflows for **X, Bluesky, Mastodon, Bilibili, Weibo, and public WeChat Official Account articles**, including resumable high-volume harvesting, known-public-item ingestion, source provenance, thread relationships, AI-assisted triage, research observations, project workspaces, mapping, State-specific assessment/review, networks, rollups, freshness/change detection, and analytic-intelligence workflows.

For integration-first research, the core can also ingest external CSV/JSONL datasets into the same canonical evidence model and persist a research requirement, a separately reviewed compiled research strategy, and an auditable adaptive search plan. The compiler distinguishes exact analyst-stated source spans from semantic interpretations and search hypotheses; deterministic compilation requires no model, while AI semantic expansion remains optional. Collection, imported evidence, plan state, and human review remain usable without an LLM.

Completed or intermediate research can be exported with `sugar handoff` as a portable directory/ZIP containing canonical evidence, requirement/approved-strategy/search-plan context, coverage limitations, review state, provenance, and existing analytic outputs. `sugar verify-handoff` verifies both file integrity and semantic strategy/plan linkage when a compiled strategy is present.

State packages and portable handoffs also emit explicit evidence-lineage indexes so analytic claims can be traced through observation/evidence identities to canonical source records and collection/import context where available. Structured contradictory sources remain separate from supporting evidence rather than being flattened into one citation list.

Use `sugar lineage ...` to build a standalone lineage index and `sugar verify-lineage ...` to run semantic integrity checks without creating a full handoff.

The `sugar-intel` research-quality tools rank bounded next-collection actions from uncovered requirement scope, competing hypotheses, candidate metrics, and comparable completed-branch outcomes. Reports show why each action ranked and label historical medians/rates as planning references rather than predictions. The same tools identify text-similarity lineage candidates and build temporal graphs from observations plus explicit evidence-backed registry relationships and lifecycle dates. Unique names and human-verified aliases join records without turning co-appearance into a relationship; sensitivity output is not a confidence score. See [`docs/research-intelligence-feedback.md`](docs/research-intelligence-feedback.md).

Research projects can also merge separate analyst workspaces with `sugar-project merge`, preserving contributor artifacts and review decisions while deduplicating matching canonical records and surfacing assessment conflicts. `sugar-project pipeline` reports hash-based artifact freshness and rebuild order. The Python research core also supports local lexical search, optional cross-lingual embedding retrieval with a clear remote-content opt-in, sanitized analyst capture from saved HTML, and hash-preserved media with timestamped citations. `sugar-intel calibrate` runs a fixed offline gold-case suite. These workflows and their limits are documented in [`docs/research-intelligence-feedback.md`](docs/research-intelligence-feedback.md).

For larger datasets, `python -m pip install 'sugar-osint[analytics]'` enables a DuckDB/Parquet build and bounded SQL-query path that reads CSV/JSONL directly without pandas materialization.

SUGAR deliberately distinguishes **presence, activity, reach, engagement, outcomes, and causal influence**. It does not manufacture a universal influence score or treat collection density as influence.

## Entry points

| Surface | Purpose |
| --- | --- |
| `SUGAR-Desktop/` | Canonical browser app, Python HTTP API, and optional Tauri 2 packages for Windows/macOS |
| `SUGAR-macOS/` | Small compatibility wrapper for the shared macOS package build |
| `SUGAR-Windows/` | Small compatibility wrapper for the shared Windows package build |
| `sugar` | Requirements/planning, external import, collection/harvest, triage, overlap, mapping, and reporting CLI |
| `sugar-project` | Persistent project-workspace management |
| `sugar-state` | State/Diplomacy Lab evidence-to-brief workflow |
| `sugar-intel` | Structured analytic-intelligence workflow |
| `sugar_bridge.py` | Typed line-delimited JSON process boundary used by the desktop shell and API |
| `sugar_api.py` | Project-scoped HTTP API for the browser frontend |

The browser is the canonical UI. The optional Tauri packages run that same frontend and use the same `sugar_core` implementation. Collection semantics, evidence rules, assessment logic, and synthesis stay in Python. MapLibre is the shared interactive renderer; Folium/Leaflet remains available for portable HTML exports. Older PySide6 and SwiftUI clients are archived in `archive/legacy-native-ui/` and are no longer build fallbacks.

## Browser and desktop use

Start the Python API from the repository root with `python -m pip install -e .` followed by `python sugar_api.py`. In another terminal, run `cd SUGAR-Desktop`, `npm ci`, and `npm run dev`. Open `http://127.0.0.1:1420` in your browser; the UI connects to `http://127.0.0.1:8765` by default. Projects created through the API are stored under `~/.sugar/workspaces`; set `SUGAR_API_WORKSPACE_ROOT` to select another location.

`sugar_api.py` serves the same UI against a local or hosted Python backend. A remote deployment requires HTTPS, `SUGAR_API_TOKEN`, and an explicit allowed browser origin (`SUGAR_API_ALLOWED_ORIGINS`). The operator token is an administrator credential. An administrator can issue a one-time, project-scoped access token to a person listed in that project's roster and revoke or rotate it later. Each request checks the member's current project role; viewers can read, reviewers can perform review/export actions, analysts can run research operations, and owners can change the project profile and membership. Only token hashes are kept in `.sugar-member-access.json` under the configured API workspace root. Member tokens do not provide institutional sign-in or simultaneous conflict-resolved editing; portable project bundles remain asynchronous handoffs.

For optional desktop installs, `SUGAR-Desktop/scripts/build-windows.ps1` builds the Windows MSI, and `SUGAR-Desktop/scripts/build-macos.sh` builds the macOS app/DMG on a Mac with Xcode command line tools and Python 3.12. Compatibility wrapper commands are available at [`SUGAR-Windows/scripts/build.ps1`](SUGAR-Windows/scripts/build.ps1) and [`SUGAR-macOS/scripts/build_app.sh`](SUGAR-macOS/scripts/build_app.sh).

The web app covers project setup, research requirements, evidence import and inspection, plan review and collection, institution registry import and mapping, evidence source inspection, run history, and verified handoff export. Map tiles require network access; research records remain in project workspaces.

### Desktop startup time

SUGAR uses a local Python engine upon startup. It can take a minute to load completely. Measured using the released v2.0 Mac backend:

- Local engine startup: **25.9 seconds**
- Separate diagnostics process: **24.4 seconds**
- Actual provider request: **24 milliseconds**, then under 1 millisecond

## Python installation

Python **3.11–3.14** is supported.

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

For development:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

The Python CLI never installs or upgrades packages at runtime. Updater-enabled desktop builds check for signed app releases; you choose when to install and restart. See [software updates](docs/software-updates.md) for desktop, browser, service, and CLI upgrade instructions.

Start with [`docs/cli-quick-start.md`](docs/cli-quick-start.md) for a complete offline CLI workflow, Windows setup, environment variables, exit codes, and troubleshooting. `python -m sugar_core --help` also works when the `sugar` launcher is not on your PATH.

## Project workspaces

SUGAR 1.2 adds persistent project workspaces. A workspace keeps a portable `sugar-project.json` identity/layout manifest, a portable `sugar-artifacts.json` evidentiary catalog, a rebuildable local `.sugar/workspace.sqlite3` index, and standardized locations for raw collection, research observations, reference layers, State assessments, maps, reports, and intelligence outputs.

```bash
sugar-project init ./team4 \
  --name "Diplomacy Lab Team 4" \
  --description "public-diplomacy research"

sugar-project status ./team4
sugar-project path ./team4 observations
sugar-project register ./team4 observations "data/observations/example host country.xlsx"
```

Research files remain ordinary CSV/XLSX/JSONL/GeoJSON/HTML/Word/PDF files rather than being hidden inside the project database. Secrets are never stored in the workspace manifest or registry by SUGAR.

If a project is copied to another machine without `.sugar/workspace.sqlite3`, opening it rebuilds the local artifact index from `sugar-artifacts.json`; registered missing files remain visible as missing, and deliberately external references remain marked external.

See [`docs/project-workspaces.md`](docs/project-workspaces.md) for the workspace schema, layout, portability rules, Python API, and desktop bridge operations.

## Persistent research workspace

The project-workspace layer supports multi-project navigation, subprojects, run and plan-change history, evidence-backed institution/service registries, inspectable data tables, reusable map layers, conversation context, and persistent listening posts. The shared `sugar-project` CLI supports project dashboards/history, reference-data import/export, monitor scheduling/review, conversation reconstruction, and integrity-checked project bundles. The unified browser interface provides project profiles, notes, role-managed member access, append-only comments, reusable requirement templates, dataset inspection/export, institution maps, analyst geography assignments and comparisons, coded findings, translation controls, project history, handoffs, and live collection controls. Monitoring can be run on demand or by an approved operating-system scheduler.

SUGAR includes blank registry schemas for American Spaces, EducationUSA, language education centers, technical training workshops, and custom networks. It also supports a source-backed **baseline sync** for published institution directories. A *baseline pack* (JSON, supplied at run time) describes where a directory lives and how its fields and status wording map to the registry; the sync archives the raw response, writes a normalized CSV snapshot, imports stable-ID records, and preserves source-native status wording in provenance rather than converting it into stronger claims. Public directories are baselines, not substitutes for non-public inventories.

Run `sugar-project sync-baselines <workspace> --pack <pack.json>` or use **Institutions → Sync official baselines** in the desktop interface. Packs are also found in the project's `references/baseline_packs/`, `SUGAR_BASELINE_PACKS`, and `<SUGAR_HOME>/baselines/` (see the operations runbook). Every run writes a dated snapshot under `references/official_baselines/snapshots/`.

The tool keeps American Spaces and EducationUSA distinct, reports comparison dimensions separately, and preserves evidence and uncertainty without scoring popularity, effectiveness, or causal influence.

See [`docs/research-workspace.md`](docs/research-workspace.md) for the supported workflow, field/evidence rules, command examples, monitoring setup, bundle behavior, and current boundaries.

## Collection

| Source | Current supported surface |
| --- | --- |
| X | API v2 recent/full-archive search, subject to caller access/billing |
| Bluesky | Public AppView search; optional authenticated PDS proxy path |
| Mastodon | Instance-scoped keyword status search with an authorized user token (`read:search`), or explicit public `#hashtag` timelines without one |
| Bilibili | Public video search, known-video metadata, and public comments |
| Weibo | Public/authorized search where available, known-public-post retrieval, comments, seed expansion, qualification workflows |
| WeChat Official Accounts | Known public `mp.weixin.qq.com` article ingestion; no keyword search or private/account-only surfaces |

All collectors normalize into the shared `PostRecord` model. SUGAR preserves stable native IDs, canonical URLs, collection/published times, query matches, canonical engagement fields, raw platform metrics, source mode, and schema/collector versions.

One content object can match multiple queries; deduplication retains every matching query rather than discarding discovery provenance.

Bounded searches also emit a collection-coverage sidecar that distinguishes successful zero-result searches from partial, unavailable, and failed source access. Adaptive plan execution preserves successful sources, pauses branches when every requested surface is inaccessible, and carries these limitations through triage, State briefs, and portable handoff bundles.

External Department/partner exports can enter the same pipeline with `sugar import`. CSV and JSONL inputs are normalized into `PostRecord`, invalid identities are quarantined or rejected explicitly, and an import manifest records source-system name, SHA-256, field mapping, and accepted/rejected counts. See [`docs/importer-interface.md`](docs/importer-interface.md).

### High-volume harvesting

`harvest` is the durable collection path for thousands or tens of thousands of records. It decomposes work into deterministic tasks, checkpoints completed work to SQLite, resumes without recollection, records rate-limit/defer events, and separates raw collection from later AI processing.

```bash
sugar harvest \
  --sources bilibili,weibo \
  --terms-file csm_terms_zh.txt \
  --target 10000 \
  --output ./runs/csm_sep14 \
  --name csm_sep14
```

See [`docs/high-volume-harvest.md`](docs/high-volume-harvest.md).

## State / Diplomacy Lab workflow

The `sugar-state` suite keeps source-grounded `ResearchObservation` evidence separate from sponsor-specific `StateAssessment` judgments. It supports:

- monitored-entity/alias registries and reproducible query plans;
- strategic-audience, program-domain, and narrative coding;
- explicit sponsor-support basis/evidence;
- guarded AI triage followed by human review;
- American Spaces/EducationUSA/U.S. public-diplomacy overlap;
- evidence-integrity auditing;
- verified-only maps, networks, BLUFs, and country/city rollups;
- collection freshness, change detection, and research-gap prioritization.
- research-question-first planning with bounded model-assisted query expansion, evidence-grounded pivots, and branch stopping rules.

Example:

```bash
sugar-state package observations.xlsx \
  --assessments state.reviewed.jsonl \
  --us-sites us_presence.csv \
  --entities monitored_entities.csv \
  --previous-assessments prior_state.jsonl \
  --output ./state_package \
  --name quarterly_update
```

See [`docs/research-requirements.md`](docs/research-requirements.md), [`docs/state-department-workflow.md`](docs/state-department-workflow.md), and [`docs/state-analytic-intelligence.md`](docs/state-analytic-intelligence.md).

## Mapping and spatial analysis

The research map can consume raw source exports or richer research-observation datasets. It supports marker clustering, reference overlays, review-state layers, activity-density windows, verified-only density, geographic-confidence weighting, nearest-reference proximity, and explicit U.S.-overlap views.

Heat layers represent mapped-record density, **not influence**. Geographic proximity represents distance, **not competition or coordination**.

See [`docs/research-map.md`](docs/research-map.md) and [`docs/spatial-overlap.md`](docs/spatial-overlap.md).

### Built-in Team 4 network catalog

The browser app includes a project-importable catalog compiled from supplied Team 4 workbooks: 586 Confucius Institute rows, 38 detailed Luban Workshop rows, and 559 American Spaces rows, plus separately selectable supplemental lists and overlap leads. The map offers Confucius Institutes + American Spaces, Luban Workshops + American Spaces, and all-three comparison layers, with an interactive standalone HTML export and six manually selectable, focused search suggestions.

Map status follows each source workbook label as a working assumption; human-verified registry status takes precedence. Of the 1,183 core rows, 755 have coordinates and 428 CI rows remain unplaced in the institution list. Workbook labels, team-reported overlaps, and search-result publication dates are leads for review, not independent proof of current operation, partnership, or a location's latest post. The built-in catalog includes a searchable row-level public publication search audit with CSV export. See [`docs/team4-network-catalog.md`](docs/team4-network-catalog.md) for the source inventory, status rules, map behavior, audit method, and limitations.

## AI use

LLM enrichment and triage are optional. Source text is treated as untrusted data and separated from model instructions. SUGAR does not infer a country from language alone and does not infer private/street-level locations.

For State-specific analysis, AI cannot self-verify evidence, confirm sponsor support, invent acceptable evidence references, or establish causal influence. High-consequence claims remain subject to explicit evidence and human review.

Supported LLM configuration includes OpenAI, custom OpenAI-compatible endpoints, and Virginia Tech ARC as a development/classroom option. Credentials are supplied at runtime; they must not be committed to the repository or inserted into project manifests. Core import, evidence, project, and deterministic planning operations do not require an LLM.

## Virginia Tech ARC quick start

SUGAR can use Virginia Tech ARC's shared hosted-model API for translation and AI-assisted analysis while the desktop application itself runs locally. For the shared API, Virginia Tech students, faculty, and staff do not need a separate ARC HPC account.

1. Open **Settings** in SUGAR and choose **Get ARC API Key**, or visit `https://llm.arc.vt.edu`.
2. Sign in with Virginia Tech credentials and open **User profile → Settings → Account → API keys**.
3. Create a personal key and paste it into SUGAR's ARC/API-key field. Never share the key.
4. Choose **Virginia Tech ARC** and use **Test ARC Connection**.
5. Use an ARC model in an AI-assisted workflow. The classroom defaults are `gpt-oss-120b`, `DeepSeek-V4.1-Flash`, `GLM-5.3`, and `Kimi-K3`.

ARC's shared API endpoint is `https://llm-api.arc.vt.edu/api/v1`. Dedicated Open OnDemand LLM sessions are a separate ARC workflow and require an ARC account/allocation.

## Research and access boundaries

SUGAR is designed for ordinary public or explicitly authorized access. It does **not** solve CAPTCHAs, manufacture authentication/session state, spoof devices, rotate proxies/accounts to evade limits, or bypass platform access controls. When a source denies access, requires unsupported login/verification, or rate-limits collection, the collector must fail or defer explicitly rather than converting that failure into evidence of zero activity.

The default State workflow is ecosystem/audience oriented rather than person-dossier oriented. Canonical source records retain account identity when a public source provides it, but conversion into a ResearchObservation does not automatically promote every post author into an analytic actor. Actors are added only when the evidence makes them relevant to the research requirement. Runtime credentials are passed separately from project configuration and are redacted from bridge log events; SUGAR does not write them into portable workspace manifests.

External partner/Department imports preserve supplied handling, usage, license, and data-owner caveats as structured provenance even when unrelated unmapped fields are intentionally dropped.

The State workflow is a research methodology and product for the Diplomacy Lab project. It is not a Department of State security authorization, ATO, official intelligence product, procurement approval, or AI certification.

## Repository architecture

The supported implementation lives in `sugar_core/`. Historical pre-package monoliths have been removed from the working tree; Git history remains available if project archaeology is ever needed.

See [`docs/architecture.md`](docs/architecture.md) for module boundaries, frontend/core dependency rules, bridge architecture, and test expectations.

For the State/Diplomacy Lab delivery target, the versioned product contract lives in [`product/requirements/state_product.v1.json`](product/requirements/state_product.v1.json), with rationale and implementation order in [`docs/product/state-product-contract.md`](docs/product/state-product-contract.md). The contract treats Virginia Tech ARC as an optional development integration rather than a State deployment dependency and requires interoperable import/export boundaries for existing Department capabilities.

## Documentation

- [`docs/architecture.md`](docs/architecture.md) — current system architecture and engineering rules
- [`docs/project-workspaces.md`](docs/project-workspaces.md) — persistent project-workspace contract
- [`docs/research-workspace.md`](docs/research-workspace.md) — persistent research workspace and meeting-feedback implementation guide
- [`docs/collector-interface.md`](docs/collector-interface.md) — collector capabilities and normalization contract
- [`docs/importer-interface.md`](docs/importer-interface.md) ? external-data normalization and provenance contract
- [`docs/research-requirements.md`](docs/research-requirements.md) ? research requirements and bounded adaptive search planning
- [`docs/research-requirement-compiler.md`](docs/research-requirement-compiler.md) - deterministic/AI semantic requirement compilation, analyst approval, and strategy-aware planning
- [`docs/handoff-bundles.md`](docs/handoff-bundles.md) ? portable evidence-package handoff and integrity verification
- [`docs/collection-coverage.md`](docs/collection-coverage.md) ? collection success/failure/availability and absence semantics
- [`docs/evidence-lineage.md`](docs/evidence-lineage.md) — claim/evidence/record provenance and contradiction linkage
- [`docs/high-volume-harvest.md`](docs/high-volume-harvest.md) — durable large-scale collection
- [`docs/bilibili-public.md`](docs/bilibili-public.md) — Bilibili public collector
- [`docs/weibo-public.md`](docs/weibo-public.md) — Weibo public collector
- [`docs/wechat-public.md`](docs/wechat-public.md) — WeChat Official Account public-article ingestion
- [`docs/weibo-investigation.md`](docs/weibo-investigation.md) — known-post investigation workflow
- [`docs/weibo-qualification.md`](docs/weibo-qualification.md) — reproducible Weibo acceptance/qualification
- [`docs/research-observations.md`](docs/research-observations.md) — evidence-layer schema
- [`docs/research-map.md`](docs/research-map.md) — analytical map methodology
- [`docs/spatial-overlap.md`](docs/spatial-overlap.md) — reference-network proximity analysis
- [`docs/state-department-workflow.md`](docs/state-department-workflow.md) — State workflow and integrity rules
- [`docs/state-analytic-intelligence.md`](docs/state-analytic-intelligence.md) — structured analytic products
- [`docs/research-intelligence-feedback.md`](docs/research-intelligence-feedback.md) — next-evidence ranking, content lineage, temporal evidence graph, and finding sensitivity
- [`docs/state-agentic-deep-mode.md`](docs/state-agentic-deep-mode.md) — iterative synthesis mode

## Development and contribution

Before opening a pull request:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

CI runs the Python suite on Ubuntu, macOS, and Windows with Python 3.11–3.14 and separately builds/smoke-tests the packaged macOS and Windows applications. The Windows package is built under Python 3.14. The macOS package deliberately embeds Python 3.12 so the frozen application can retain its macOS 13 Ventura deployment floor; that packaging choice does not limit normal SUGAR installs from using Python 3.14. Schema, collector, bridge, workspace, or methodology changes should include regression tests and documentation in the same pull request.

See [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SECURITY.md`](SECURITY.md), and [`CHANGELOG.md`](CHANGELOG.md).

## License and institutional status

SUGAR source code and repository documentation are released under the [Apache License 2.0](LICENSE), except for third-party material that carries its own license. See [`NOTICE`](NOTICE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for attribution and dependency-license information.

SUGAR was developed in connection with Virginia Tech Diplomacy Lab coursework and research. Copyright for this release is identified as **Alejandro Grenier, William Taggart, and contributors from Diplomacy Lab**; Virginia Tech is not identified as the licensor or copyright holder. References to Virginia Tech or the U.S. Department of State describe project context and do not make SUGAR an official product, endorsement, security authorization, or government publication.

Apache-2.0 permits use, modification, and redistribution, including by government, academic, nonprofit, and commercial users, subject to the license terms. The license does not grant rights to third-party platform content, collected research data, or third-party trademarks.

As provided by Section 6 of Apache-2.0, the license does not grant trademark rights in the SUGAR name, logo, or other project marks beyond reasonable use needed to describe the origin of the software and reproduce required notices.

### X historical searches

Set a start date and end date in the research plan to search older X posts. SUGAR automatically selects full-archive search for dates beyond the recent seven-day window. This requires full-archive access on your X API account; SUGAR does not silently fall back to recent results if access is denied. Dates use UTC, and a date-only end includes that day up to the currently searchable time. Existing collection limits still apply.

### Multilingual search queries

In **Edit the plan → Basics → Search query languages**, choose **Automatic multilingual**, **Choose languages**, or **Original terms only**. Automatic uses the geography or post-language filter; without either, it tries Arabic, Spanish, French, and Chinese. The post-language filter remains separate from query generation and result translation.

AI interpretation generates query variants with the configured planning provider. Without one, coverage depends on the built-in glossary. For an existing plan, save the options, then use **Rebuild plan** and review the proposed searches before saving. Enabled queries are balanced across languages within the existing query budget; increase the limit to cover more languages. Multilingual terms improve discovery but do not guarantee equal result counts across languages.

### Default search platforms

“Search all platforms” excludes Bilibili, Wikipedia, News (GDELT), and Weibo. To include any of them, open **Edit the plan → Basics → Platforms → Choose platforms**, select the desired sources, and save. Explicitly selected sources remain available, subject to their usual credentials and search capabilities.
