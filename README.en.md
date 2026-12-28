# dsh-mem0

[中文](README.md) | English

A hot-pluggable [dsh](https://github.com/deepseek-ai/deepseek-harness) (DeepSeek
Harness) plugin for reading and writing memories on a
[self-hosted mem0](https://github.com/mem0ai/mem0) instance: the host Agent
talks to your own mem0 REST server directly through the `mem0_*` tools (new
OSS build, `mem0/mem0-api-server`, dashboard included, `X-API-Key` auth,
endpoints have no `/v1` prefix).

Mounted via `dsh plugin add link:<this-directory>` — no dsh source changes.
No sidebar UI, but it does ship a browser half: a configuration page at
**Settings → Plugins → the dsh-mem0 row → Configure** that edits the settings
below.

## Tools

| Tool | Endpoint | Description |
|---|---|---|
| `mem0_add` | `POST /memories` | Store memories (a string or a message array; attributed by `defaultUserId` / `defaultAgentId`) |
| `mem0_search` | `POST /search` | Semantic search with relevance scores |
| `mem0_get` | `GET /memories` / `GET /memories/{id}` | List (filtered by identifiers) or fetch one |
| `mem0_update` | `PUT /memories/{id}` | Update a memory's text / metadata / expiration |
| `mem0_delete` | `DELETE /memories/{id}` / `DELETE /memories` | Delete one; bulk delete needs `confirm: "DELETE ALL"` + admin |
| `mem0_history` | `GET /memories/{id}/history` | Edit history of one memory |
| `mem0_reset` | `POST /reset` | Wipe everything (needs `confirm: "RESET"` + admin) |
| `mem0_status` | `GET /auth/setup-status` + `GET /configure` | Health / auth / configuration check (never prints the apiKey) |

## Install

First make sure you install into the profile you actually run — **installing
into the wrong profile means the plugin never loads, silently**. The desktop
GUI runs the `desktop` profile:

```sh
# Desktop (Electron GUI): confirm from the profiles path in the process command line
dsh plugin --profile desktop add link:/path/to/dsh-mem0

# Or the CLI / web profile
dsh plugin --profile web add link:/path/to/dsh-mem0
```

The available sources:

```sh
# Option 1: straight from GitHub (no publish step, recommended for users)
dsh plugin --profile desktop add github:orangeshinee/dsh-mem0

# Option 1 (pinned version): v* tag on GitHub Releases, built by CI
dsh plugin --profile desktop add github:orangeshinee/dsh-mem0#v0.3.0

# Option 2: from npm after publishing (maintainer runs npm publish once)
npm publish   # maintainer
dsh plugin --profile desktop add dsh-mem0

# Option 3: local development (link style)
dsh plugin --profile desktop add link:$(pwd)

# Restart dsh after installing
```

`@deepseek-ai/schemastery` is the only runtime dependency, so `dsh plugin add`
installs it with the package (profiles default to `autoInstallPeers:false`, so
peerDependencies are not installed). `@deepseek-ai/dsh-settings` is type-only and
lives in `devDependencies`; the host's own settings service provides it at
runtime.

## Release

Pushing a `v*` tag triggers CI (`.github/workflows/release.yml`) to build and
publish a GitHub Release automatically: `pnpm build` → four offline smoke tests
→ the `npm pack` artifact (`dsh-mem0-<version>.tgz`) is attached to the
Release, with auto-generated changelog.

```sh
git tag v0.3.0 && git push origin v0.3.0
```

The tag version must equal the `version` in `package.json` (CI fails
otherwise). If the repository has an `NPM_TOKEN` secret set, the same run also
publishes to npm (`npm publish`); without it that step is skipped and the
GitHub Release still happens.

## Configuration

Configuration entry point: **Settings → Plugins → the dsh-mem0 row →
Configure** (or the config section of the plugin row in the profile's patch
layer):

| Key | Default | Description |
|---|---|---|
| `baseUrl` | `http://127.0.0.1:8888` | Self-hosted mem0 address (no trailing slash, no `/v1`) |
| `apiKey` | empty | `m0sk_...` from the dashboard's API Keys, the legacy `ADMIN_API_KEY`, or a JWT |
| `authType` | `apiKey` | `apiKey` / `adminKey` / `jwt` / `none` |
| `defaultUserId` | `HeTony` | Owner used when a tool call does not specify `user_id` |
| `defaultAgentId` | `dsh-agent` | Agent used when a tool call does not specify `agent_id` |
| `timeoutMs` | `15000` | Per-request timeout |
| `announceToAgent` | `true` | Announce the plugin to agents in the system prompt |
| `enabled` | `true` | Master switch |

Settings are persisted by the dsh settings provider; changes to `baseUrl` /
`apiKey` / the default identifiers apply immediately, no restart needed.

> The configuration page is served by the browser half (`client/client.cjs`)
> and reads/writes the settings through the plugin-owned
> `/api/dsh-mem0/config` route (`src/settings-routes.ts`) — the harness's
> settings wire only exposes namespaces on its own allowlist, which a plugin
> cannot extend. `apiKey` is marked `role('secret')` in the schema: the route
> only sends a "configured / not configured" flag, the key literal never
> reaches the browser. After changing host-side code (`src/`) you must
> `pnpm build` and restart dsh; a change to `client/client.cjs` alone only
> needs a page refresh.
>
> Slot note: dsh 0.2's plugin-configuration entry point is `plugins.row.config`
> (keyed `<package name>#<row id>`); the row only grows a Configure control once
> this is registered. The old `settings.plugin.item` slot used by 0.1.x was
> removed in 0.2.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| After a dsh upgrade the plugin is marked incompatible or does not load at all | dsh 0.4 checks `engines.dsh` first (this plugin declares `^0.4.0-rc.1`). The app upgrade may also remove `dsh-mem0` from the desktop profile's `dsh.profile.bundles`: re-enable/reinstall it on the Plugins page, or let `plugin_manager` install it back into the `desktop` profile |
| Installed, but **no `mem0_*` tools at all** | Usually the wrong profile. The desktop GUI runs `desktop`, not `web`: check with `dsh plugin --profile desktop list`. Installing into the wrong profile fails **completely silently**. Restart dsh afterwards |
| dsh-mem0 shows up on the Plugins page but there is **no Configure entry** | dsh 0.2 configures plugins through the `plugins.row.config` slot (keyed `<package name>#<row id>`). Make sure the row `id` in `cordis.patch.yml`, the namespace in `src/config.ts` and the key in `client/client.cjs` all agree (they are all `dsh-mem0` here) |
| A tool call fails with `... .replace is not a function` | dsh 0.2 hands `.volatile()` config fields a `Volatile<T>` reference rather than a bare value, so they must be read with `.get()`. This plugin unwraps them in `resolveConfig`; keep that logic if you touch it |
| `mem0_status` reports `auth: not authenticated` | No `apiKey` configured. Set the `m0sk_...` key from the dashboard on the configuration page |
| Tools report a connection failure | Wrong `baseUrl`. Check host and port, and do **not** add a `/v1` prefix (the OSS build has none) |
| First call times out | The mem0 dependency chain (LLM / embedder) is slow when cold; retry, or raise `timeoutMs` |

## Development

```sh
pnpm typecheck   # tsc --noEmit
pnpm build       # outputs lib/ (ESM, sources in src/)
```

The build output is multi-file ESM (`tsc`); `@deepseek-ai/schemastery` is the
only runtime dependency. `@deepseek-ai/dsh-*` packages are type-only references
and are provided by the host at runtime.

For agent-oriented development notes (code map, platform traps, security red
lines), see [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
