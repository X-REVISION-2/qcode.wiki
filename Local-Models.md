## Exo

1. Start Exo and launch a text model in its dashboard.
2. In qcode, open `/connect` and choose **Exo**, or open `/models` and select the discovered model.
3. Choose a model and chat template that support tool calling if you want qcode to use workspace tools.

qcode discovers Exo at `http://127.0.0.1:52415/v1/models`. To use a different server, merge the following into your `opencode.json` and set `baseURL` to the address reachable from the machine running the qcode backend:

```json
{
  "providers": {
    "exo": {
      "settings": {
        "baseURL": "http://127.0.0.1:52415/v1"
      }
    }
  }
}
```

## Download MLX models

Install the Hugging Face CLI and make sure `hf` is on your PATH. In qcode, open `/mlx`, search the public `mlx-community` catalog, and press **Enter** on a model. The weights go into the Hugging Face cache.

Downloads continue when you close the picker. Reopen it to view progress, press **Ctrl+X** to cancel, or press **Ctrl+R** to retry a catalog search.

## Run an MLX model

The terminal catalog downloads weights. Inference requires an MLX runtime. On Apple silicon, the [Electron development build](Desktop) can launch MLX LM for you. If you already run an MLX LM server on port `52881`, qcode's MLX provider can discover the model and list it in `/models`.
