# Contributing

**[Home](Home.md) | [Installation](Installation.md) | [Usage](Usage.md) | [Configuration](Configuration.md) | [Troubleshooting](Troubleshooting.md) | [Contributing](Contributing.md) | [License](License.md) | [GitHub Repository](https://github.com/anilrajrimal1/dockedup)**

We welcome contributions to DockedUp! Whether it’s bug reports, feature requests, or code contributions, your input helps improve the project for the Docker community.

## How to Contribute
1. **Report Bugs**: File issues on the [GitHub Issues](https://github.com/anilrajrimal1/dockedup/issues) page with detailed steps to reproduce.
2. **Suggest Features**: Share ideas via GitHub Issues, labeled as `enhancement`.
3. **Submit Pull Requests**: Follow the steps below to contribute code or documentation.

## Code of Conduct
DockedUp follows an open-source code of conduct. Be respectful, inclusive, and collaborative in all interactions.

## Developer Setup
To contribute or run DockedUp locally:

### Prerequisites
- **Git**
- **Python**: 3.10 or higher
- **[Poetry](https://python-poetry.org/)**: For dependency management

### Setup Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/anilrajrimal1/dockedup.git
   cd dockedup
   ```

2. Install dependencies:
   ```bash
   poetry install
   ```

3. Run DockedUp locally:
   ```bash
   poetry run dockedup
   ```

4. Run tests:
   ```bash
   poetry run pytest
   ```

## Contribution Guidelines
- **Code Style**: Follow PEP 8 for Python code. Use `black` and `flake8` for formatting and linting.
- **Tests**: Add or update tests in the `tests/` directory for new features or bug fixes.
- **Commits**: Use clear, descriptive commit messages (e.g., “Add support for custom themes”).
- **Pull Requests**:
  - Fork the repository and create a feature branch (`git checkout -b feature/my-feature`).
  - Submit a pull request with a clear description of changes and reference related issues.
  - Ensure tests pass and include documentation updates if needed.

## Resources
- [GitHub Issues](https://github.com/anilrajrimal1/dockedup/issues): For bug reports and feature requests
- [GitHub Pull Requests](https://github.com/anilrajrimal1/dockedup/pulls): For code submissions
- [License](License.md): DockedUp is MIT-licensed

Thank you for contributing to DockedUp! 🚀