# Development guide

This repository is pre-alpha. Its README and architecture guide describe intended workflow
contracts; they do not establish that orchestration, checkpointing, approval, or retry behavior is
implemented. Check the source, tests, and changelog before describing available behavior.

## Environment and checks

Use Python 3.11 through 3.14. From the Orbit workspace root, install sibling AI contracts and this
package's development tools:

```bash
python -m pip install --upgrade pip
python -m pip install 'setuptools>=84.1,<85'
python -m pip install -e ./orbit-ai -e './orbit-ai-workflows[dev]'
```

Run the same checks as CI from `orbit-ai-workflows`:

```bash
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m build
pip-audit --skip-editable --progress-spinner off
```

CI runs these checks on Python 3.11, 3.12, 3.13, and 3.14. Dependency auditing excludes editable
workspace packages and audits installed non-editable dependencies.

## Workflow contracts and safety

- Keep workflow orchestration contracts distinct from the general-purpose GabbyAI runtime. Put
  provider execution and transport details in their adapters.
- Define step ordering, concurrency, cancellation, timeouts, retries, idempotency, checkpoint
  ownership, and failure propagation explicitly before changing public behavior.
- Make approval gates explicit. A workflow must not bypass a human approval requirement through
  retries, resume, or checkpoint restoration. Treat resumed state and external step results as
  untrusted input.
- Bound step count, fan-out, retry attempts, stored state, and execution time where a runtime or
  adapter implements them.
- Keep prompts, credentials, tool arguments/results, and model outputs out of logs and serialized
  checkpoints by default. Document what state is persisted and how it is protected.
- Use deterministic local step fakes in default tests. Provider calls, persistent stores, paid
  APIs, and live workflow services must remain opt-in and documented.
- Distinguish in-memory contract tests from persistence durability, distributed concurrency, and
  crash-recovery evidence. State which execution and storage configurations were actually tested.
- Update changelog and compatibility notes when workflow state or resume behavior changes.

## Release readiness

The project has not been published to PyPI. Before a release, verify implemented behavior against
the docs, run the full Python matrix, build and inspect wheel and source archive contents, and
review workflow-state and adapter compatibility. Do not advertise PyPI installation until a
published artifact is verified there.
