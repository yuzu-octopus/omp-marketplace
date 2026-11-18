# Yuzu's Plugins

Plugins by Yuzu Octopus to solve daily issues and enhance the omp experience. One `add`, then install any plugin by name:

```sh
omp plugin marketplace add https://github.com/yuzu-octopus/omp-marketplace
omp plugin install <name>@yuzus-plugins
omp plugin doctor
```

## omp-agent-chatroom

In-process multi-agent chatroom: claim board, bounded chat, blocking waits. Pure TypeScript, no build step — works right after install.

```sh
omp plugin install omp-agent-chatroom@yuzus-plugins
```

Source: [`omp-chatroom`](https://github.com/yuzu-octopus/omp-chatroom) (`plugin/`).

## omp-stats-tui

Fullscreen local usage-stats panel for omp: twelve screens, charts, request inspector. The catalog ships `dist/index.js` and `dist/data-worker.js`, so install works without a clone or a build:

```sh
omp plugin install omp-stats-tui@yuzus-plugins
```

Restart the session after installing or upgrading (extension modules load once per session tree). Verify with `omp plugin doctor` or `omp plugin list`.

| Plugin | What | Source |
|---|---|---|
| `omp-agent-chatroom` | In-process multi-agent chatroom: claim board, bounded chat, blocking waits | [`omp-chatroom`](https://github.com/yuzu-octopus/omp-chatroom) (`plugin/`) |
| `omp-stats-tui` | Fullscreen local usage-stats panel: twelve screens, charts, request inspector | [`omp-stats-tui`](https://github.com/yuzu-octopus/omp-stats-tui) (repo root, built `dist/` tracked for installs) |

Adding a plugin = one catalog entry with a `git-subdir` source. Each plugin repo stays independent (own versioning, CI, license).
