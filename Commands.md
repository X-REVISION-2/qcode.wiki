This reference is for the published [`@xr2/qcode` npm package](https://www.npmjs.com/package/@xr2/qcode). It requires an Apple silicon Mac and Node.js 18 or newer.

## Install, update, and remove

| Task | Command |
| --- | --- |
| Install globally | `npx @xr2/qcode@latest install` |
| Run without a global install | `npx @xr2/qcode@latest` |
| Check the installed version | `qcode --version` or `qcode -v` |
| Update to the latest release | `npm install --global @xr2/qcode@latest` |
| Remove the global package | `npm uninstall --global @xr2/qcode` |

The packaged launcher handles updates and removal through npm. The underlying CLI help still lists `upgrade`, `update`, and `uninstall`.

## Terminal CLI

Run `qcode` from your project directory, or pass a path with `qcode /path/to/project`. Use `qcode --help` for the command list and `qcode <command> --help` for arguments and flags.

| Command | Use |
| --- | --- |
| `[directory]` | Open the full terminal UI. Use `--continue` (`-c`), `--session` (`-s`), or `--prompt` to start with session context. |
| `mini` | Open the compact interactive UI. |
| `run` | Send a prompt from the terminal. Use `--model provider/model`, `--agent`, or `--format json` to control the run. |
| `models`, `stats` | List models or inspect usage statistics. |
| `auth login` | Connect an integration. |
| `auth list`, `auth logout`, `auth switch` | List connections, sign out, or select a saved account. |
| `auth export`, `auth import` | Move stored credentials between installations. Exported data contains secrets. |
| `session list`, `session delete`, `session export`, `session import` | Manage saved sessions. Use `session export --sanitize` when preparing a transcript to share. |
| `mcp list`, `mcp add`, `mcp auth`, `mcp logout` | Manage MCP servers and their connections. |
| `plugin list`, `plugin add`, `plugin check`, `plugin update`, `plugin remove` | Manage server plugins. |
| `serve` | Start an HTTP server. See [API Usage](API-Usage). |
| `service start`, `service status`, `service restart`, `service stop` | Manage the background server. |
| `service get`, `service set`, `service unset` | Read, change, or remove a background service setting. |
| `reload` | Reload configuration on the running server. |
| `machine add`, `machine list`, `machine remove`, `pair` | Manage paired machines and pairing. |
| `api` | Call a server API operation by ID, or by HTTP method and path. |
| `acp` | Start an Agent Client Protocol server for an editor or other client. |
| `debug agents`, `debug config`, `debug heap-dump`, `debug paths` | Inspect agents, configuration sources, server memory, or local storage paths. |

Where supported, `--standalone` starts an isolated server and `--server URL` connects to an existing one. [CLI command definitions](https://github.com/X-REVISION-2/qcode/blob/dev/packages/cli/src/commands/commands.ts)

## Terminal UI slash commands

Type these commands into the qcode prompt. Type `/` to see commands available in the current view. Some commands appear only inside a session or with a compatible model, plugin, or server.

| Task | Commands |
| --- | --- |
| Sessions and workspaces | `/sessions` (aliases `/resume`, `/continue`), `/new`, `/clear`, `/open` (aliases `/projects`, `/project`), `/cd`, `/worktrees` |
| Session navigation | `/timeline`, `/find`, `/rename`, `/fork`, `/compact`, `/copy`, `/export` |
| Review changes | `/diff`, `/undo`, `/redo` |
| Models and connections | `/models`, `/mhelp`, `/mlx`, `/connect` (aliases `/login`, `/auth`), `/variants` (aliases `/thinking`, `/effort`), `/speed` (alias `/fast`), `/usage` |
| Agents and extensions | `/agents`, `/skills`, `/mcps`, `/plugins`, `/btw` |
| Interface | `/editor`, `/terminal`, `/themes`, `/settings`, `/help`, `/exit` (aliases `/quit`, `/q`) |
| Service and diagnostics | `/status`, `/stats`, `/debug`, `/reload`, `/restart`, `/update`, `/highlights`, `/pair` (alias `/web`) |

`/mhelp` opens model guidance. `/mlx` searches the MLX catalog and downloads weights. `/models` chooses an inference model. In the MLX catalog, **Enter** downloads, **Ctrl+X** cancels, and **Ctrl+R** retries search. Project commands and plugins can add entries to the picker. [TUI command source](https://github.com/X-REVISION-2/qcode/blob/dev/packages/tui/src/app.tsx) · [Custom commands](https://github.com/X-REVISION-2/qcode/blob/dev/services/site/src/docs/content/commands.mdx)

## Commands in the Electron development build

The qcode Electron development build exposes `/models`, `/mhelp`, and `/mlx`. Its composer also includes `/agent`, `/compact`, `/connect`, `/export`, `/fork`, `/mcp`, `/new`, `/open`, `/redo`, `/reload`, `/rename`, `/speed`, and `/undo` where applicable. The native companion client has its own command interface. [Electron composer source](https://github.com/X-REVISION-2/qcode/blob/dev/packages/app/src/composer/commands.tsx) · [Desktop](Desktop)
