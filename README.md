# Dran Linux

Dran Linux is a lightweight Linux distribution built as a hobby project, with a minimal rootfs and a custom shell package manager called `ryoba`.

Version: `0.0.2 (Kyoko Kirigiri)`

## Setup (chroot)

```bash
mkdir -p ~/DranLinux/rootfs
sudo unzip dranlinux-rootfs.zip -d ~/DranLinux/rootfs
cd ~/DranLinux/rootfs
sudo mount --bind /dev dev
sudo mount --bind /dev/pts dev/pts
sudo mount -t proc /proc proc
sudo mount -t sysfs /sys sys
sudo cp /etc/resolv.conf etc/resolv.conf
sudo chroot . /bin/bash
```

## ryoba

`ryoba` downloads and unpacks `.zip` packages containing an `unpack.sh` script:

```bash
ryoba install <package>
ryoba get <package>
ryoba file-install <file.zip>
ryoba remove <package>
```

## Looking for contributors

Still very early in development. Help wanted with:
- Bootable ISO script (`grub` + `xorriso`)
- Improving `ryoba` (dependencies, `list` command, checksums)
- Packaging basic CLI tools (`nano`, `htop`, `doom`, etc.)

Open an issue if you wanna help.
