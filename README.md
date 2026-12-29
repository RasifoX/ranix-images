# Ranix images

Images that start [Ranix](https://github.com/RasifoX/ranix), a kernel that runs
Linux programs, without installing anything by hand. The kernel has its own
repository; this one holds the images and the sources of what is in them.

| Image | What it is | Newest |
|---|---|---|
| Try image | A command line in a virtual machine or from a USB stick. Installs nothing. | [0.9.5](https://github.com/RasifoX/ranix-images/releases/tag/ranix-try-0.9.5) |
| Debian | Debian 13 with apt and systemd, no desktop. | [2026.12.30](https://github.com/RasifoX/ranix-images/releases/tag/debian-ranix-headless-2026.12.30) |
| Arch Linux | Arch with pacman and systemd, no desktop. | [2026.12.30](https://github.com/RasifoX/ranix-images/releases/tag/arch-ranix-2026.12.30) |

For a desktop, see [StazOS](https://github.com/stazlabs/stazos).

Ranix is experimental. Do not keep the only copy of anything on it.

## Start the try image

Download the ISO and `SHA256SUMS`, check them (`sha256sum -c --ignore-missing SHA256SUMS`), then:

Linux:

    qemu-system-x86_64 -accel kvm -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.5-x86_64.iso

macOS (`brew install qemu`):

    qemu-system-x86_64 -accel hvf -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.5-x86_64.iso

Windows (PowerShell, QEMU from qemu.org):

    & "C:\Program Files\qemu\qemu-system-x86_64.exe" -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.5-x86_64.iso

Add `-nographic` to stay in the terminal. Type `doom` for the game (it needs
the window), `poweroff` to leave.

On a real PC, write the ISO to a USB stick with `dd` or Rufus in DD mode, or
copy it onto a Ventoy stick. It needs a 64-bit (x86_64) processor and Secure
Boot off. The boot menu also has a text mode and a Turkish Q keyboard.

The Debian and Arch images are disk images: how to start them, and what was
tested, is on each release's page. Ventoy does not work for those two.

## Sources and licences

The kernel and Ranix's own programs are under the EUPL-1.2. The other programs
keep their own licences (GPL, LGPL, MIT, Apache-2.0 and others), and every
release carries their source next to the image. `SHA256SUMS` is signed with the
Ranix release key, 5BF9DE75BF21A609.

Something does not work? Tell us in the [kernel repository](https://github.com/RasifoX/ranix/issues).
