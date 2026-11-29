# Noteriv for Arch Linux

Unofficial Arch Linux packaging and pacman repository for [Noteriv](https://github.com/thejacedev/Noteriv), an open-source Markdown editor created by Jace (@thejacedev).

## About

This repository provides native Arch Linux packaging for Noteriv.

The goal is to make installing and updating Noteriv on Arch Linux and Arch-based distributions straightforward through the pacman package manager.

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
| Package manager | pacman |
| Build system | makepkg |

The package is built from upstream source code. Any packaging-specific patches or modifications will be documented separately.

## Installation

### 1. Import the repository signing key

Download the public signing key and add it to the pacman keyring:

```bash
curl -fsSLo /tmp/noteriv-repo-signing-public.asc \
  https://plansk.github.io/noteriv-arch/noteriv-repo-signing-public.asc

sudo pacman-key --add /tmp/noteriv-repo-signing-public.asc
```

Verify the key fingerprint before trusting it:

```bash
sudo pacman-key --finger BB4054BB7278250D
```

Expected fingerprint:

```text
282A CAD3 370D B60A CE08 3180
BB40 54BB 7278 250D
```

Only trust the key if its fingerprint matches the value published in this README.

Locally sign the key to establish trust:

```bash
sudo pacman-key --lsign-key BB4054BB7278250D
```

The repository signing key is separate from the maintainer's personal Git commit-signing key.

### 2. Configure pacman

Add the following repository configuration to `/etc/pacman.conf`:

```ini
[noteriv]
SigLevel = Required DatabaseRequired
Server = https://plansk.github.io/noteriv-arch/$arch
```

This configuration requires valid signatures for both repository databases and packages.

### 3. Install Noteriv

Synchronize package databases:

```bash
sudo pacman -Syy
```

Install the package:

```bash
sudo pacman -S noteriv-git
```

Update Noteriv together with the rest of the system:

```bash
sudo pacman -Syu
```

### Signature verification

Packages and the repository database are signed using detached OpenPGP signatures.

With the repository configured as shown above, pacman automatically verifies signatures against the locally trusted keyring during database synchronization and package installation.

The repository signing key fingerprint is:

```text
282A CAD3 370D B60A CE08 3180
BB40 54BB 7278 250D
```

The key is currently valid until **2028-11-28**. Any key rotation or extension will be announced in this repository.

## Repository and build automation

The pacman repository is hosted using GitHub Pages:

- **Repository:** https://plansk.github.io/noteriv-arch/
- **Package architecture:** `x86_64`
- **Signing public key:** https://plansk.github.io/noteriv-arch/noteriv-repo-signing-public.asc

GitHub Actions handles package building and repository publication:

1. The package build workflow is started manually.
2. The package is built in an Arch Linux container using `makepkg`.
3. After a successful build, the publishing workflow starts automatically.
4. The package and repository database are signed using the repository signing key.
5. The repository database and package files are published to GitHub Pages.

The private signing key and its passphrase are stored as GitHub Actions secrets and are not included in this repository.

## Building locally

Build and install the package using Arch Linux `makepkg`:

```bash
makepkg -si
```

The build requires the dependencies declared in `PKGBUILD`.

## Copyright and licensing

The upstream Noteriv application is distributed under the MIT License.

**Upstream copyright notice:**

Copyright (c) 2026 Jace

The original MIT license text and copyright notice are included in [`NOTERIV.LICENSE`](NOTERIV.LICENSE) and must be retained when redistributing the application or substantial portions of its source code.

The packaging scripts, build workflows, and documentation in this repository are separate contributions. Their licensing is independent of the upstream Noteriv license and will be specified separately.

See the [original MIT license](https://github.com/thejacedev/Noteriv/blob/main/LICENSE) for the complete terms.

## Disclaimer

This is an unofficial third-party packaging project.

- This repository does not claim ownership of Noteriv or its original source code.
- The Noteriv name, logo, and branding belong to their respective owners.
- This project is not officially supported by the upstream developer.
- Application bugs and feature requests should be reported to the [upstream issue tracker](https://github.com/thejacedev/Noteriv/issues).
- Packaging and repository issues should be reported here.

---

Noteriv is created and maintained by [Jace (@thejacedev)](https://github.com/thejacedev).
