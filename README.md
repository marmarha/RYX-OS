<div align="center">

# RYX OS

**An Arch Linux-based developer operating system project**

![Linux](https://img.shields.io/badge/Linux-Arch%20based-1793D1?style=for-the-badge&logo=archlinux)
![Status](https://img.shields.io/badge/Status-Experimental-7C3AED?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-x86__64-18181B?style=for-the-badge)

[Download ISO / Releases](https://github.com/marmarha/RYX-OS/releases) · [Installation guide](INSTALLATION.md) · [Requirements](REQUIREMENTS.md)

</div>

## Overview

RYX OS is an experimental Linux distribution focused on developer workflows and future AI tooling. It is intended for exploration in a virtual machine rather than production use.

## V2.0 developer preview

- Arch Linux base and XFCE desktop.
- BIOS and UEFI live boot.
- Firefox, terminal and Thunar file manager.
- Python and Git development tools.
- Graphical RYX utility interfaces.
- Recovery boot option.

The V2.0 build report records successful QEMU desktop boots, and the project owner also observed the desktop booting in VirtualBox. Full application workflows have not all been validated.

## Download

Visit the [Releases page](https://github.com/marmarha/RYX-OS/releases) to find ISO images and checksums when uploaded by the maintainer. If no release assets are present, the download is not yet available.

Large images may be distributed as numbered parts with a merge script. Download every part and verify the reconstructed ISO before booting.

## Quick start

1. Download the ISO from Releases.
2. Create a 64-bit Linux virtual machine.
3. Allocate 4 GB RAM and 2 virtual CPUs as a starting point.
4. Attach the ISO as an optical disk.
5. Start the VM and select the live boot option.

See [INSTALLATION.md](INSTALLATION.md) for detailed instructions.

## Known limitations

- External DNS/internet and firewall inspection failed in the V2.0 build tests.
- GCC and VS Code availability checks failed.
- Chrome, physical Wi-Fi and AI model workflows are not verified.
- Full disk installation and installed-system reboot are not validated.
- Startup can be slow; the desktop retains standard XFCE styling.
- The live environment may grant passwordless administrative access. Use an isolated VM and avoid sensitive data.

## Project files

- [Installation guide](INSTALLATION.md)
- [System requirements](REQUIREMENTS.md)
- [Changelog](CHANGELOG.md)
- [Screenshots](screenshots/README.md)
- [Source availability](source/README.md)

## Roadmap

Modern desktop styling, reliable networking, expanded developer toolchains, AI integrations and a tested graphical installer are future goals, not current guarantees.

## Licensing

The distribution contains third-party software under its respective licenses. A license for original project code has not yet been declared. Public availability alone does not grant redistribution rights.

---

<div align="center">

**RYX OS — Developer Preview**

</div>
