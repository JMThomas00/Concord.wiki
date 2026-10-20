How to build Concord yourself, run its tests, and send a change. To build plugins rather than Concord itself, see [[Plugin Quick Start]].

## What you need

**Go 1.24 or newer** builds the server, the hub and the installer: they're pure Go. The **client's voice** needs a C compiler (**clang**) and the **Opus** audio libraries. Linux builds also need GTK 3, for the Save As window.

| System | Install |
| --- | --- |
| Debian / Ubuntu | `sudo apt install golang clang make pkg-config libopus-dev libopusfile-dev libgtk-3-dev` |
| Fedora | `sudo dnf install golang clang make pkgconf opus-devel opusfile-devel gtk3-devel` |
| Arch | `sudo pacman -S go clang make pkgconf opus opusfile gtk3` |
| macOS | `brew install go opus opusfile pkg-config` (and `xcode-select --install` for the compiler) |
| Windows | Go from [go.dev/dl](https://go.dev/dl/), then [MSYS2](https://www.msys2.org/) with `pacman -S mingw-w64-x86_64-clang mingw-w64-x86_64-opus mingw-w64-x86_64-opusfile mingw-w64-x86_64-pkg-config make`, and `C:\msys64\mingw64\bin` on your `PATH` |

> **Windows: use clang, not GCC.** MinGW's GCC 16.2 crashes at random compiling the audio library (miniaudio), and GCC 15.2 fails on it every time. The Makefile uses clang for this reason.

## Building

```sh
git clone https://github.com/JMThomas00/Concord.git
cd Concord
make build            # the server, client and hub, into build/
```

| Command | What it builds |
| --- | --- |
| `make build` | All three programs, into `build/` |
| `make build-windows` | The same on Windows. The client links Opus in, so it needs no extra DLLs. |
| `make build-installer` | `concord-install`. Try it safely with `build/concord-install --from build --dry-run`. |
| `make build-server`, `make build-client`, `make build-hub` | One program |
| `make dist` | Quick builds for other systems, without voice (for testing the protocol on another machine) |

Concord is always three programs: `concord-server`, `concord-client` and `concord-hub`. Voice is part of the client, not an optional extra.

**Without a C compiler:** `go build -tags novoice ./cmd/client` builds a client without voice. That's handy for quick work on the interface, or on a build machine, but it isn't what people should run.

**Windows and the Opus DLLs:** don't build the client with a plain `go build` with voice on. Without the Makefile's linker flags, it quietly depends on Opus DLLs from MSYS2 and won't start elsewhere. Check with `objdump -p build/concord-client.exe | grep "DLL Name"`: only `KERNEL32.dll` and `msvcrt.dll` should be listed.

## Running

```sh
build/concord-server     # the setup wizard the first time; add --debug for detail
build/concord-client
build/concord-hub        # if you're working on the Grapevine
```

Run the server from its own folder: it writes `concord-server.toml` and `concord.db` where it runs. The client keeps its settings in `~/.concord/`, so a development client and your everyday one share them. Set `HOME` (or `USERPROFILE` on Windows) to another folder to keep them apart.

## Testing

This is the check to pass before a change is done:

```sh
go build -tags novoice ./...
go vet -tags novoice ./...
go test -tags novoice -count=1 ./...
(cd sdk && go vet ./... && go test -count=1 ./...)        # the SDK is its own module
(cd sdk/pty && go vet ./... && go test -count=1 ./...)    # and so is sdk/pty (its terminal test needs Linux or macOS)
```

`make test` runs all of these, and `make lint` runs golangci-lint (installed on first use).

- `-tags novoice` lets the client's tests run without the C toolchain.
- **The race detector** needs a C compiler too: `go test -race -tags novoice -count=1 ./...`. Run it when you change anything shared between goroutines (connections, the server's client map, plugin processes). On Windows, from PowerShell: `$env:PATH = "C:\msys64\usr\bin;C:\msys64\mingw64\bin;$env:PATH"; $env:CC = "clang"; $env:CGO_ENABLED = "1"` first.
- Several tests run a real server against a real client or plugin over WebSocket (threads, plugin panes, installs). They're slower, and worth it.
- **The installer** has a full real-install test: `CONCORD_E2E_SRC=<folder of built programs> go test -run TestRealInstall ./internal/installer` installs, starts, updates and removes everything in a temporary folder.

## Making a change

- **Open an issue first** for anything large, so the approach can be agreed before you write it.
- **Match the code around you:** its naming, comments and structure.
- **Test what you change,** ideally with a test that fails without your fix.
- **Plugin-facing types live in `sdk/wire`.** `internal/protocol` re-uses them, so a change to both sides lands in one commit. A contract test (`internal/protocol/wire_contract_test.go`) keeps the SDK's copies of Concord's types honest.
- **Don't let the SDK move Concord's UI libraries:** after `go mod tidy` in `sdk/`, check `git diff go.mod` at the top level. Go takes the highest version any module asks for, so an SDK update can quietly upgrade the client's Bubble Tea stack.
- **Data changes that must run once** (converting existing servers' data) go through `runOnce` in `internal/database/sqlite.go`.

`CLAUDE.md` at the top of the repository is the detailed reference for how each part works, kept up to date as Concord changes. [[Architecture]] is the overview.

## Releases

Releases are built by GitHub Actions when a `v*` tag is pushed (`.github/workflows/release.yml`). Each system builds its own programs, voice included: Windows with MSYS2 and clang, macOS with Homebrew's Opus, Linux on Ubuntu 22.04 for wide compatibility. The workflow publishes a **draft** release with every platform's files, the installer scripts and `SHA256SUMS`, for a person to check and publish.

Fixes to a released version ship as `v0.1.x` releases from `main`. The plugin SDK is released separately, with `sdk/vX.Y.Z` tags.

## Docker

The `Dockerfile` builds the server and hub (not the client) on Alpine, without CGO. See [[Running a Server with Docker]].
