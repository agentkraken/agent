# Binaries

Each release ships seven binaries plus a matching `.sha256` file. The version
compiled into the binary must equal the tag name.

## Platform matrix

Sizes are exact bytes of the published assets in the latest release, not
estimates.

| Asset | GOOS | GOARCH | Bytes | Size | Notes |
|---|---|---|---|---|---|
| `kraken-agent-linux-amd64` | linux | amd64 | 2 923 172 | 2.9 MB | x86-64, most common |
| `kraken-agent-linux-arm64` | linux | arm64 | 2 506 136 | 2.5 MB | aarch64, ARM servers/containers |
| `kraken-agent-linux-386` | linux | 386 | 2 732 820 | 2.7 MB | 32-bit x86, legacy hosts |
| `kraken-agent-darwin-amd64` | darwin | amd64 | 3 059 728 | 3.1 MB | macOS Intel |
| `kraken-agent-darwin-arm64` | darwin | arm64 | 2 605 072 | 2.6 MB | macOS Apple Silicon |
| `kraken-agent-freebsd-amd64` | freebsd | amd64 | 9 179 306 | 9.2 MB | FreeBSD x86-64, uncompressed |
| `kraken-agent-windows-amd64.exe` | windows | amd64 | 2 953 728 | 3.0 MB | Windows x86-64 |

Six of the seven are compressed with UPX (`--best --lzma`). FreeBSD is the
exception: UPX rejects the FreeBSD ELF flavour of a Go binary, so that asset
ships at its full size.

## Checksums

Every asset has a sibling `.sha256` containing one line:

```
<sha256 hex>  <asset name>
```

Verify before executing:

```bash
sha256sum -c kraken-agent-linux-amd64.sha256
```

## Build metadata

`--version` prints the injected build stamp:

```
Version:    2.7.1
Build Date: 2026-11-29T06:05:49Z
Git Commit: f3e512c
Go Version: go1.27.4
OS/Arch:    linux/amd64
```

A binary printed with `unknown` version was built without a version stamp and
should be rejected.
