# Homebrew Tap for gdt

Install the [gd-tools](https://github.com/gd-tools/gd-tools) management CLI
on macOS or Linux, on amd64 or arm64. Homebrew verifies the SHA-256 digest of
the published release archive and installs `gdt` with its embedded
`gd-tools` server agent. The formula installs completions for Bash, Zsh,
and Fish. When a deployment requires the agent, `gdt` installs it on the
target server.

## Install

```sh
brew install gd-tools/gdt/gdt
gdt --version
```

## Upgrade

```sh
brew update
brew upgrade gd-tools/gdt/gdt
```

## Uninstall

```sh
brew uninstall gd-tools/gdt/gdt
```

The [gd-tools release process](https://github.com/gd-tools/gd-tools/blob/main/docs/releases.md#publish-the-homebrew-formula)
generates and updates the formula from the published release assets.
