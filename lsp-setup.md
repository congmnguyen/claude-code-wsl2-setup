# Claude Code — LSP Setup

Claude Code uses Language Server Protocol (LSP) to navigate code semantically — finding
definitions, references, and types — instead of falling back to text search. This gives
Claude more accurate context when reading and editing code.

For each language you use, you need:

1. The language server binaries (or `uvx` for Python's `ty`) on your PATH (see sections below)
2. The LSP plugins installed in Claude Code
3. The installed plugins enabled in `~/.claude/settings.json`

---

## Install the plugins

Inside Claude Code, run `/plugin` and install the official plugins you need:

- `typescript-lsp`
- `gopls-lsp`
- `rust-analyzer-lsp`

For Python, install Astral's official plugin from `astral-sh/agent-plugins`, which
provides the `ty` language server (along with `/astral:ty`, `/astral:uv`, and
`/astral:ruff` skills):

```text
/plugin marketplace add astral-sh/agent-plugins
/plugin install astral@astral-sh
```

Install only the plugins for languages you use. If already installed, enable them
in settings. The example below shows all four; merge only your selected entries.

---

## Enable the installed plugins

Merge these keys into your existing `~/.claude/settings.json` file. Do not replace the
whole file if you already have hooks, attribution, or other settings:

```json
{
  "extraKnownMarketplaces": {
    "astral-sh": {
      "source": {
        "source": "github",
        "repo": "astral-sh/agent-plugins"
      }
    }
  },
  "enabledPlugins": {
    "astral@astral-sh": true,
    "typescript-lsp@claude-plugins-official": true,
    "gopls-lsp@claude-plugins-official": true,
    "rust-analyzer-lsp@claude-plugins-official": true
  }
}
```

---

## TypeScript / JavaScript

```bash
npm install -g typescript typescript-language-server
```

Uses nvm? The binary lands in the active Node version's bin — no PATH changes needed.

---

## Python — ty

[ty](https://docs.astral.sh/ty/) is Astral's fast Rust-based Python type checker and
language server. The `astral@astral-sh` plugin launches the `ty` language server with
`uvx ty@latest server`, so `uv` (which provides `uvx`) must be on PATH.

Install `uv` following [Astral's uv installation guide](https://docs.astral.sh/uv/getting-started/installation/):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Install the `ty` CLI globally as well (optional for the LSP, useful for running
`ty check` directly and warming `uv`'s cache), following
[Astral's ty installation guide](https://docs.astral.sh/ty/installation/):

```bash
uv tool install ty@latest
```

`uv`, `uvx`, and `ty` land in `~/.local/bin` without modifying Ubuntu's system Python
packages.

---

## Go — gopls

Check the Go toolchain you already have:

```bash
go version
```

If you need to install or update Go, follow the [official installation guide](https://go.dev/doc/install)
for your architecture. Distro package versions vary; do not unpack a new release
on top of an existing Go tree. Check the [gopls requirements](https://go.dev/gopls/)
when choosing a toolchain.

```bash
go install golang.org/x/tools/gopls@latest
```

The executable goes to `go env GOBIN` when that is set, or the `bin` directory
under `go env GOPATH` otherwise (normally `~/go/bin`). Add that directory to PATH.

---

## Rust — rust-analyzer

If Rust is not installed, install it with rustup:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Then load the Rust environment and explicitly install the language server:

```bash
. "$HOME/.cargo/env"
rustup component add rust-analyzer
```

The executable is available through `~/.cargo/bin/rust-analyzer`. This is the
[rust-analyzer installation procedure](https://rust-analyzer.github.io/book/rust_analyzer_binary.html).

---

## PATH — add to `~/.bashrc`

```bash
# LSP tooling paths
export PATH="$HOME/.local/bin:$HOME/go/bin:$HOME/.cargo/bin:$PATH"
if [ -f "$HOME/.cargo/env" ]; then
  . "$HOME/.cargo/env"
fi
```

Keep only the paths for tools you installed. If you set a custom `GOBIN` or
`GOPATH`, use its actual bin directory. The file check allows shells without a
Rust installation to load normally.

---

## Verify

```bash
source ~/.bashrc
command -v typescript-language-server
command -v uvx
command -v ty
command -v gopls
command -v rust-analyzer

# Run for the tools you installed:
typescript-language-server --version
uvx ty@latest --version
ty --version
gopls version
rust-analyzer --version
```

These commands target Ubuntu's default `bash`; if you use `zsh`, use `~/.zshrc`
instead.

Then restart Claude Code, run `/plugin`, and confirm the plugins you selected are
installed and enabled. In a project using one of those languages, ask Claude to
find a symbol definition and confirm the LSP tool is used.

---

## Troubleshooting

**uvx / ty: command not found**
- Ensure `~/.local/bin` is on PATH (`source ~/.bashrc`) or restart your shell after installing `uv`.
- Run `uvx ty@latest --version` to verify the `ty` language server command used by `astral@astral-sh`.

**gopls: command not found**
- Check `go env GOBIN GOPATH` and put the corresponding bin directory on PATH.
- Check `go version` against the linked gopls requirements.

**rust-analyzer: command not found after rustup**
- Run `rustup component add rust-analyzer` to install it explicitly.
- Ensure `~/.cargo/bin` is in PATH and restart your shell.

**typescript-language-server: command not found**
- Confirm Node is active: `node --version`.
- With nvm, run `nvm use` or set a default: `nvm alias default node`.

## Remove

Use `/plugin` to disable or uninstall only the LSP plugins you added. Remove their
entries from `enabledPlugins` (and `astral-sh` from `extraKnownMarketplaces` if no
longer needed). Keep other plugins and settings.

Language servers may also be used by your editor. If no other tools need them,
uninstall `ty` with `uv tool uninstall ty` or remove npm packages with
`npm uninstall -g typescript-language-server typescript`, as appropriate. Remove
only your installed `gopls` binary from the location reported above. To remove the
Rust component, use `rustup component remove rust-analyzer`. Keep the `uv`/Go/Rust
toolchains and shared PATH entries if other projects use them.
