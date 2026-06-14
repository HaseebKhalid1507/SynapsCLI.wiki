# Installation

> **Goal:** Go from zero to a running `synaps` session in under 60 seconds.

## Requirements

| Requirement | Version | Notes |
|---|---|---|
| OS | Linux or macOS | Windows not yet supported |
| Rust toolchain | 1.80+ | Only needed for `cargo`-based methods |

---

## Installation Methods

### 1. crates.io — Recommended

The simplest cross-platform install if you have Rust.

```sh
cargo install synaps
```

> Don't have Rust? Install it in one command: `curl https://sh.rustup.rs -sSf | sh`

---

### 2. Homebrew — macOS & Linux

```sh
brew install HaseebKhalid1507/tap/synaps
```

Tap is added automatically. Works on both macOS and Linux (Homebrew on Linux).

---

### 3. AUR — Arch / EndeavourOS

```sh
yay -S synaps
```

Any AUR helper works (`paru`, `trizen`, etc.). Replace `yay` accordingly.

---

### 4. Debian / Ubuntu `.deb` Package

```sh
curl -LO https://github.com/HaseebKhalid1507/SynapsCLI/releases/latest/download/synaps.deb
sudo dpkg -i synaps.deb
```

Tested on Ubuntu 22.04+ and Debian 12+. Remove with `sudo dpkg -r synaps`.

---

### 5. Shell Installer

One-liner that auto-detects your platform and installs the correct binary.

```sh
curl -sSL https://github.com/HaseebKhalid1507/SynapsCLI/releases/latest/download/synaps-installer.sh | sh
```

> **Note:** The installer requires `xz` to decompress the binary. Install it first if missing (`apt install xz-utils` / `brew install xz`).

The binary is placed in `~/.local/bin` by default. Make sure that directory is in your `PATH`:

```sh
export PATH="$HOME/.local/bin:$PATH"   # add to ~/.bashrc or ~/.zshrc to persist
```

---

### 6. Build from Source

Requires Rust 1.80+.

```sh
git clone https://github.com/HaseebKhalid1507/SynapsCLI.git
cd SynapsCLI
cargo build --release
# Binary is at ./target/release/synaps
sudo mv target/release/synaps /usr/local/bin/
```

---

## Verify Installation

```sh
synaps --version
```

Expected output: `synaps x.y.z` — if you see it, you're ready.

---

## First-Time Setup

You need **one** of the following authentication options. Pick whichever fits your setup.

---

### Option A — OAuth Login (Claude Pro / Max)

```sh
synaps login
```

This opens a browser-based OAuth flow. Requires an active **Claude Pro or Max** subscription. No API key needed.

---

### Option B — Anthropic API Key

```sh
export ANTHROPIC_API_KEY="sk-ant-..."
```

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to persist across sessions:

```sh
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
```

---

### Option C — Any Other Provider

Synaps is provider-agnostic. Set the relevant key and switch models inside the session.

**Example — Groq:**

```sh
export GROQ_API_KEY="gsk_..."
synaps
```

Then inside the session:

```
/model groq/llama-3.3-70b-versatile
```

The `/model` command accepts any supported provider/model string. See [Models](./Models) for the full list.

---

## Quick-Start Summary

```sh
# 1. Install (pick one)
cargo install synaps

# 2. Authenticate (pick one)
synaps login                          # OAuth — Claude Pro/Max
export ANTHROPIC_API_KEY="sk-ant-..." # Anthropic API key
export GROQ_API_KEY="gsk_..."         # Any other provider

# 3. Run
synaps
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `command not found: synaps` | Check that the install directory is in `$PATH` |
| `cargo install` fails with linker error | Install `gcc` / `build-essential` (Linux) or Xcode CLT (macOS: `xcode-select --install`) |
| `dpkg: error processing` | Run `sudo apt-get install -f` to resolve missing dependencies |
| OAuth browser tab doesn't open | Copy the printed URL and open it manually |
| `ANTHROPIC_API_KEY` not picked up | Restart your shell or run `source ~/.zshrc` |

---

*Next: [Configuration](./Configuration) · [Models](./Models) · [Usage](./Usage)*
