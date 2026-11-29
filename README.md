# Agent Panel

Latest: [v2.7.1](https://github.com/agentkraken/agent/releases/tag/v2.7.1)

A lightweight remote terminal and file management agent. Runs as a background
daemon, keeps an outbound connection to your panel, and lets you open terminals,
browse files, and run commands on the host — no inbound port, no SSH required.

## Install (Linux / macOS)

```bash
curl -sSL -o kraken-agent \
  https://github.com/agentkraken/agent/releases/latest/download/kraken-agent-linux-amd64
chmod +x kraken-agent
sudo mv kraken-agent /usr/local/bin/
```

Install, configure and start as a service (sudo for systemd):

```bash
sudo /usr/local/bin/kraken-agent -d -k YOUR_ACCESS_KEY
```

Verify the daemon is up:

```bash
systemctl --no-pager status kraken-agent || pgrep -af kraken-agent
```

## Install (Windows)

Download the executable from the [releases page](https://github.com/agentkraken/agent/releases/latest)
or fetch it directly:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Invoke-WebRequest -Uri https://github.com/agentkraken/agent/releases/latest/download/kraken-agent-windows-amd64.exe -OutFile kraken-agent.exe
```

## Manual Download

Download from the [releases page](https://github.com/agentkraken/agent/releases/latest):

- **Linux x64**: `kraken-agent-linux-amd64`
- **Linux ARM64**: `kraken-agent-linux-arm64`
- **Linux 386**: `kraken-agent-linux-386`
- **FreeBSD x64**: `kraken-agent-freebsd-amd64`
- **macOS Intel**: `kraken-agent-darwin-amd64`
- **macOS Apple Silicon**: `kraken-agent-darwin-arm64`
- **Windows x64**: `kraken-agent-windows-amd64.exe`

Every asset ships with a matching `.sha256` file.

## Usage

```bash
# Run as a daemon
kraken-agent -d -k YOUR_ACCESS_KEY

# Print version and build stamp
kraken-agent --version
```

Node access key is issued by your panel. Without a key the agent will not
connect.

## Configuration

Optional config file (JSON):

```json
{
  "server_url": "wss://your-panel.example.com/agent",
  "api_key": "<key from panel>",
  "enable_terminal": true,
  "enable_files": true,
  "auto_update": true
}
```

## Verify

```bash
sha256sum -c kraken-agent-linux-amd64.sha256
./kraken-agent-linux-amd64 --version
```

Version must equal the tag name. A binary reporting `unknown` was built without
a version stamp — reject it.

## Documentation

- [Binaries & build matrix](docs/binaries.md)
- [Changelog](https://github.com/agentkraken/agent/releases)
