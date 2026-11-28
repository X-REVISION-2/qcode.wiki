## Companion desktop client

[qcode Desktop](https://github.com/X-REVISION-2/qcode-desktop) is the companion native Rust client, forked from OpenCode Desktop (Rune). See its repository for client setup and server connection instructions.

## Electron development build

The qcode repository also contains an Electron development build with its own app profile. From the same checkout used in [Getting started](Getting-Started), run:

```sh
bun install --frozen-lockfile
bun run --cwd packages/desktop dev
```

Open **Model help** on the new-session screen or use **Local models** in the model picker.

- **Exo** lists text models from your running Exo instance. Start a model in Exo first, then select it in qcode.
- **MLX catalog** can start local inference on Apple silicon. Install `mlx-lm` in a Python environment, activate it, and launch Desktop from that shell so `mlx_lm.server` is on PATH. Selecting a model in **Run locally** starts the server on `127.0.0.1:52881` and selects the model after discovery.
- For download-only mode, enter `/mlx` in the composer. This mode uses the Hugging Face CLI, so `hf` must be on PATH.

The composer also supports `/mhelp` and `/models`. To switch an existing Electron profile to the qcode theme, choose **qcode** under **Settings → Appearance**.
