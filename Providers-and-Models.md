A **provider** is the service that runs a model. A **model** is what qcode uses to answer prompts and, when supported, use coding tools. This guide uses the terminal interface from the [`@xr2/qcode` npm package](https://www.npmjs.com/package/@xr2/qcode).

## Connect a provider and pick a model

1. Run `qcode` in your project directory.
2. For a hosted provider such as OpenAI or Anthropic, enter `/connect`, select the provider, and follow the sign-in or API key prompts shown for that integration. OpenCode-hosted options can also appear in the model picker.
3. Enter `/models` to select a model. The available choices depend on your provider connections, account access, and running local servers.
4. Enter `/mhelp` for model guidance inside qcode.

Hosted providers process requests remotely. Access, pricing, and limits depend on the provider and your account. Exo and MLX LM can run inference on your own hardware.

## Run a local model

| Provider | Setup |
| --- | --- |
| **Exo** | Start Exo and launch a text model in its dashboard. qcode discovers it at `http://127.0.0.1:52415/v1/models`. Select it under **Exo** in `/models`. |
| **MLX LM** | On Apple silicon, start an MLX LM server on port `52881` with an `mlx-community/…` model. Select the served model under **MLX** in `/models`. |

To browse and download MLX weights, install the Hugging Face CLI (`hf`), open `/mlx`, and press **Enter** on a model. Then start the MLX LM runtime to use those weights for inference. For a model you have chosen, substitute its repository ID below. Keep the server running while you use qcode. [MLX LM server docs](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/SERVER.md)

```sh
mlx_lm.server --model "mlx-community/YOUR-MODEL" --host 127.0.0.1 --port 52881
```

See [Local Models](Local-Models) for Exo configuration and download controls, or [Desktop](Desktop) for the Electron development build's **Run locally** option.

## Choose a model for coding

Look for a model with tool-calling support if you want qcode to read files or propose changes. For local models, check that the runtime and chat template support tool calling too. Model size, quantization, and context length affect memory use. Try a smaller model or a shorter context if a local model fails to load.

To list model IDs and choose one for a single run, use the terminal commands below. Replace `provider/model` with an ID from the list.

```sh
qcode models
qcode run --model "provider/model" "Summarize the project structure."
```

For other commands, see [Commands](Commands). For endpoints and client examples, see [API Usage](API-Usage).
