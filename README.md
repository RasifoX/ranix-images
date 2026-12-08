# Ranix images

Bootable images of [Ranix](https://github.com/RasifoX/ranix), a kernel written
from scratch that runs Linux programs. This repository holds the images and
the source of everything inside them; the kernel itself lives in its own
repository and is not changed by anything here.

## Try it

Download the ISO from the [Releases](https://github.com/RasifoX/ranix-images/releases)
page, check it against `SHA256SUMS`, and boot it in QEMU. No network flag is
needed; QEMU's default card (Intel e1000) and virtio-net both work.

Linux:

    qemu-system-x86_64 -accel kvm -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-x86_64.iso -nographic

macOS (`brew install qemu`):

    qemu-system-x86_64 -accel hvf -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-x86_64.iso -nographic

Windows (PowerShell, QEMU from qemu.org):

    & "C:\Program Files\qemu\qemu-system-x86_64.exe" -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-x86_64.iso -nographic

It boots straight to a shell in about 15 seconds. Leave with `poweroff -f`;
if QEMU hangs, press Ctrl-A then X.

## What works, what does not

- Works: bash, `uname -a`, `python3`, `curl`/`wget`, Debian's `dpkg` and
  `apt-get` (a small local repository), Alpine's `apk.static`.
- Network: DHCP and IPv6 come up by themselves on QEMU's user network.
- Not in this image: a desktop (serial console only), the Arch Linux tree
  (`pacman`).
- Tested on BIOS and UEFI (QEMU edk2); not yet on a real UEFI machine.
- The root and test accounts are locked; nothing listens on the network.

## What is inside, and its source

The kernel and Ranix's own programs are Ranix (EUPL-1.2). The image also
carries third-party programs, each under its own licence (GPL, LGPL, MIT,
Apache-2.0 and others). Every release attaches, next to the ISO:

- `ranix-0.9.3.tar.xz`: the Ranix source the image was built from (also on the kernel repository's release page).
- `LICENSES-third-party.tar`: the licence texts of those programs.
- `sources-third-party.tar`: the source of every third-party package in
  the image (Debian source packages, Alpine aports and their upstream files,
  the upstream tarballs of the programs built from source, and GRUB, the
  boot loader), with `MANIFEST.tsv` naming each binary package and its
  source.

Bug reports are welcome in the [kernel repository](https://github.com/RasifoX/ranix/issues);
people whose reports get fixed are thanked in its `THANKS.md`.
