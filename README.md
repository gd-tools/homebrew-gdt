# Homebrew Tap for gdt

This repository provides the Homebrew tap for **gdt**, the command-line interface of the gd-tools project.

The entire toolchain is distributed as a single executable:

* `gdt` – command-line interface with embedded `gd-tools` server agent

No additional gd-tools binaries need to be installed. The server agent is deployed automatically by `gdt` when required.

---

## Installation

```bash
brew tap gd-tools/gdt
brew install gdt
```

---

## Upgrade

```bash
brew update
brew upgrade gdt
```

---

## Uninstall

```bash
brew uninstall gdt
```

---

## Source

The official gd-tools project repository:

https://github.com/gd-tools/gd-tools

