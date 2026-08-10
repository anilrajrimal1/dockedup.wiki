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
| `--no-stats` | Disable real-time CPU/memory stats collection (useful on slow remote connections) | Disabled |
| `-v, --version` | Show version and exit | — |
| `-h, --help` | Show help message and exit | — |

## Interactive Controls
Once DockedUp is running, use these keyboard shortcuts:

| Key | Action |
|-----|--------|
| `↑/↓` or `k/j` | Navigate up/down between containers |
| `PgUp/PgDn` | Scroll through projects |
| `/` | Filter by container or project name |
| `p` | Toggle project mode (act on a whole project at once) |
| `l` | View live logs (`docker logs -f`) |
| `r` | Restart container, or whole project in project mode (with confirmation) |
| `s` | Open shell session (`/bin/sh`) |
| `x` | Stop container, or whole project in project mode (with confirmation) |
| `i` | Show full container details (image, mounts, networks, restart policy) |
| `?` | Show help screen |
| `q` or `Ctrl+C` | Quit DockedUp |

## Filtering
Press `/` and start typing to narrow the list down to containers or projects matching that text. `Enter` applies the filter and returns you to normal navigation; `Esc` clears it. The footer shows how many containers match out of the total while a filter is active.

## Project Mode
Press `p` to switch from selecting individual containers to selecting whole Compose projects. In project mode:
- `↑/↓` / `k`/`j` move between projects instead of containers
- `r` restarts every container in the selected project (one confirmation, one `docker restart` call)
- `x` stops every container in the selected project the same way
- `p` again exits back to normal container selection

## Container Details
Press `i` on a selected container to see its image, command, entrypoint, mounts, networks, and restart policy, pulled from the same Docker inspect data DockedUp already has, no extra API calls. Press `Enter` to return to the live view.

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