# @kulebbb/dsh-git-tree

[中文](README.md) · English

A right-sidebar plugin for the DSH desktop app (DeepSeek Harness.app): it draws the git commit/branch DAG of **the project that belongs to the current session** in a right-sidebar tab. It uses the same tab mechanism as Files, Browser, and Terminal — expand the right sidebar → click "+" to open the start page → click the "Git commit graph" card, or press `⌘⇧G` (`Ctrl+Shift+G` on Windows / Linux).

You do not need to pick a project: the panel follows the session's working directory, and switching sessions switches projects. Each session's right-sidebar layout is independent (if you opened it in a session, it appears in that session).

> **Platform support**: from **v0.7.0** onward this plugin supports the **DSH desktop app** only, and no longer supports `dsh web`. From **v0.7.4** the package declares `engines.dsh: ^0.3.0-rc.1`; use 0.7.3 for older DSH releases.
>
> This plugin is community-maintained and is not an official DeepSeek component.

Repository: <https://github.com/kulebbb/dsh-git-tree> · npm: <https://www.npmjs.com/package/@kulebbb/dsh-git-tree>

This package is a **bundle**: `dsh.bundle.patch` points at the shipped `cordis.patch.yml`, so the DSH desktop "Plugins" page can install, enable, and uninstall it directly — you do not need to hand-edit the profile's `cordis.patch.yml`.

