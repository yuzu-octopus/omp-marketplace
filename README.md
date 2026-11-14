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

Fullscreen local usage-stats panel for omp: twelve screens, charts, request inspector. Ships a `dist/` bundle built from source, so **build once after install** (the marketplace installer copies the tree as-is and never builds):

```sh
omp plugin install omp-stats-tui@yuzus-plugins
# find the cached copy (version-keyed path):
omp plugin list  # or: ls ~/.omp/plugins/cache/plugins/ | grep stats-tui
cd ~/.omp/plugins/cache/plugins/yuzus-plugins___omp-stats-tui___<version>
bun install --frozen-lockfile && bun run build
```

Then restart the session (extension modules load once per session tree) and verify with `omp plugin doctor`. Re-run the build after every `omp plugin upgrade omp-stats-tui@yuzus-plugins` — upgrades replace the cached copy.

| Plugin | What | Source |
|---|---|---|
| `omp-agent-chatroom` | In-process multi-agent chatroom: claim board, bounded chat, blocking waits | [`omp-chatroom`](https://github.com/yuzu-octopus/omp-chatroom) (`plugin/`) |
| `omp-stats-tui` | Fullscreen local usage-stats panel: twelve screens, charts, request inspector | [`omp-stats-tui`](https://github.com/yuzu-octopus/omp-stats-tui) (repo root, needs `bun install && bun run build` after install) |

Adding a plugin = one catalog entry with a `git-subdir` source. Each plugin repo stays independent (own versioning, CI, license).
