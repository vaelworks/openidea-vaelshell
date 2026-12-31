# VaelShell for OpenIDEA

VaelShell (`.vsh`, `.vash`, `.vshm`) language support for [OpenIDEA](https://github.com/l0ng-ai/openidea):
file detection, shebang recognition, `vsh lsp` integration (diagnostics,
completions, hover, document symbols), snippets, and file templates.

This is a standalone, data-only plugin repository
([`vaelworks/openidea-vaelshell`](https://github.com/vaelworks/openidea-vaelshell)).
In [`vaelworks/vaelshell`](https://github.com/vaelworks/vaelshell) it is
consumed as the `editors/openidea` git submodule, alongside the other editor
integrations under `editors/` (VS Code, Neovim, Zed, Fresh, JetBrains, …).

## What you get

- **Language definition** (`languages/vaelshell.toml`): `.vsh`, `.vash`, and `.vshm`
  files, plus extensionless files whose first line is a VaelShell shebang
  (`^#!.*\bvsh\b`, e.g. `#!/usr/bin/env vsh`). `//` line comments, 2-space
  indents, and a scratch template that starts with the shebang.
- **Language server**: when `vsh` is on your `PATH`, OpenIDEA starts
  `vsh lsp` for VaelShell files and you get diagnostics, completion, hover,
  and document symbols. The language server is rooted at `.vshrc` or `.git`.
- **Snippets** (`snippets/vaelshell.json`): `fn` (with `@help`/`@example` and
  an aliased parameter), exported `fn`, `test`, `if`, `for`, `while`,
  `try`/`catch`, `defer`, `import`, `match`, and a `shebang` starter.
- **File templates**: **New › VaelShell Script** (`.vsh`, starts with
  `#!/usr/bin/env vsh`) and **New › VaelShell Module** (`.vshm` module
  manifest; public symbols live in the listed `.vsh`/`.vash` files as `export fn`).

### Permissions

The plugin asks for one optional capability:

- `process:vsh` — starts the VaelShell language server (`vsh lsp`) for
  diagnostics, completions, hover, and document symbols. Without it you keep
  file detection, snippets, and templates.

Install [VaelShell](https://github.com/vaelworks/vaelshell) and put `vsh` on
your `PATH` to enable it (approve `process:vsh` under
**Settings › Plugins › VaelShell**).

## Local testing

Install the `openidea-plugin` tool (from an OpenIDEA release, or:

```sh
cargo install --locked --git https://github.com/l0ng-ai/openidea ide-host --bin openidea-plugin
```

Then, from this repository's root, link the folder into the IDE:

```sh
openidea-plugin link
```

`link` adds the folder to `links.json` in the IDE's plugins directory;
linked plugins are read from the folder itself, so edits take effect on a
**Settings › Plugins** refresh without reinstalling. `openidea-plugin links`
lists linked folders and `openidea-plugin unlink` removes one. Approve the
`process:vsh` capability under **Settings › Plugins › VaelShell** if you want
the language server, and open any `.vsh` file to try it.

You can also validate the package the way an install would:

```sh
openidea-plugin check .
```

## Packaging & signing

Create your publisher key once and keep the key file secret:

```sh
openidea-plugin keygen vaelworks.key   # prints the public key to register
```

Pack and sign the plugin (requires OpenIDEA `^1.20`, per `engines.openidea`
in `plugin.toml`):

```sh
openidea-plugin pack . --key vaelworks.key --publisher vaelworks
```

This produces `vaelworks.vaelshell-0.1.0.oiplugin`. Tag a release and attach
that file to the GitHub release, e.g. `v0.1.0`
(`https://github.com/vaelworks/openidea-vaelshell/releases/tag/v0.1.0`), and
note its SHA-256:

```sh
sha256sum vaelworks.vaelshell-0.1.0.oiplugin   # or: shasum -a 256 …
```

## Listing in the community registry

Open a pull request to
[`l0ng-ai/openidea-plugins`](https://github.com/l0ng-ai/openidea-plugins)
with a publisher file (first time only) and a plugin entry:

`publishers/vaelworks.toml`

```toml
name = "Vaelworks"
owners = ["vaelworks"]
keys = ["<public key printed by keygen>"]
revoked-keys = []
```

`plugins/vaelworks.vaelshell.toml`

```toml
repository = "https://github.com/vaelworks/openidea-vaelshell"

[[versions]]
version = "0.1.0"
package = "https://github.com/vaelworks/openidea-vaelshell/releases/download/v0.1.0/vaelworks.vaelshell-0.1.0.oiplugin"
sha256 = "<sha-256 of the package file>"
```

The registry's CI downloads the package, checks its SHA-256, runs
`openidea-plugin check` against the latest OpenIDEA release, and verifies the
signature against the publisher's keys; the index is then merged into
OpenIDEA's marketplace. A new version is a follow-up pull request adding a
`[[versions]]` table — keep earlier ones.

## Repository layout

| Path | What |
| --- | --- |
| `plugin.toml` | Plugin manifest (id `vaelworks.vaelshell`, OpenIDEA `^1.20`) |
| `languages/vaelshell.toml` | Language definition and `vsh lsp` wiring |
| `snippets/vaelshell.json` | VaelShell snippets |
| `templates/script.vsh` | New VaelShell Script file template |
| `templates/module.vshm` | New VaelShell Module file template |
| `icon.svg` | Plugin icon |

## License

MIT — see [LICENSE.md](LICENSE.md) (Copyright (c) 2026 x0craft, Neotales, Vaelworks).
