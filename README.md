# onembyte Homebrew tap

Two tools, each generated from its own release's checksums:

| Tool | Install | What it is |
|---|---|---|
| [Kolkrabbi](https://github.com/onembyte/kolkrabbi) (`kolk`) | `brew install onembyte/tap/kolk` | An open-source, model-agnostic AI coding agent for the terminal |
| [1mb-hq](https://github.com/onembyte/1mb-hq) (`hq`) | `brew install onembyte/tap/1mb-hq` | A terminal dashboard for Claude Code and Codex sessions, plans and approvals |

## Kolkrabbi

Homebrew formula for **[Kolkrabbi](https://github.com/onembyte/kolkrabbi)** (`kolk`) — an
open-source, model-agnostic AI coding agent for the terminal. A Claude Code and Codex CLI
alternative that runs any OpenRouter model, your own Claude or ChatGPT subscription, or a local
model on Ollama or vLLM.

```bash
brew install onembyte/tap/kolk
kolk
```

macOS and Linux, Apple Silicon and Intel, arm64 and amd64.

### Where the formula comes from

`Formula/kolk.rb` is produced by
[`scripts/update-homebrew-tap.sh`](https://github.com/onembyte/kolkrabbi/blob/main/scripts/update-homebrew-tap.sh)
in the main repository, which reads the release's own `checksums.txt` and pins each SHA-256 from it.
Do not edit the formula by hand — regenerate it.

Every Kolkrabbi release ships four archives and a `checksums.txt` signed with keyless Cosign. The
digests in this formula come from that manifest, so `brew` verifies the same bytes the release
signed.

### Other ways to install Kolkrabbi

```bash
curl -fsSL https://kolkrabbi.francomichetti.com/install.sh | sh   # verifies SHA-256 itself
go install github.com/onembyte/kolkrabbi/cmd/kolk@latest
```

- Website: <https://kolkrabbi.francomichetti.com>
- Source and issues: <https://github.com/onembyte/kolkrabbi>
- License: Apache-2.0

## 1mb-hq

A cask for **[1mb-hq](https://github.com/onembyte/1mb-hq)** (`hq`), a terminal dashboard for Claude Code and Codex. It
shows the steps that wait on your yes, the sessions running now, each plan's progress, the work not yet committed or
pushed, and your usage limits, from files already on your computer.

```bash
brew install onembyte/tap/1mb-hq
hq
```

A cask rather than a formula: Homebrew cannot load a formula whose name starts with a digit. It installs the
release's own binary: on macOS it is signed and notarized. Its Linux entries need a Homebrew that installs casks on
Linux; they have not been tried there. homebrew/core has an unrelated `hq`; with both installed, Homebrew refuses to
link the second `bin/hq`.

### Where the cask comes from

`Casks/1mb-hq.rb` is printed by `go run ./cmd/release -cask vX.Y.Z` in the main repository, from the release's own
`SHA256SUMS`. Do not edit it by hand: generate it again for each release.

### Other ways to install 1mb-hq

```bash
go install github.com/onembyte/1mb-hq/cmd/hq@latest
```

Or the release archives, with `SHA256SUMS`: <https://github.com/onembyte/1mb-hq/releases/latest>

- Website: <https://1mb-hq.francomichetti.com/>
- License: MIT
