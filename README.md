![release](https://github.com/Lanjelin/ttyd-ng/actions/workflows/release.yml/badge.svg)
[![GitHub Releases](https://img.shields.io/github/downloads/Lanjelin/ttyd-ng/total)](https://github.com/Lanjelin/ttyd-ng/releases)
![GitHub](https://img.shields.io/github/license/Lanjelin/ttyd-ng)

# ttyd-ng - Share your terminal over the web

ttyd-ng is a command-line tool for sharing terminal over the web, forked from
[tsl0922/ttyd](https://github.com/tsl0922/ttyd). The executable is named `ttyd`
for compatibility with existing scripts and services.

- [Command and client-option reference](man/ttyd.man.md)
- [Build guide](docs/building.md)
- [Current compatibility and known risks](MODERNIZATION.md)

https://github.com/user-attachments/assets/6b96cacc-2b19-4f0a-aad0-0688fcd81743

23-second demo: Nerd Font file icons, SIXEL graphics, truecolor output, and live
terminal resizing.

| Desktop browser | Mobile PWA (emulated) |
| :---: | :---: |
| <img src="docs/images/desktop-browser.png" alt="Desktop terminal with a custom Nerd Font and truecolor output" width="560"> | <img src="docs/images/mobile-pwa.png" alt="Emulated mobile PWA showing the extra-key row" width="220"> |

# Features

- Load [custom terminal fonts](#custom-terminal-font) from local files or URLs
- Install a [mobile PWA](#mobile-installed-app) with extra keys, touch copy/paste and swipe scrolling
- Built on top of [libuv](https://libuv.org) and [WebGL2](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) for speed
- Fully-featured terminal with [CJK](https://en.wikipedia.org/wiki/CJK_characters) and IME support
- [ZMODEM](https://en.wikipedia.org/wiki/ZMODEM) ([lrzsz](https://ohse.de/uwe/software/lrzsz.html)) / [trzsz](https://trzsz.github.io) file transfer support
- [Sixel](https://en.wikipedia.org/wiki/Sixel) image output support ([img2sixel](https://saitoha.github.io/libsixel) / [lsix](https://github.com/hackerb9/lsix))
- SSL support based on [OpenSSL](https://www.openssl.org) / [Mbed TLS](https://github.com/Mbed-TLS/mbedtls)
- Run any custom command with options
- Basic authentication support and many other custom options
- Cross platform: macOS, Linux, FreeBSD/OpenBSD, [OpenWrt](https://openwrt.org), Windows

# Installation

## Download binaries

Download binaries and `SHA256SUMS` from the
[latest release](https://github.com/Lanjelin/ttyd-ng/releases/latest).
Choose the asset for your platform:

| Platform | Release asset |
| --- | --- |
| Linux x86-64, including Alpine | `ttyd.x86_64` |
| Linux ARM64 | `ttyd.aarch64` |
| Linux 32-bit x86 | `ttyd.i686` |
| Linux PowerPC64 little-endian | `ttyd.ppc64le` |
| Linux s390x | `ttyd.s390x` |
| Windows x64 | `ttyd.msvc.exe` or `ttyd.win32.exe` (both are 64-bit) |

For other ARM/MIPS variants, match both the architecture and ABI when selecting
an asset. On macOS, [build from source](docs/building.md#native-build).

### Linux download and user-local installation

Install the latest Linux x86-64 release below. For another architecture, change
`ASSET` using the table above.

```sh
ASSET='ttyd.x86_64'
URL='https://github.com/Lanjelin/ttyd-ng/releases/latest/download'
mkdir -p ttyd-download &&
  cd ttyd-download &&
  curl --fail --location --output "$ASSET" "$URL/$ASSET" &&
  curl --fail --location --output SHA256SUMS "$URL/SHA256SUMS" &&
  awk -v asset="$ASSET" '$2 == asset' SHA256SUMS | sha256sum -c - &&
  mkdir -p "$HOME/.local/bin" &&
  install -m 0755 "$ASSET" "$HOME/.local/bin/ttyd"
```

Check with `"$HOME/.local/bin/ttyd" --version` and add `"$HOME/.local/bin"` to
your `PATH` if needed.

On Windows, download an x64 `.exe` and verify it against `SHA256SUMS` with
PowerShell's `Get-FileHash -Algorithm SHA256`. Run it directly or add it to
your `PATH`.

Third-party packages named `ttyd` may contain upstream rather than this fork.

### Install with mise

Use [mise](https://mise.jdx.dev/) to install and manage the release binary.
Add this to `mise.toml`, adjusting `matching` for your platform:

```toml
[tools]
"github:Lanjelin/ttyd-ng" = { version = "latest", matching = "ttyd.x86_64", bin = "ttyd" }
```

Then run:

```sh
mise install
mise exec -- ttyd --version
```

### Container images

Container images are available from GHCR with explicit version tags:

```text
ghcr.io/lanjelin/ttyd-ng:<tag>
ghcr.io/lanjelin/ttyd-ng:<tag>-alpine
```

Replace `<tag>` with the exact release tag, including a leading `v` if present.
There are no `latest`/`alpine` aliases. See the
[build guide](docs/building.md#local-container-images) to build an image locally.

## Build from source

Install the prerequisites in the [build guide](docs/building.md#native-build),
then run:

```sh
cmake -S . -B build/native -DCMAKE_BUILD_TYPE=Release
cmake --build build/native --parallel
./build/native/ttyd -i 127.0.0.1 -W bash
```

The bundled frontend allows native builds without Node.js. See the
[build guide](docs/building.md) for frontend and cross-build instructions.

# Usage

## Quick start

```sh
ttyd -i 127.0.0.1 -W bash
```

Open `http://127.0.0.1:7681/`. Omit `-W` for a read-only terminal. Keep test
shells on loopback; configure authentication and transport security before
exposing a deployment.

See `ttyd --help` or the [manual](man/ttyd.man.md) for CLI and client options.

## Optional client settings

- **Rendering:** If you see distorted text, borders, or colors, try
  `-t rendererType=dom` instead of the default WebGL renderer.
- **File transfers:** Enable with `-t enableTrzsz=true`; install `trzsz` where the
  shell runs, then use `trz` to upload or `tsz file` to download.
- **SIXEL graphics:** Enable with `-t enableSixel=true`; requires an application
  that outputs SIXEL. Multiplexers may require additional configuration.

See the [manual](man/ttyd.man.md#client-options) for more client options.

## Custom terminal font

Use `--font` with a local font file or a direct font-file URL:

```sh
ttyd -i 127.0.0.1 --font /srv/fonts/JetBrainsMonoNerdFont-Regular.woff2 -W bash
ttyd -i 127.0.0.1 --font https://example.com/fonts/JetBrainsMonoNerdFont-Regular.woff2 -W bash
```

Choose a regular monospace font, such as a
[Nerd Font](https://nick2bad4u.github.io/nerd-fonts-woff2/). Loaded fonts are
selected automatically. Remote URLs must point to a font file, not a stylesheet,
and allow browser access.

See the [font reference](man/ttyd.man.md#custom-font) for supported formats,
authentication and configuration details.

## Mobile installed app

Install ttyd-ng on your phone or tablet for an app-style terminal with mobile
controls. Serve it over HTTPS, then choose **Share → Add to Home Screen** on
iPhone/iPad, or **Install app / Add to Home screen** in other mobile browsers.

The installed mobile app includes:

- **Extra keys:** Escape, Tab, Ctrl, Alt and arrows, shown above the keyboard
  while it is open. Ctrl/Alt apply to the next character.
- **Paste:** paste clipboard text directly into the terminal.
- **Select and copy:** tap Select beside Paste, tap the first and last text
  positions, then Copy.
- **Text sizing:** tap Aa for smaller/larger terminal text. Your choice is
  remembered for that terminal.
- **Scrolling:** swipe over terminal text to scroll back, with the keyboard open
  or closed.

The extra controls appear only in the installed mobile app.


## Browser Support

Modern browsers are supported; see the
[xterm.js browser support list](https://github.com/xtermjs/xterm.js#browser-support).

## Alternatives

* [Wetty](https://github.com/krishnasrinivas/wetty): [Node](https://nodejs.org) based web terminal (SSH/login)
* [GoTTY](https://github.com/yudai/gotty): [Go](https://golang.org) based web terminal

## Development

See the [build guide](docs/building.md), [end-to-end tests](tests/README.md),
[release procedures](docs/releasing.md), and [project history](docs/history.md)
for contributor and maintainer information.

### Agent-assisted development

Development uses Claude Code and OpenAI Codex/ChatGPT to assist with code
analysis, implementation, testing and documentation. These tools support
engineering decisions; they do not replace technical judgment or maintainer
responsibility.

Agent-assisted contributions follow the same review, behavioral verification,
security and compatibility requirements as other changes.
