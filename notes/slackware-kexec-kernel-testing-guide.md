# `SLACKWARE` `KERNEL` `TESTING` `WITH` `KEXEC`

Build a test kernel alongside the stock kernel, then boot it through `kexec`. This skips `BIOS`/UEFI and `GRUB`, but still closes applications and sessions.

Use kexec-tools 2.0.32 package build -3 or newer, with its updated script and `/etc/default/kexec` (check pending `.new` files). We call the script manually; enabling the optional `geninitrd` hook is not required.

## 1. Download

Run as your regular user:

```sh
mkdir -p ~/kernel-tests
cd ~/kernel-tests
wget https://cdn.kernel.org/pub/linux/kernel/v7.x/testing/linux-7.3-rc7.tar.gz
tar -xf linux-7.3-rc7.tar.gz
cd linux-7.3-rc7
wget -O .config https://mirrors.kernel.org/slackware/slackware64-current/source/k72/kernel-configs/config-7.2.11.x64
```

These URLs refer to specific versions. Keep a copy of the config, since Slackware-current may remove older files.

## 2. Configure and Compile

```sh
scripts/config --set-str CONFIG_LOCALVERSION "-kexec"
scripts/config --disable CONFIG_LOCALVERSION_AUTO
make olddefconfig
make kernelrelease
make -j$(nproc)
```

`olddefconfig` accepts defaults for new options. The expected release is 7.3.0-rc7-`kexec`; adjust every path below if your release differs. `make` builds both the kernel and modules.

## 3. Install

After a successful build, from the same source directory:

```sh
sudo make modules_install
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-7.3.0-rc7-kexec
sudo cp System.map /boot/System.map-7.3.0-rc7-kexec
sudo cp .config /boot/config-7.3.0-rc7-kexec.x64
```

Modules go into `/lib/modules/7.3.0-rc7-kexec/`. Use a release name not already installed. These manual files are not tracked by Slackware's pkgtools. Do not run `make` install, change the generic links, or update `GRUB`.

## 4. Create the Initrd

```sh
findmnt -no SOURCE,FSTYPE /
```

This example uses `/dev/nvme0n1p3` and ext4. Substitute your values. `LUKS`, `LVM`, or `RAID` require additional `mkinitrd` options.

```sh
sudo /sbin/mkinitrd -c -k 7.3.0-rc7-kexec -m nvme:ext4 -f ext4 -r /dev/nvme0n1p3 -u -s /boot/initrd-tree-7.3.0-rc7-kexec -o /boot/initrd-7.3.0-rc7-kexec.img
```

This uses a separate working tree and initrd for the test kernel.

## 5. Load and Reboot

Edit these settings in `/etc/default/kexec`, keeping the microcode paths:

```sh
KEXEC_KERNEL=/boot/vmlinuz-7.3.0-rc7-kexec
KEXEC_INITRD=/boot/initrd-7.3.0-rc7-kexec.img
```

These settings also apply to the `geninitrd` hook if it is enabled. Load the kernel and check that the result is 1:

```sh
sudo /boot/load-latest-kernel-initrd-with-kexec.sh
cat /sys/kernel/kexec_loaded
```

The script includes available microcode and adds `reset_devices`. Loading does not reboot. To cancel, run `sudo` `/sbin/kexec` -u. Otherwise, save your work and reboot:

```sh
sudo /sbin/reboot
```

Slackware's rc.6 already runs reboot -k after shutting down services. There is no need to `pass` -k yourself or run `kexec` -e.

## 6. Verify and Return

```sh
uname -r
sudo dmesg > ~/dmesg-7.3.0-rc7-kexec.txt
cat /sys/kernel/kexec_loaded
```

Expect 7.3.0-rc7-`kexec` and a loaded state of 0. Without loading a kernel again, the next reboot uses firmware and `GRUB` with your unchanged default:

```sh
sudo /sbin/reboot
```

Restore these settings in `/etc/default/kexec` when finished:

```sh
KEXEC_KERNEL=/boot/vmlinuz-generic
KEXEC_INITRD=/boot/initrd-generic.img
```

If a kernel is still loaded, `kexec` -u unloads it before a normal reboot. If the test kernel hangs, reset and select the old kernel in `GRUB`.

Test note: the earlier SlackBuild-based test reached userspace on a ThinkPad T14 Gen 2i but had a dark display. The cause remains unknown. This updated direct-build procedure has not yet been tested end to end. `reset_devices` may help drivers reset hardware, but is not a guaranteed fix. Compare hardware problems with a normal boot of the same kernel.

Last Modified: 2026-10-22
