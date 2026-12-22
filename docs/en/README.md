<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# xxhash

**The XXH32 and XXH64 hashes**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Fast hashes for large amounts of data, as used by LZ4 and Zstandard to check their contents.

## Features

- XXH32 and XXH64, following the published specification
- An optional seed
- Hashing part of a byte vector without copying it

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add xxhash
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `xxhash.xxh32` | `إكس_إكس_إتش.إكس_إكس_إتش32` | The 32-bit hash |
| `xxhash.xxh64` | `إكس_إكس_إتش.إكس_إكس_إتش64` | The 64-bit hash |

## Notes

- These hashes are not secure. To detect deliberate changes, use `crypto`.

## License

[MIT](../../LICENSE)
