| Symptom | What to check |
| --- | --- |
| Installation fails | Confirm that `bun --version` matches the version pinned in [package.json](https://github.com/X-REVISION-2/qcode/blob/dev/package.json). Run `bun install --frozen-lockfile` from the qcode repository root. |
| The terminal uses a different theme | Open `/themes` and select `qcode`. An existing saved theme takes precedence over the default. |
| Exo is missing from the model picker | Start Exo and launch a text model. Verify that its `/v1/models` endpoint is reachable from the qcode backend, then reopen `/models`. See [Local models](Local-Models) for the Exo address setting. |
| An MLX download cannot start | Run `hf --help` in the shell that launches qcode to check that the Hugging Face CLI is available. If the catalog search failed, reopen `/mlx` and press **Ctrl+R** to retry. |
| Downloaded weights do not appear in `/models` | Start an MLX LM server or use **Run locally** in the [Electron development build](Desktop). The model picker discovers models served by a running provider. |
| Desktop cannot start local MLX inference | On Apple silicon, launch the Electron development build from an environment with `mlx_lm.server` on PATH. If the dialog reports that port `52881` is occupied, check whether another MLX server is already running. |
| A model answers but does not use coding tools | Check whether the selected model and its chat template support tool calling. |

If the issue persists, include your OS, the qcode revision, your launch command, the provider and model, and the relevant error text in a [GitHub issue](https://github.com/X-REVISION-2/qcode/issues). Remove credentials and private project content from logs before posting.
