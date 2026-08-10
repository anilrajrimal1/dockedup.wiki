# Configuration

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

DockedUp supports configuration through environment variables and Docker contexts to connect to local or remote Docker daemons.

## Environment Variables
Configure DockedUp using the following environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `DOCKER_HOST` | Docker daemon socket (e.g., `tcp://remote:2376`) | `unix:///var/run/docker.sock` |
| `DOCKER_CERT_PATH` | Path to Docker certificates for TLS | — |
| `DOCKER_TLS_VERIFY` | Enable TLS verification (`1` for enabled, `0` for disabled) | `0` |

Example:
```bash
export DOCKER_HOST=tcp://remote-docker:2376
export DOCKER_TLS_VERIFY=1
export DOCKER_CERT_PATH=/path/to/certs
dockedup
```

## Docker Context
DockedUp respects your Docker context configuration. To use a specific context:

```bash
# List available contexts
docker context ls

# Switch to a remote context
docker context use myremote

# Run DockedUp
dockedup
```

Alternatively, override the context temporarily:

```bash
DOCKER_HOST=tcp://remote-docker:2376 dockedup
```

## Remote / SSH Docker Hosts
Connecting over SSH (`DOCKER_HOST=ssh://user@host`) works, but streaming stats over a remote link is unreliable, so DockedUp automatically switches to a polling mode for CPU/memory stats when it detects a remote connection. If stats collection is still too slow on a high-latency link, disable it entirely:

```bash
dockedup --no-stats
```

For usage instructions, see the [Usage](Usage.md) page. For issues with Docker connections, check the [Troubleshooting](Troubleshooting.md) page.