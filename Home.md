# DockedUp 🐳

**htop for your Docker Compose stack.**

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

**DockedUp** is an interactive command-line tool that provides a live, beautiful, and human-friendly dashboard for monitoring Docker containers. Designed for developers and DevOps engineers, it offers a real-time overview of containerized environments, eliminating the need for juggling `docker ps`, `docker stats`, or multiple terminal windows.

![DockedUp Demo](https://github.com/user-attachments/assets/e0abd228-2a89-4f17-8530-1483d1aa97f3)

## Key Features
- **Real-Time Monitoring**: Displays live updates for container status, uptime, CPU, and memory usage.
- **Compose Project Grouping**: Organizes containers by their `docker-compose` project for easy navigation.
- **Emoji + Colors**: Uses visual cues (e.g., 🟢 Up, 🔴 Down, ✅ Healthy) for quick status and health checks.
- **Interactive Controls**: Navigate with arrow keys and use hotkeys for actions like viewing logs (`l`), restarting (`r`), stopping (`x`), or opening a shell (`s`).
- **Filter & Project Mode**: Filter the view by name (`/`), or switch to project mode (`p`) to restart or stop every container in a Compose project at once.
- **Container Details**: Press `i` to inspect a container's image, mounts, networks, and restart policy without leaving the dashboard.
- **PyPI Package**: Install with a single command: `pipx install dockedup`.

## Why DockedUp?
DockedUp addresses the limitations of `docker ps` and `docker stats` by providing:
- A unified view of container status, health, and resource usage.
- Seamless interaction with containers without breaking your workflow.
- Clear insights into complex `docker-compose` stacks at a glance.

Built with [Rich](https://github.com/Textualize/rich) and [Typer](https://github.com/tiangolo/typer), DockedUp is lightweight, Python-based, and MIT-licensed. Get started by visiting the [Installation](Installation.md) page or explore the [GitHub repository](https://github.com/anilrajrimal1/dockedup).