Version history is in [CHANGELOG.md](https://github.com/kulebbb/dsh-git-tree/blob/main/CHANGELOG.md).

## Screenshot

![Git commit graph in the DSH desktop right sidebar](assets/sidebar-graph.png)

## Install (desktop)

The Git install address is `github:kulebbb/dsh-git-tree`. To pin a commit, write `github:kulebbb/dsh-git-tree#<40-char-commit>`. The `lib/` directory in the repo is the runtime entry (committed JavaScript, not TypeScript awaiting compilation); there is no `build` / `prepare`. Installing from Git does not compile, and you do not need to enable `allowBuilds` for this package in the profile's `pnpm-workspace.yaml`.

The public npm package name is `@kulebbb/dsh-git-tree` (maintained by this repository; **from 0.7.0** it is the desktop-only version; 0.4.0 and earlier are rejected by the Plugins page as "not a bundle"). The unscoped `dsh-git-tree` is a package by a different author — do not install that one.

The desktop app exclusively owns the profile named `desktop`. A standalone `dsh` CLI (verified against `@deepseek-ai/dsh@0.2.2-rc.1`) will refuse that name outright: `profile "desktop" is managed exclusively by the Electron application`. Do not `pnpm add` into `~/.dsh/profiles/desktop`, and do not start or stop the app with the CLI. Install, update, and uninstall from the "Plugins" page:

1. Open the "Plugins" page in the sidebar → Install, and enter either of the following:
   - Git: `github:kulebbb/dsh-git-tree` (you can also paste `https://github.com/kulebbb/dsh-git-tree`; use this when changes have not been published yet)
   - npm: `@kulebbb/dsh-git-tree`
2. After installation, **restart DeepSeek Harness** as prompted (the desktop app has no HMR; the new plugin takes effect after a restart).
3. After restart, expand the right sidebar → click "+" to open the start page → click the "Git commit graph" card.

For your own profiles whose name is not `desktop`, you can install into the bundle layer with the official CLI (the UI still only appears in the desktop right sidebar; `dsh web` does not support this plugin):

```sh
dsh plugin --profile <profile> add github:kulebbb/dsh-git-tree
```

You can also install it with the agent's `plugin_manager` tool: `action: install_bundle`, with `target` set to `github:kulebbb/dsh-git-tree` or `@kulebbb/dsh-git-tree`.

**Update and uninstall**: a registry install can be updated in place on the "Plugins" page (open the bundle page → Versions section → "Update to x"). A GitHub install (without a pinned commit) or a local `link:` install has no Versions section, so updating means reinstalling from the "Plugins" page. Uninstall is also there; if it says you need to stop DSH first, quit the app as prompted. To use the panel's "Update" shortcut, install from npm.

## Usage

The status bar at the top of the panel shows the project name, branch, ahead/behind counts, and the local and remote HEAD. Hovering a commit row shows the full commit message and the diff stats, and overlong subjects are truncated with an ellipsis so the graph never grows a horizontal scrollbar.

API, payload, and the status-bar and tooltip implementation details are in [docs/api.en.md](https://github.com/kulebbb/dsh-git-tree/blob/main/docs/api.en.md).

## New-version notice

Opening the Git panel **checks npm on demand** (the first open triggers it; a success is cached for 1 hour, a failure for 5 minutes; it does not block the panel, and a failed check is explained only inside the popover):

- A version entry stays on the right of the status bar (e.g. `v0.7.3`; it collapses to a 24px icon in a narrow panel). Opening it shows the install source, the last check time, and a permanent "Check for updates".
- Only a "registry install saved under this package's own name + a newer stable version + that version declares `dsh.bundle` + not deprecated" shows "↑ vX". Clicking "Update" opens this bundle's page on the DSH Plugins page; use "Update to x" in its Versions section. The plugin manager performs the swap, the rollback on failure, and the hot update.
- Git installs (pinned or not) and local directory installs are never highlighted: the popover explains why quick update is unavailable and offers "Open Plugins" / "Open npm". To use one-click updates from a GitHub install, switch to npm as described in [docs/upgrade.en.md](https://github.com/kulebbb/dsh-git-tree/blob/main/docs/upgrade.en.md).
- The panel never downloads, installs, or edits the profile, and exposes no install/update write API. On an older DSH without the `pluginNavigation` service, "Update" falls back to opening the npm page in a new tab.

## Upgrading from older versions

To upgrade from v0.4.0 (a hand-edited `cordis.patch.yml` in the profile), delete the old `insert git-tree` row before installing 0.7.4 from the Plugins page — otherwise the same id comes from two layers. v0.5.0 / 0.6.0 only need a reinstall. If it was installed in a `dsh web` profile, remove it from 0.7.0 onward (`pnpm remove`, and clean the patch or `dsh.profile.bundles` according to how it was installed). Do not click the Update button that shipped with v0.4.0. Step-by-step notes, including the YAML to delete, are in [docs/upgrade.en.md](https://github.com/kulebbb/dsh-git-tree/blob/main/docs/upgrade.en.md).

## 🤖 One-shot install for agents

Copy **either** of the prompts below (Chinese or English) to your AI assistant (DeepSeek / Claude / Cursor, etc.), and it will complete the install. To also install [dsh-vision](https://github.com/kulebbb/dsh-vision), send both plugins' prompts together and the assistant will do them in sequence.

**Chinese**

```text
你是一个安装助手。请帮我把 DSH（DeepSeek Harness）桌面端插件 @kulebbb/dsh-git-tree 安装到桌面端 profile（desktop）。

【背景】
@kulebbb/dsh-git-tree 是一个 bundle：自带 cordis.patch.yml，会在 DSH 右侧栏注册一个「Git 提交图」标签页（与文件、浏览器、终端同级），打开后展示当前会话所属项目的 git 提交/分支图。无第三方运行时依赖，仅支持 DSH 桌面端（不支持 dsh web）。

【安装步骤】
1. 先检查桌面端 profile 的 cordis.patch.yml：如果里面已有 id 为 git-tree 的插入行（v0.4.0 的老装法），先删掉那段再继续，否则同一 id 会有两条来源。
2. 优先使用 plugin_manager 工具的 install_bundle，target 填 github:kulebbb/dsh-git-tree 或 @kulebbb/dsh-git-tree（未发版时用 Git 地址）。
3. 如果没有 plugin_manager 工具或调用被拒绝，告诉我用侧边栏「插件」页安装，并说明步骤。
4. 不要手工编辑桌面端 profile 的 package.json 或 cordis.patch.yml，也不要在 profile 目录里跑 pnpm——桌面端的 profile 由 App 独占管理。

【验证】
- 安装结果里 application 为 applied 或 restart-required；restart-required 时需要重启 DeepSeek Harness。
- 重启后：展开右侧栏 → 点「＋」→ 点「Git 提交图」卡片，面板展示当前会话项目的提交/分支图。

【异常处理】
- 任何错误把完整信息原样转达给我，不要自行改配置或换方案。
- 需要我确认的信息先问我，再继续。
```

**English**

```text
You are an installation assistant. Install the DSH (DeepSeek Harness) desktop plugin @kulebbb/dsh-git-tree into the desktop profile.

[Context]
@kulebbb/dsh-git-tree is a bundle: it ships its own cordis.patch.yml and registers a "Git commit graph" tab in the DSH right sidebar (alongside Files, Browser and Terminal) that renders the commit/branch graph of the current session's project. No third-party runtime dependencies. Desktop app only — `dsh web` is not supported.

[Install]
1. First check the desktop profile's cordis.patch.yml: if it already has an insert row with id git-tree (the v0.4.0 setup), delete that block first — otherwise the same id comes from two layers.
2. Prefer the plugin_manager tool with action install_bundle and target github:kulebbb/dsh-git-tree or @kulebbb/dsh-git-tree (use the Git target for unreleased changes).
3. If plugin_manager is unavailable or refused, tell me to install it from the sidebar Plugins page and give the steps.
4. Do not hand-edit the desktop profile's package.json or cordis.patch.yml, and do not run pnpm in the profile directory — the desktop app owns its profile.

[Verify]
- The install result reports application applied or restart-required; when it is restart-required, restart DeepSeek Harness.
- After restart: expand the right sidebar, click "+", and choose the "Git commit graph" card; the panel shows the current session project's commit/branch graph.

[On errors]
- Relay the full error verbatim; do not improvise config changes or fall back to other approaches.
- Ask me before continuing whenever you need information I have not provided.
```

## Security

Graph runs git only inside the workspace the host records for the current session. The root comes from `ctx.workingDirectory.get(session)` first (so it follows a session that changes directory mid-session), then from the `path` of the `ctx.workspaceRegistry.list()` record whose `sessionIds` include that session, and finally from `ctx.sessions.get(sessionId).header.cwd`. Both `cwd` and the root are passed through `realpath`. The result must equal the root or sit under it, using a path-boundary check so `/a/b` does not admit `/a/bc`. A path that is outside, missing, or that escapes through `..` or a symlink returns `400` + `invalid-cwd`. Keep the web server bound to the loopback address (default `127.0.0.1`); do not expose it to the network with `--host 0.0.0.0`.

## Structure

| File | Role |
|---|---|
| `lib/index.js` | Node half: registers `GET /git-tree/graph?session=&cwd=&n=` and `GET /git-tree/update/status` on the webserver. Both routes call `ctx.connection.admit()` first; graph `cwd` stays inside the current session workspace. Read-only, does not write the profile |
| `lib/client.js` | Browser half: registers the right-sidebar tab type (`git-tree`) + start-page card + SVG commit graph (`__ModuleLoader__` bundle) |
| `lib/git.js` / `lib/parse.js` | Process invocation and a pure parser |
| `lib/update.js` | Install-source classification, version comparison, npm registry lookup and cache |
| `cordis.patch.yml` | Bundle patch: inserts this package as the `git-tree` loader |
| `locale/*.json` / `icon.svg` | Title, description, and icon shown on the Plugins page |
| `docs/decisions/` | Architecture decision records (including the "desktop only" decision) |
| `test/` | `node --test` unit tests + fixture-repo scripts (repo only; not published with the npm package) |

## Tests

```sh
node --test          # from the repository root; zero dependencies, runs with system node
```

## License

[MIT](LICENSE)
