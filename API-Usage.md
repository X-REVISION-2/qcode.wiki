qcode uses the OpenCode HTTP API for projects, sessions, prompts, events, and other client operations. The running server exposes its full method, path, request, and response reference at `/openapi.json`. Use that document for the exact contract of your build, including experimental routes. [API definitions](https://github.com/X-REVISION-2/qcode/blob/dev/packages/protocol/src/api.ts)

## Start a local server

From the qcode source checkout, run this in one terminal:

```sh
bun run dev serve --hostname 127.0.0.1 --port 4096
```

In a second terminal, inspect the server and list providers:

```sh
curl -fsS http://127.0.0.1:4096/api/info
curl -fsS http://127.0.0.1:4096/api/provider
curl -fsS http://127.0.0.1:4096/openapi.json -o qcode-openapi.json
```

The CLI can make the same provider request by operation ID or method and path. Run these from the source checkout:

```sh
bun run dev api --server http://127.0.0.1:4096 provider.list
bun run dev api --server http://127.0.0.1:4096 GET /api/provider
```

Use `api --help` for request bodies (`--data`), headers (`--header`), and operation parameters (`--param`). If your server requires authentication, supply the credentials for that server. These examples use a loopback development server.

## Common operations

| Operation ID | HTTP request | Use |
| --- | --- | --- |
| `server.info` | `GET /api/info` | Read server metadata. |
| `provider.list` | `GET /api/provider` | Discover configured providers and models. |
| `session.list` | `GET /api/session` | List sessions. |
| `session.create` | `POST /api/session` | Create a session with an optional title and workspace location. |
| `session.get` | `GET /api/session/{sessionID}` | Inspect a session by ID. |
| `session.prompt` | `POST /api/session/{sessionID}/prompt` | Submit a prompt to a session. |
| `session.diff` | `GET /api/session/{sessionID}/diff` | Inspect changes associated with a session. |
| `event.subscribe` | `GET /api/event` | Subscribe to server events. |

## Use the TypeScript client

Install `@opencode/client` in the application that will connect to qcode. Use a client version compatible with your server. In an already configured qcode workspace, this example creates a session and submits a prompt:

```ts
import { OpenCode } from "@opencode/client"

const client = OpenCode.make({ baseUrl: "http://127.0.0.1:4096" })
const session = await client.session.create({
  title: "Project overview",
  location: { directory: "/absolute/path/to/project" },
})

await client.session.prompt({
  sessionID: session.id,
  text: "Summarize the project structure without editing files.",
})
```

To receive live updates, consume `client.event.subscribe()` as an async iterable. Start the subscription before submitting the prompt if you need its first events. After a disconnect, fetch the current state and subscribe again. [TypeScript client guide](https://github.com/X-REVISION-2/qcode/blob/dev/services/site/src/docs/content/build/client/index.mdx)

## APIs qcode calls for local models

| Integration | How qcode uses it |
| --- | --- |
| Hugging Face Hub | Catalog search requests `GET https://huggingface.co/api/models` with `author=mlx-community` and a `search` query. Downloads run through the `hf` CLI and use the Hugging Face cache. |
| Exo | qcode discovers text models at `GET http://127.0.0.1:52415/v1/models` and uses Exo's OpenAI-compatible Chat Completions API for inference. |
| MLX LM | qcode discovers models at `GET http://127.0.0.1:52881/v1/models` and uses the local server's OpenAI-compatible API for inference. **Run locally** in the Electron development build can start the server. |
| Hosted providers | qcode uses the selected provider's integration. Connect it with `/connect`, then select a model with `/models`. The provider handles inference. |

See [Local Models](Local-Models) for setup and [Commands](Commands) for CLI and composer usage.
