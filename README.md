**:gb: English** · [:fr: Français](README.fr.md)

# Shared GitHub Actions Workflows

Centralized reusable GitHub Actions workflows (`workflow_call`) shared across **Foundation**, **Sample**, **logger_client**, and **statemachine_designer**.

## Available Workflows

| Workflow | Track | Purpose |
| :--- | :--- | :--- |
| [`.github/workflows/cpp-ci.yml`](.github/workflows/cpp-ci.yml) | C++ (`Foundation`, `Sample`) | Debian Trixie (GCC, Clang, coverage, Cppcheck, Callgrind, Doxygen, ASan+UBSan, TSan, `linux-aarch64-trixie` cross-build) and Windows (MinGW64 UCRT64 Clang, MSVC). |
| [`.github/workflows/cpp-release.yml`](.github/workflows/cpp-release.yml) | C++ (`Foundation`, `Sample`) | Builds release packages on `v*.*.*` tags using `<Project>-<Version>-<OS>-<Toolchain/Arch>.<zip\|tar.gz>` naming and publishes a GitHub Release with SHA-256 checksums. |
| [`.github/workflows/python-ci.yml`](.github/workflows/python-ci.yml) | Python (`logger_client`, `statemachine_designer`) | Linting (`ruff`), unit/GUI tests (`pytest` / `pytest-qt` with `xvfb`), and packaging checks across Linux and Windows. |
| [`.github/workflows/python-release.yml`](.github/workflows/python-release.yml) | Python (`logger_client`, `statemachine_designer`) | Builds standalone desktop bundles on `v*.*.*` tags and publishes a GitHub Release with SHA-256 checksums. |

## Usage Examples

### C++ Repository (`Foundation`, `Sample`)

```yaml
name: CI

on:
  push:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    uses: pierre-quelin/.github/.github/workflows/cpp-ci.yml@main
    with:
      project-name: Foundation
      enable-arm64: true
      enable-sanitizers: true
      enable-perf: true
```

### Python Repository (`logger_client`, `statemachine_designer`)

```yaml
name: CI

on:
  push:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    uses: pierre-quelin/.github/.github/workflows/python-ci.yml@main
    with:
      project-name: logger_client
      use-qt: true
```

## License

This repository is licensed under the [MIT License](LICENSE).
