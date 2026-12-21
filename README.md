# core-env-checker

> Lightweight Python CLI utility (a910ea) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/marcus-russell/core-env-checker.git
cd core-env-checker
pip install .
```

## Usage

```bash
env-checker --input "quartz; prism; amber"
env-checker --verbose
```

## Highlights

- Build `0.3.5` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 marcus-russell.
