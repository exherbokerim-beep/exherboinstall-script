# exherboinstall

A text-based (TUI) installer for [Exherbo Linux](https://www.exherbolinux.org/), written in POSIX `sh` with `dialog`.

```
   _____          _               _
  | ____|_  _____| |__   ___ _ __| |__   ___
  |  _| \ \/ / _ \ '_ \ / _ \ '__| '_ \ / _ \
  | |___ >  <  __/ | | |  __/ |  | |_) | (_) |
  |_____/_/\_\___|_| |_|\___|_|  |_.__/ \___/
```

> **WARNING:** This script can **erase an entire disk**. Auto partitioning wipes the whole selected disk. Read the script before running it, and back up anything you care about.

> **Status: experimental.** Package names and some Exherbo-specific steps were written from memory and may need fixing. See [Known issues](#known-issues) and [Tested on](#tested-on).

## What it does

- Partitions and formats a disk (auto), or uses partitions you already made (manual)
- Downloads and verifies an Exherbo stage tarball, then unpacks it
- Configures hostname, time zone, locale, keymap, root password and a normal user
- Lets you pick the init system, networking, kernel build method and bootloader
- Builds a kernel and installs GRUB (UEFI or BIOS)
- Logs everything to `/tmp/exherboinstall.log`

## Options in the menu

| Setting | Choices |
|---|---|
| Partitioning | auto (wipe disk, optional swap) / manual (existing partitions) |
| Root filesystem | ext4, btrfs, xfs |
| Stage tarball | glibc + gcc, musl + gcc, custom URL |
| Init | systemd, sysvinit, runit, openrc |
| Network | systemd-networkd, NetworkManager, dhcpcd, none |
| Kernel | defconfig, menuconfig, skip |
| Bootloader | GRUB 2, none |
| Extras | linux-firmware, dracut, sudo, full `world` update, extra packages, build jobs |

## Requirements

- A live Linux environment, run as **root**
- Internet connection (stage download and package sync)
- `dialog` (the script offers to install it if missing)
- Standard tools: `lsblk`, `blkid`, `tar` with `xz`, `sfdisk` (auto mode), `mkfs.*` for your chosen filesystem, and `curl` or `wget`
- x86_64 machine
- For UEFI systems, turn **Secure Boot off** (the GRUB build is not signed)

## Usage

Download the script, read it, then run it:

```sh
git clone https://github.com/exherbokerim-beep/exherboinstall.git
cd exherboinstall
less exherboinstall        # read it first, it wipes disks
chmod +x exherboinstall
sudo ./exherboinstall
```

Go through the main menu, set each item, then choose **INSTALL**. You get a summary and a final confirmation before anything is changed.

If an install fails, clean up with:

```sh
umount -R /mnt/exherbo
```

then run the script again. Check `/tmp/exherboinstall.log` for the error.

## Tips

- **Kernel:** `defconfig` is generic and may lack drivers for your Wi-Fi, graphics or touchpad. Use `menuconfig` on real hardware, and keep `firmware` ticked in Extras.
- **Slow machines:** compiling takes hours on low-end CPUs. Skip the full `world` update and plug in the charger.
- **Boot mode:** the script detects UEFI or BIOS from the live system. Check the `Boot mode` line in the summary.

## Known issues

- Package names and Paludis options are best-effort. The chroot step tries several candidate names and only warns when it can't find one, so check the log.
- Non-systemd init systems are experimental. Exherbo may need extra options in `/etc/paludis/options.conf` that the script does not set.
- The stage tarball URL and checksum file name may change. Use the custom URL option if the download fails.
- No LUKS, LVM, or separate `/home` support yet.

## Tested on

| Machine | Boot mode | Init | Result |
|---|---|---|---|
| _not tested yet_ | | | |

If you try it, please open an issue with your hardware, choices and the relevant part of the log.

## Contributing

Issues and pull requests are welcome. Please test changes in a VM before submitting.

## Disclaimer and credits

Provided as is, with no warranty. You are responsible for any data loss.

This script was written with AI assistance and then reviewed by the author.

## License

MIT, see [LICENSE](LICENSE).
