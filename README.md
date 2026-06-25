# qirabot Claude Code plugins

A lightweight [Claude Code](https://code.claude.com) plugin marketplace for
Qirabot. Adding it downloads only this small catalog; installing the plugin
fetches **only** the `plugins/qirabot/` subdirectory of the SDK (via a
`git-subdir` source), so you never clone the whole [`qirabot-python`](https://github.com/qirabot/qirabot-python)
repo.

## Install

```text
/plugin marketplace add qirabot/claude-plugins
/plugin install qirabot@qirabot
```

After install the skill is available as `/qirabot:qirabot`, and Claude invokes it
automatically when a task involves automating, testing, or scraping a UI (web,
Android, iOS, desktop, or games).

The `qirabot` Python package is installed at runtime by the skill's own
`scripts/preflight.py` — there is nothing to `pip install` up front.

## Versioning

By default this marketplace tracks the SDK repo's `main` branch
(`plugins[0].source.ref` in
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)), so every
commit to `main` is a new version. Users pick up changes with
`/plugin marketplace update` followed by `/plugin update qirabot@qirabot`.

For a pinned/stable channel, change `source.ref` to a release tag
(e.g. `"v1.5.9"`) — the SDK already tags every release `vX.Y.Z` — and bump it when
you cut a new release.
