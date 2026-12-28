# Orbit AI Workflows

Orbit AI Workflows is an unimplemented pre-alpha package scaffold.

## Scope

The intended responsibility is reusable orchestration for multi-step AI workloads without becoming a
general-purpose application runtime or duplicating GabbyAI. The current package does not implement
workflow definitions, execution, branching, retries, approvals, checkpoints, or failure handling.

## Architecture

See [the architecture guide](docs/architecture.md) for current implementation status and deferred
work.

## Status

This repository is in pre-alpha development. Its only runtime export is `__version__`; it provides
no workflow behavior and should not be selected as an orchestration engine.

## Installation

The package is not currently published to PyPI and targets Python 3.11 through 3.14. From the Orbit
workspace root, install the local projects in editable mode:

```bash
python -m pip install -e './orbit-ai-workflows[dev]'
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
