# Usage

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

DockedUp provides an interactive CLI dashboard for monitoring Docker containers. This page covers how to start DockedUp, available command-line options, and interactive controls.

## Basic Usage
Launch DockedUp with default settings:

```bash
dockedup
```

Customize the refresh rate (e.g., 0.5 seconds):

```bash
dockedup --refresh 0.5
```

Enable debug mode for verbose logging:

```bash
dockedup --debug
```

Check the version:

```bash
dockedup --version
```

## Command Line Options
```bash
dockedup [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `-r, --refresh FLOAT` | UI refresh rate in seconds (0.1-60.0) | `1.0` |
| `-d, --debug` | Enable debug mode with verbose logging | Disabled |
| `-v, --version` | Show version and exit | — |
| `-h, --help` | Show help message and exit | — |

## Interactive Controls
Once DockedUp is running, use these keyboard shortcuts:

| Key | Action |
|-----|--------|
| `↑/↓` or `k/j` | Navigate up/down between containers |
| `l` | View live logs (`docker logs -f`) |
| `r` | Restart container (with confirmation) |
| `s` | Open shell session (`/bin/sh`) |
| `x` | Stop container (with confirmation) |
| `?` | Show help screen |
| `q` or `Ctrl+C` | Quit DockedUp |

## Interface Overview
DockedUp displays containers grouped by Docker Compose project:

```
┌─────────────────────────────────────────────────────────────────────┐
│                DockedUp - Interactive Docker Compose Monitor         │
└─────────────────────────────────────────────────────────────────────┘

┌─ Project: anil-demo ──────────────────────────────────────────────────┐
│ Container       │ Status      │ Uptime │ Health    │ CPU % │ Memory   │
│ anil-demo-web   │ ✅ Up       │ 2h 15m │ 🟢 Healthy│ 15.2% │ 245M/1G  │
│ anil-demo-db    │ ✅ Up       │ 2h 15m │ —         │ 5.1%  │ 180M/2G  │
│ anil-demo-redis │ ❌ Down     │ —      │ —         │ —     │ —        │
└────────────────────────────────────────────────────────────────────┘

Q)uit | ↑/↓ Navigate | L)ogs | R)estart | S)hell | X) Stop | ?) Help
```

### Status Icons
- ✅ **Up**: Container is running
- ❌ **Down**: Container is stopped/exited
- 🔁 **Restarting**: Container is restarting
- ⏸️ **Paused**: Container is paused
- 💀 **Dead**: Container is dead
- 📦 **Created**: Container created but not started

### Health Icons
- 🟢 **Healthy**: Health check passing
- 🔴 **Unhealthy**: Health check failing
- 🟡 **Starting**: Health check starting
- — **No health check**: Not defined

For configuration options, see the [Configuration](Configuration.md) page. If you encounter issues, visit [Troubleshooting](Troubleshooting.md).