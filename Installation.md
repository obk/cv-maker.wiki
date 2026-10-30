# Installation

## With Go (recommended)

You need [Go](https://go.dev/dl/) 1.22 or newer.

```sh
go install github.com/obk/cv-maker/cmd/cvmaker@latest
```

The binary goes to `$GOBIN`, which defaults to `~/go/bin`. Check that this folder is on your `PATH`:

```sh
cvmaker version        # should print: cvmaker v0.1.0
```

If you get "command not found", either add `~/go/bin` to your `PATH` or install into a folder that is already on it:

```sh
GOBIN=~/.local/bin go install github.com/obk/cv-maker/cmd/cvmaker@latest
```

To pin a version, replace `@latest` with a tag such as `@v0.1.0`.

## Prebuilt binaries

If you don't have Go, download the archive for your system from the [releases page](https://github.com/obk/cv-maker/releases):

| System | File |
|---|---|
| Linux (Intel/AMD) | `cvmaker_<version>_linux_amd64.tar.gz` |
| Linux (ARM, e.g. Raspberry Pi) | `cvmaker_<version>_linux_arm64.tar.gz` |
| macOS (Apple Silicon) | `cvmaker_<version>_darwin_arm64.tar.gz` |
| macOS (Intel) | `cvmaker_<version>_darwin_amd64.tar.gz` |
| Windows | `cvmaker_<version>_windows_amd64.zip` |

Extract the archive and move `cvmaker` (or `cvmaker.exe`) to a folder on your `PATH`, for example `~/.local/bin` or `/usr/local/bin`. `checksums.txt` lists the SHA-256 of every archive:

```sh
sha256sum -c checksums.txt --ignore-missing
```

On macOS, the first run of a downloaded binary may be blocked by Gatekeeper. To allow it, run `xattr -d com.apple.quarantine cvmaker`.

## From source

```sh
git clone https://github.com/obk/cv-maker
cd cv-maker
make build      # bin/cvmaker
make install    # into $GOBIN
```

## Updating

Run the same `go install ...@latest` command again, or download a newer release. Your `cv.md` and `config.yml` are never touched.

## Uninstalling

Delete the binary. To also remove the downloaded Google Fonts, delete the cache folder listed on the [Fonts](Fonts#cache) page.
