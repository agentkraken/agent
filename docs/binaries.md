# Binaries

Each release ships seven binaries plus a matching `.sha256` file. The version
compiled into the binary must equal the tag name.

## Platform matrix

| Asset | GOOS | GOARCH | Size | Notes |
|---|---|---|---|---|
| `kraken-agent-linux-amd64` | linux | amd64 | ~8,9 MB | x86-64, most common |
| `kraken-agent-linux-arm64` | linux | arm64 | ~8,2 MB | aarch64, ARM servers/containers |
| `kraken-agent-linux-386` | linux | 386 | ~8,6 MB | 32-bit x86, legacy hosts |
| `kraken-agent-darwin-amd64` | darwin | amd64 | ~9,0 MB | macOS Intel |
| `kraken-agent-darwin-arm64` | darwin | arm64 | ~8,3 MB | macOS Apple Silicon |
| `kraken-agent-freebsd-amd64` | freebsd | amd64 | ~8,7 MB | FreeBSD x86-64 |
| `kraken-agent-windows-amd64.exe` | windows | amd64 | ~9,1 MB | Windows x86-64 |

ARMv7 (`linux/arm`) is not built.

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
Build Date: 2026-11-28T16:27:30Z
Git Commit: 711ace6
Go Version: go1.27.4
OS/Arch:    linux/amd64
```

A binary printed with `unknown` version was built without a version stamp and
should be rejected.
