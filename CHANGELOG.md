# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.1] - 2026-12-02

- Verify plugin startup with DeepSeek Harness `0.2.2-rc.5` and run the offline test suite.
- Document the verified DSH runtime for this compatibility release.

## [1.3.0] — 2026-10-01

**Renamed** from `@samebits/dsh-web-search-openrouter` to `dsh-web-search-gateway`,
and the repository moved to `vitas/dsh-web-search-gateway` with it. The plain npm
name `dsh-web-search-openrouter` was already taken by another package, which is
why the earlier releases lived under a scope — and a scoped name is exactly what
nobody finds when they search for a web-search plugin. The package name, the
repository and the install command all changed; the plugin row id
`web-search-openrouter` did not, so existing configuration keeps working.

## [1.2.0] — 2026-09-30

The settings form now sits on the plugin's own page, the way the shipped plugins
do it: opening Plugins → `dsh-web-search-gateway` shows the fields
immediately. Previously the form lived on the row's own page, one click further
in behind a **Configure** control that nothing in the list announced.

### Changed

- Register the form in `plugins.bundle.config`, keyed by package name, the slot
  the plugin manager draws inline on the package page. `plugins.row.config` is
  kept alongside it, so DSH 0.1.7 — which knows only that slot — still gets a
  form rather than none.

## [1.1.0] — 2026-09-30

Supports both settings models: DSH 0.1.7 (Plugins row pages) and DSH 0.1.5
(the `web-search-openrouter` page under Settings). No configuration change is
needed on either version — the same `cordis.patch.yml` entry keeps working.

### Added

- Row-configuration page for DSH 0.1.7, which replaced `settings.plugin.item`
  with the keyed `plugins.row.config` slot. A row's own `Config` is its settings
  section there, so the form is registered against
  `web-search-openrouter#web-search-openrouter`.
- `summary` locale key (en/zh/ru) for the row description DSH 0.1.7 renders
  where the package carries none.

### Fixed

- **DSH 0.1.7: the settings form is reachable again.** The entry was missing
  from the Plugins page entirely — no Configure control and no namespace — and
  it is the *volatile* part of a `Config` schema that 0.1.7 projects a form
  from. Every field is now marked `.volatile()`, which is inert on 0.1.5, whose
  `schemastery` (3.18.2) has no such method.
- **DSH 0.1.7: the configured endpoint and model reach the search again.** 0.1.7
  hands each volatile field to `apply` as a live accessor (`config.model.get()`)
  rather than a value. Read as a scalar it looks like an absent field, so every
  row silently fell back to the schema defaults and searches went to
  `openrouter.ai` whatever the patch said. Values are read through the accessor
  now, which also makes a settings edit reach the next search without a restart.
- DSH 0.1.7 removed `ctx.settings.installSection` and `ctx.settingsScope`. The
  imperative registration is guarded on the method being present, so it is
  skipped rather than throwing where the seam is gone.

## [1.0.0] — 2025-09-24

First public release. Published to npm as
[`dsh-web-search-gateway`](https://www.npmjs.com/package/dsh-web-search-gateway).

### Added

- `ctx.web` search provider (`id: openrouter`) that runs the built-in
  `web_search` tool server-side on an OpenRouter-compatible Responses gateway.
- Three request protocols: `openai` (`tools: [{ type: 'web_search' }]`),
  `openrouter` (`openrouter:web_search` server tool with `parameters`), and the
  deprecated `plugin` shape (`plugins: [{ id: 'web' }]`).
- Response parsing for `web_search_call.action.sources[]`,
  `openrouter:web_search.action.sources[]`, and `url_citation` annotations —
  including snippets sliced from the cited span when no excerpt is supplied.
  Sources are deduplicated by URL with missing fields merged across sightings.
- `web-search-openrouter` settings namespace, editable from the Plugins settings
  tab, with live reload through the settings scope. English, 中文 and Русский
  copy dictionaries.
- Settings card with per-field override markers and reset, a write-only API-key
  row backed by the DSH credential store, and a **Test search** button that runs
  one real query through the saved configuration.
- Loopback routes `POST /web-search-openrouter/test` and
  `GET|POST /web-search-openrouter/credential`.
- Per-search credential resolution through `ctx.credentials`, falling back to the
  launching process environment.
- Routable failures (`WEB_PROVIDER_CREDENTIAL_MISSING`, `WEB_ABORTED`,
  `WEB_PROVIDER_ERROR`), including a distinct error when the gateway answers
  without running a server-side search.
- 34 offline tests (`node --test`) plus an opt-in live smoke test.
- Bundle patch (`dsh.bundle.patch`) that points the web seam at this provider and
  composes the provider row, so `dsh plugin add` is the whole installation.
- GitHub Actions CI: host syntax check, client typecheck, locale parity, unit
  tests, committed-bundle freshness, and `npm pack` inspection.

[1.1.0]: https://github.com/vitas/dsh-web-search-gateway/releases/tag/v1.1.0
[1.0.0]: https://github.com/vitas/dsh-web-search-gateway/releases/tag/v1.0.0
