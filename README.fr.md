[:gb: English](README.md) · **:fr: Français**

# Workflows GitHub Actions partagés

Workflows GitHub Actions réutilisables centralisés (`workflow_call`) partagés entre **Foundation**, **Sample**, **logger_client** et **statemachine_designer**.

## Workflows disponibles

| Workflow | Piste | Rôle |
| :--- | :--- | :--- |
| [`.github/workflows/cpp-ci.yml`](.github/workflows/cpp-ci.yml) | C++ (`Foundation`, `Sample`) | Debian Trixie (GCC, Clang, couverture, Cppcheck, Callgrind, Doxygen, ASan+UBSan, TSan, cross-compilation `linux-aarch64-trixie`) et Windows (MinGW64 UCRT64 Clang, MSVC). |
| [`.github/workflows/cpp-release.yml`](.github/workflows/cpp-release.yml) | C++ (`Foundation`, `Sample`) | Construit les archives de livraison sur les tags `v*.*.*` selon le nommage `<Project>-<Version>-<OS>-<Toolchain/Arch>.<zip\|tar.gz>` et publie une GitHub Release avec empreintes SHA-256. |
| [`.github/workflows/python-ci.yml`](.github/workflows/python-ci.yml) | Python (`logger_client`, `statemachine_designer`) | Analyse statique (`ruff`), tests unitaires/GUI (`pytest` / `pytest-qt` sous `xvfb`) et vérification du packaging sous Linux et Windows. |
| [`.github/workflows/python-release.yml`](.github/workflows/python-release.yml) | Python (`logger_client`, `statemachine_designer`) | Génère les exécutables autonomes sur les tags `v*.*.*` et publie une GitHub Release avec empreintes SHA-256. |

## Exemples d'utilisation

### Dépôt C++ (`Foundation`, `Sample`)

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

### Dépôt Python (`logger_client`, `statemachine_designer`)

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

## Licence

Ce dépôt est distribué sous licence [MIT](LICENSE).
