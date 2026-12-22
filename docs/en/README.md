<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# semver

**Semantic Versioning 2.0.0**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Parses version numbers and compares them by the rules of Semantic Versioning, including pre-release versions and build metadata.

## Features

- Strict parsing, with the kind and position of each error
- Correct ordering of pre-release versions
- Writing a version back as text

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add semver
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `semver` | `إصدار_دلالي` | Versions, comparison and text |

## Notes

- Version requirements such as `^1.2` are not parsed.

## License

[MIT](../../LICENSE)
