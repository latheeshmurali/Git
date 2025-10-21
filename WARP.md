# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Architecture
- Minimal repo with two independent scripts:
  - `index.py` (Python): prints a greeting to stdout.
  - `main.js` (Node.js): logs messages to stdout.
- No packages, modules, or shared library code. No external dependencies, no build step.

## Commands
- Run Python script
  - macOS/Linux: `python3 index.py`
- Run Node.js script
  - `node main.js`
- Build
  - Not required (interpreted scripts; no bundling/build configured).
- Lint
  - Not configured. There are no linter configs (e.g., ESLint, Black, Flake8) in this repo.
- Tests
  - Not configured. There is no test framework or test files.
  - Running a single test is not applicable until a test suite exists.

## Notes for Warp
- If asked to build, lint, or test, explain that no tooling is configured and proceed by running the scripts directly.
- If tests are requested, confirm whether to introduce a minimal test setup first (e.g., `pytest` or `node:test`) before proceeding.
