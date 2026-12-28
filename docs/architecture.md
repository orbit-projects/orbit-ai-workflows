# Architecture

## Current implementation

The package currently exports only its version string. It has no workflow model, executor, state
store, retry or approval behavior, or integration with the `orbit-ai` contracts. Runtime dependencies
are not declared because no runtime implementation uses them.

## Intended boundary

Future workflow behavior should remain focused on AI workload orchestration and define execution,
cancellation, failure, retry, approval, persistence, and recovery semantics explicitly. It must not
duplicate GabbyAI's general-purpose agent runtime. No workflow or orchestration behavior is currently
provided by this package.
