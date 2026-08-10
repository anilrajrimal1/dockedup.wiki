# Troubleshooting

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

This page provides solutions to common issues when using DockedUp. If your issue persists, file a bug report on the [GitHub Issues](https://github.com/anilrajrimal1/dockedup/issues) page.

## Docker Connection Issues
**Error: Failed to connect to Docker**

1. **Docker Desktop not running** (macOS/Windows):
   - Ensure Docker Desktop is running.
   - Verify connectivity:
     ```bash
     docker ps
     ```
   - If `docker ps` fails, start Docker Desktop and retry.

2. **Permission denied** (Linux):
   - Add your user to the `docker` group:
     ```bash
     sudo usermod -aG docker $USER
     ```
   - Log out and back in, then test:
     ```bash
     docker ps
     ```

3. **Docker daemon not running** (Linux):
   - Check daemon status:
     ```bash
     sudo systemctl status docker
     ```
   - Start if needed:
     ```bash
     sudo systemctl start docker
     ```

4. **Remote Docker host issues**:
   - Verify the `DOCKER_HOST` environment variable or Docker context:
     ```bash
     docker context ls
     export DOCKER_HOST=tcp://remote:2376
     dockedup
     ```

## Containers Disappear or Stats Show "—"
This is expected behavior over slow or high-latency connections (SSH/TCP remote hosts): DockedUp keeps the container visible but disables stats for it rather than dropping it from the list if it can't reliably stream stats. See the [Configuration](Configuration.md#remote--ssh-docker-hosts) page for the `--no-stats` flag and the automatic polling mode for remote connections.

## Performance Issues
If DockedUp feels slow or unresponsive:
- Reduce the refresh rate:
  ```bash
  dockedup --refresh 2.0
  ```
- Check Docker daemon performance:
  ```bash
  docker system df
  docker system prune  # Clean up unused resources
  ```

## Debug Mode
Enable verbose logging to diagnose issues:
```bash
dockedup --debug
```

Logs are written to the terminal. Share relevant logs when filing an issue on [GitHub](https://github.com/anilrajrimal1/dockedup/issues).

## Other Issues
- **UI rendering issues**: Ensure your terminal supports colors (e.g., iTerm2, Alacritty, or modern terminals).
- **Installation failures**: Verify Python 3.10+ and `pipx`/`pip` are installed:
  ```bash
  python3 --version
  pipx --version
  ```
- For additional help, check the [Usage](Usage.md) or [Configuration](Configuration.md) pages, or open an issue on [GitHub](https://github.com/anilrajrimal1/dockedup/issues).