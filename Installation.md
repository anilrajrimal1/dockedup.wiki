# Installation

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

DockedUp is available on PyPI and can be installed easily. For development or custom setups, you can install from source. Below are the installation methods and requirements.

## Requirements
- **Python**: 3.10 or higher
- **Docker Engine**: Local or remote Docker daemon
- **Terminal**: Color support recommended for optimal experience

## Install via PyPI
The recommended method is to use `pipx` to install DockedUp in an isolated environment:

```bash
pipx install dockedup
```

Alternatively, use `pip`:

```bash
pip install dockedup
```

Verify installation:

```bash
dockedup --version
```

## Install from Source
To run DockedUp from the source code:

1. Clone the repository:
   ```bash
   git clone https://github.com/anilrajrimal1/dockedup.git
   cd dockedup
   ```

2. Install dependencies:
   ```bash
   pip install -e .
   ```

3. Run DockedUp:
   ```bash
   dockedup
   ```

## Next Steps
After installation, see the [Usage](Usage.md) page to start monitoring your Docker containers. If you encounter issues, check the [Troubleshooting](Troubleshooting.md) page.