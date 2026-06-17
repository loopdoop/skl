<div align="center">

<img src="./assets/logo.webp" alt="skl" width="120" />

# skl

**Self-hosted, cross-harness skill distribution & management.**

Publish a skill once, install it into Claude Code (and other agent harnesses),
and rebuild the exact same setup on another machine.

[Website](https://useskl.com) · [Docs](https://useskl.com/docs) · [Browse skills](https://useskl.com/skills) · [Releases](https://github.com/loopdoop/skl/releases)

</div>

---

> This repository hosts the **`skl` CLI release binaries and issue tracker**.
> The CLI is a single native binary (no runtime to install). Source is not
> published here — file bugs and requests in [Issues](https://github.com/loopdoop/skl/issues).

## Install

### curl (macOS / Linux)

```sh
curl -fsSL https://useskl.com/install.sh | sh
```

Detects your OS/arch, downloads the matching binary from the latest release,
**verifies its checksum**, and installs it onto your `PATH`. Pin a version with
`SKL_VERSION=v0.1.0`, or change the install dir with `SKL_INSTALL_DIR=~/.local/bin`.

### Homebrew (macOS / Linux)

```sh
brew install loopdoop/tap/skl
```

### npm

```sh
npm install -g skl-cli
```

(Installs the `skl` command. The npm package is a thin launcher around the same native binary — no
postinstall download.)

### Debian / Ubuntu (.deb)

Download the `.deb` for your architecture from the
[latest release](https://github.com/loopdoop/skl/releases/latest) and install it:

```sh
sudo dpkg -i skl_*_amd64.deb   # or skl_*_arm64.deb
```

### Direct download

Grab a binary from the [Releases page](https://github.com/loopdoop/skl/releases),
make it executable, and put it on your `PATH`:

```sh
curl -fL https://github.com/loopdoop/skl/releases/latest/download/skl-darwin-arm64 -o skl
chmod +x skl && ./skl --version
```

Checksums for every asset are in `checksums.txt` on each release.

| OS | arch | asset |
|---|---|---|
| macOS (Apple Silicon) | arm64 | `skl-darwin-arm64` |
| macOS (Intel) | x64 | `skl-darwin-x64` |
| Linux | x64 | `skl-linux-x64` |
| Linux | arm64 | `skl-linux-arm64` |

> Windows and Alpine/musl are not yet supported.

## Quick start

```sh
skl login                 # authenticate this device
skl init                  # set up skl.json in your project (pick target harnesses)
skl add <user>/<skill>    # install a skill and record it in skl.json
skl install               # rebuild everything from skl.json (on a new machine/checkout)
skl publish ./my-skill    # publish your own skill
```

Run `skl --help` for the full command list (`add`, `install`, `remove`, `info`,
`list`, `scan`, `publish`, `fork`, `config`, …), or see the
[documentation](https://useskl.com/docs).

## Verifying a download

Each release includes `checksums.txt` (sha256). To verify a manually-downloaded
binary:

```sh
shasum -a 256 -c checksums.txt --ignore-missing
```

## Support

- 🐛 **Bugs / requests:** [open an issue](https://github.com/loopdoop/skl/issues)
- 🔐 **Security:** see [SECURITY.md](./SECURITY.md)
- 📖 **Docs:** <https://useskl.com/docs>
