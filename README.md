# Foot configuration

Fast Wayland terminal with matching font, colours and Zsh.

**[Documentation](https://aco-docs.readthedocs.io/en/latest/foot/)** ·
[Guide](https://aco-docs.readthedocs.io/en/latest/foot/guide/) ·
[Design & dependencies](https://aco-docs.readthedocs.io/en/latest/foot/design/) ·
[Installation and updates](https://aco-arch-dotfiles.readthedocs.io/en/latest/arch-package/)

```bash
curl -fsSL https://raw.githubusercontent.com/Akademie-Olympia/aco-arch-dotfiles/main/install.sh | bash -s -- foot
```

Package: `aco-arch-dotfiles-foot`. This standalone repository holds the development sources and the package recipe in
`packaging/arch/PKGBUILD`. The documentation of this component lives in the shared
[aco-docs](https://github.com/Akademie-Olympia/aco-docs) repository (one Read the Docs project for all small components).
Push to `main`; after a successful registry build update with `sudo pacman -Syu`. Details and local builds: [PACKAGING.md](PACKAGING.md).

### Customisation

Font, colours and terminal behaviour live in `~/.config/foot/foot.ini`. Open a new terminal after changes; `man foot.ini` lists every option.

Your own changes in the activated user copy survive synchronisation; new differing defaults appear as `.pacnew`.
See [update and recovery](https://aco-arch-dotfiles.readthedocs.io/en/latest/verification/).

[![Package safety](https://github.com/Akademie-Olympia/aco-foot/actions/workflows/package.yml/badge.svg)](https://github.com/Akademie-Olympia/aco-foot/actions/workflows/package.yml)

[MIT licence](LICENSE).
