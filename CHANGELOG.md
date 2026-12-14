# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - Unreleased

### Added

- Clickable **ACTIONS** panel below VIEW in the fullscreen sidebar, backed by
  our `lixxbox/pi-ui-extension` fork. Defaults are `+ New` (`/new`), `Copy`
  (`/copy`) and `Msg` (`/copy-message latest`, shown when `pi-copy-message` is
  loaded). Additional slash commands can be added in
  `~/.pi/agent/pi-ui-extension/actions.json`; clicks dispatch commands directly
  without extra input or an LLM request.
- `pi-copy-message` as a dependency, loaded by the `pi` manifest, so
  `/copy-message` and `/copy-user` ship with the package.

### Changed

- `pi-ui-extension` now comes from the `lixxbox/pi-ui-extension` fork (v1.30.1
  codebase) instead of `npm:pi-ui-extension@1.20.5`, keeping the ACTIONS panel
  out of `node_modules` and update-safe.
- Bumped `@earendil-works/pi-ai` and `@earendil-works/pi-coding-agent` dev
  dependencies to `^1.10.0` to match Pi 1.10.0.

### Fixed

- Removed the duplicate global `npm:pi-ui-extension` (v1.30.1) and manual
  `npm:pi-copy-message` package entries, which loaded a second sidebar and
  triggered the `Ctrl+Shift+O` shortcut conflict. Both now load exactly once
  through this package.

## [0.1.0] - Unreleased

### Added

- Personal fork of `pi-package-template`: metadata, README, AGENTS.md and license
  adapted to this repo; template demo skill and prompt template removed.
- `/pick` command as a reference implementation of `ctx.ui.custom()` with a
  `SelectList`.
- `themes/setup.json` with the full set of 51 color tokens (based on the
  template theme).
- `pi-ui-extension` as an npm dependency: fullscreen sidebar with SESSIONS, CTX
  and VIEW panels, `/sessions-manager`, `/tool-view` and the directory/branch
  footer. Bumped the `@earendil-works/pi-*` dev dependencies to `^1.6.0` because
  the extension requires Pi >= 1.5.0.
- `ws` as a direct dependency. It is not used by our own code: the `web-browser`
  skill's scripts import it (`scripts/cdp.js`), but that repo does not run an
  `npm install` for its nested `scripts/package.json`. Depending on it here makes
  Node resolve it from this package root, so the skill keeps working after
  `pi install` re-clones the dependency tree.
- `skills/grill-lixxbox/`: a `/grill-lixxbox` skill that interviews you
  relentlessly about a plan until you reach shared understanding, then offers to
  turn the result into a PRD. Registered `skills` in the `pi` manifest and in
  `files`.

### Changed

- Updated dependencies: `mattpocock-skills` to upstream `fe3b143`,
  `@earendil-works/pi-ai` and `@earendil-works/pi-coding-agent` to `^1.7.0`
  (matching the installed pi), `@biomejs/biome` to `^2.6.9` and `typebox` to
  `^1.4.7`. `pi-stuff` and `agent-stuff` were already at upstream `master`.
- `biome.json`: migrated to the 2.6 schema (`rules.preset` instead of
  `rules.recommended`) and excluded `**/*.md`, because biome 2.6 formats
  Markdown by default and would have reflowed the README, AGENTS.md and the
  `SKILL.md` files.

### Fixed

- `pi install git:github.com/lixxbox/pi-setup` failed with `EALLOWGIT` under
  npm 12, which defaults `allow-git` to `none`. Added a committed `.npmrc` with
  `allow-git=root` so plain `npm install` accepts the `github:` dependencies.

### Removed

- Template demo code: `hello` tool, `/hello` command and the noisy
  `session_start` notification.
- `.agents/skills/pi-init` — the template initialization checklist, superseded
  by the adapted README/AGENTS.md.
- `pi-share` skill: session transcripts are not shared from this setup, so
  loading them is dead weight. `agent-stuff` stays as a dependency for the
  `web-browser` and `github` skills.
