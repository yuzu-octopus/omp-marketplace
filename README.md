# Yuzu's Plugins

Plugins by Yuzu Octopus to solve daily issues and enhance the omp experience. One `add`, then install any plugin by name:

```sh
omp plugin marketplace add https://github.com/yuzu-octopus/omp-marketplace
omp plugin install omp-agent-chatroom@yuzus-plugins
omp plugin doctor
```

| Plugin | What | Source |
|---|---|---|
| `omp-agent-chatroom` | In-process multi-agent chatroom: claim board, bounded chat, blocking waits | [`omp-chatroom`](https://github.com/yuzu-octopus/omp-chatroom) (`plugin/`) |

Adding a plugin = one catalog entry with a `git-subdir` source. Each plugin repo stays independent (own versioning, CI, license).
