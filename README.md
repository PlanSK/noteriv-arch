# Noteriv for Arch Linux

Unofficial Arch Linux packaging for [Noteriv](https://github.com/thejacedev/Noteriv), an open-source Markdown editor created by Jace (@thejacedev).

## About

This repository provides prebuilt Arch Linux packages of Noteriv.

Packages are distributed as standalone `.pkg.tar.zst` archives and can be installed manually using `pacman -U`.

This is an independent, unofficial packaging project. It is not affiliated with, endorsed by, or maintained by the upstream Noteriv developer.

## Upstream project

Noteriv is developed and maintained by its original author.

- **Author:** [Jace (@thejacedev)](https://github.com/thejacedev)
- **Official repository:** https://github.com/thejacedev/Noteriv
- **Official website:** https://noteriv.com
- **Documentation:** https://thejacedev.github.io/Noteriv/
- **License:** [MIT License](https://github.com/thejacedev/Noteriv/blob/main/LICENSE)
- **Issue tracker:** https://github.com/thejacedev/Noteriv/issues

All rights to the original Noteriv application, its source code, branding, and other upstream materials remain with their respective copyright holders.

## Package information

| Property | Value |
|---|---|
| Package name | `noteriv-git` |
| Architecture | `x86_64` |
| Source | Official Noteriv Git repository |
| Branch | `main` |
| Package format | `.pkg.tar.zst` |
| Installation | `pacman -U` |

## Installation

### 1. Download the package

Download the latest package archive and its corresponding checksum file from this repository.

### 2. Verify package integrity

Run the following command in the directory containing the downloaded files:

```bash
sha256sum -c SHA256SUMS
```

The package should only be installed if its checksum verification succeeds.

### 3. Verify the package signature

Import the repository signing key if it has not already been trusted:

```bash
sudo pacman-key --add noteriv-repo-signing-public.asc
sudo pacman-key --finger BB4054BB7278250D
sudo pacman-key --lsign-key BB4054BB7278250D
```

Expected fingerprint:

```text
282A CAD3 370D B60A CE08 3180
BB40 54BB 7278 250D
```

Verify the detached package signature:

```bash
pacman-key --verify noteriv-git-*.pkg.tar.zst.sig
```

### 4. Install the package

```bash
sudo pacman -U ./noteriv-git-*.pkg.tar.zst
```

## Updates

This repository does not provide an automatically synchronized Pacman repository.

To update Noteriv, download the latest package archive and repeat the installation procedure.

## Copyright and licensing

This packaging project is licensed under the MIT License. See [`LICENSE`](LICENSE).

Noteriv is created and maintained by Jace (@thejacedev) and distributed under the MIT License. See the [upstream license](https://github.com/thejacedev/Noteriv/blob/main/LICENSE).

## Disclaimer

This is an unofficial third-party packaging project.

- This repository does not claim ownership of Noteriv or its original source code.
- The Noteriv name, logo, and branding belong to their respective owners.
- This project is not officially supported by the upstream developer.
- Application bugs and feature requests should be reported to the [upstream issue tracker](https://github.com/thejacedev/Noteriv/issues).
- Packaging issues should be reported in this repository.

---

Maintained by [PlanSK](https://github.com/PlanSK).
