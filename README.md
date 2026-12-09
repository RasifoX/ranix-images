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

    qemu-system-x86_64 -accel kvm -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-3-x86_64.iso -nographic

macOS (`brew install qemu`):

    qemu-system-x86_64 -accel hvf -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-3-x86_64.iso -nographic

Windows (PowerShell, QEMU from qemu.org):

    & "C:\Program Files\qemu\qemu-system-x86_64.exe" -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.3-3-x86_64.iso -nographic

It boots to a shell in about 15 seconds (a five-second boot menu first).
Leave with `poweroff` (or `reboot`); if QEMU hangs, press Ctrl-A then X.

On a real PC: write the ISO to a USB stick (`dd`, Rufus in DD mode, or
Ventoy) and boot from it. The boot menu has three entries: Ranix; Ranix in
text mode, which GRUB picks by itself when the screen mode cannot be set (as
under Ventoy's normal mode); and Ranix with the Turkish Q keyboard (at the
shell: `echo tr > /sys/kernel/keymap`). It needs a 64-bit (x86_64) CPU; on a
32-bit one the menu says so. Wired network works on Intel e1000 cards,
virtio and Realtek RTL8168H; the RTL8168G, GU, D and E families are new in
0.9.3-2 and not yet seen on real cards: please report what you get. A
keyboard on USB 1.1 (UHCI) does not work on some older boards yet; if yours
does not, the line from `dmesg | grep uhci` tells us why.

## What works, what does not

- Works: bash, `uname -a`, `python3`, `curl`/`wget`, `strace`, `clear`, Debian's `dpkg`
  and `apt-get` (a small local demo repository only), Alpine's `apk.static`
  (packages from the network).
- Network: DHCP and IPv6 come up by themselves on QEMU's user network.
- Not in this image: a desktop (serial console only), the Arch Linux tree
  (`pacman`).
- Tested on BIOS and UEFI (QEMU edk2), and by testers on real BIOS PCs
  (2009 to 2016 laptops and desktops); not yet on a real UEFI machine.
- The root and test accounts are locked; nothing listens on the network.

## What is inside, and its source

The kernel and Ranix's own programs are Ranix (EUPL-1.2). The image also
carries third-party programs, each under its own licence (GPL, LGPL, MIT,
Apache-2.0 and others). Every release attaches, next to the ISO:

- `ranix-<version>.tar.xz`: the Ranix source the image was built from.
- `LICENSES-third-party.tar`: the licence texts of those programs.
- `sources-third-party.tar`: the source of every third-party package in
  the image (Debian source packages, Alpine aports and their upstream files,
  the upstream tarballs of the programs built from source, and GRUB, the
  boot loader), with `MANIFEST.tsv` naming each binary package and its
  source.

Bug reports are welcome in the [kernel repository](https://github.com/RasifoX/ranix/issues);
people whose reports get fixed are thanked in its `THANKS.md`.
