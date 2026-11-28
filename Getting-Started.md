## Install qcode from NPM

Ensure NPM and Node.JS are installed, and run
```sh
npx @xr2/qcode@latest install
```
then
```sh
qcode
```

## Run qcode from source

Install Bun using the version pinned in the repository's [package.json](https://github.com/X-REVISION-2/qcode/blob/dev/package.json). Then clone the repository and start the terminal UI:

```sh
git clone https://github.com/X-REVISION-2/qcode.git
cd qcode
bun install --frozen-lockfile
bun run dev --standalone
```

For subsequent launches, run `bun run dev --standalone` from the checkout. To launch into another workspace, pass its directory after the command:

```sh
bun run dev /path/to/project --standalone
```

## Choose a model

1. Type `/mhelp` in qcode to see the available model options.
2. For a hosted provider, open `/connect` and follow its sign-in prompts. For inference on your own machine, follow the [local model setup](Local-Models).
3. Open `/models` and select a model. For coding tasks that need to inspect files or make edits, choose a model that supports tool calling.
4. Try a first prompt such as “Summarize the project structure and find where tests are configured.” Review proposed changes before keeping them.

| Command | What it opens |
| --- | --- |
| `/connect` | Provider connections and Exo setup |
| `/models` | Model picker |
| `/mhelp` | Model guidance and the current selection when available |
| `/mlx` | Hugging Face MLX catalog and downloads |
| `/themes` | Theme picker, including the orange `qcode` theme |
