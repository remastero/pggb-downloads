# PGGB downloads

**Current version: PGGB 9.2.47**

Each link below downloads the newest version.

## PGGB app

### Windows

- Installer: [PGGB-Windows-Setup.exe](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Windows-Setup.exe)

### Mac

- Apple Silicon and Intel: [PGGB-Mac.pkg](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Mac.pkg) (on Intel, please read the note below first)

> **Before you download for Intel Mac**
>
> Live and Offline processing are slower on Intel Macs than on Apple Silicon. Try PGGB on your computer first to see whether it meets your needs.
>
> Live outputs PCM only. DSD files can still play in Bit-perfect mode or be converted to PCM. Offline can still create DSD files.
>
> Try PGGB free for 30 days, with no credit card needed. Free Lite remains available afterwards.

Not sure which Mac you have? Open the Apple menu and choose About This Mac. "Chip: Apple M1" (or M2, M3 and so on) means Apple Silicon; "Processor: ... Intel" means Intel.

## PGGB-Audio-Link (PAL) endpoint

Install the endpoint on the computer connected to your DAC. Choose its operating system and processor below.

### Windows

- Installer: [PGGB-Windows-Setup.exe](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Windows-Setup.exe). Choose **PGGB-Audio-Link only** to install just the endpoint.
- PGGB-Audio-Link Lite (ASIO, or Kernel Streaming with a text file): [PGGB-Audio-Link-Lite-Windows.exe](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Audio-Link-Lite-Windows.exe). Run it without installing it. In PGGB, enter the PC’s address under Settings → Live → Output devices → Network Devices → PAL.

### Mac

- Apple Silicon and Intel: [PGGB-Mac.pkg](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Mac.pkg). At **Installation Type**, uncheck **PGGB V9** and leave **PGGB-Audio-Link endpoint** checked to install just the endpoint.
- PGGB-Audio-Link Lite: [PGGB-Audio-Link-Lite-Mac.dmg](https://github.com/remastero/pggb-downloads/releases/latest/download/PGGB-Audio-Link-Lite-Mac.dmg). Open the disk image. Drag **PGGB-Audio-Link Lite** to Applications and open it there. In PGGB, enter the Mac’s address under Settings → Live → Output devices → Network Devices → PAL.

### Debian, Ubuntu and Raspberry Pi OS

- Intel / AMD 64-bit (.deb): [pggb-audio-link_amd64.deb](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link_amd64.deb)
- ARM64 (.deb): [pggb-audio-link_arm64.deb](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link_arm64.deb)

### Fedora and other RPM systems

- Intel / AMD 64-bit (.rpm): [pggb-audio-link.x86_64.rpm](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link.x86_64.rpm)
- ARM64 (.rpm): [pggb-audio-link.aarch64.rpm](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link.aarch64.rpm)

### Arch Linux

- Intel / AMD 64-bit (.pkg.tar.zst): [pggb-audio-link-x86_64.pkg.tar.zst](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link-x86_64.pkg.tar.zst)
- ARM64 (.pkg.tar.zst): [pggb-audio-link-aarch64.pkg.tar.zst](https://github.com/remastero/pggb-downloads/releases/latest/download/pggb-audio-link-aarch64.pkg.tar.zst)

### PAL OS (Raspberry Pi)

A ready-made system with PGGB-Audio-Link (PAL) built in. Write the image to a microSD card with Raspberry Pi Imager. The optional checksum file lets you check that the download is intact.

- Raspberry Pi 5: [pal-os-rpi5.img.xz](https://github.com/remastero/pggb-downloads/releases/latest/download/pal-os-rpi5.img.xz) (checksum: [pal-os-rpi5-sha256.txt](https://github.com/remastero/pggb-downloads/releases/latest/download/pal-os-rpi5-sha256.txt))
- Raspberry Pi 4, Pi 400 and Compute Module 4, including the LHY RPi Pro and the Holo Audio Red: [pal-os-rpi4.img.xz](https://github.com/remastero/pggb-downloads/releases/latest/download/pal-os-rpi4.img.xz) (checksum: [pal-os-rpi4-sha256.txt](https://github.com/remastero/pggb-downloads/releases/latest/download/pal-os-rpi4-sha256.txt))

## Removing PGGB from a Mac

In Applications, open **Uninstall PGGB**. Confirm and enter an administrator password. This removes PGGB, PGGB Bridge, the PGGB-Audio-Link endpoint and Direct Ethernet for PGGB-Audio-Link. The uninstaller then removes itself. Your settings, your license and your music stay.

## About the "Source code" files

GitHub adds "Source code (zip)" and "Source code (tar.gz)" to every release by itself, and a "Code" button to this page; they cannot be removed. They hold only the text of these pages, not PGGB. Please use the files listed above.

**Open-source components**: PGGB uses five libraries under the LGPL 2.1. Their exact sources, our changes and the license are in [PGGB 9.1.44 open-source sources](https://github.com/remastero/pggb-downloads/releases/tag/sources-9.1.06).
