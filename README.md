# razer-core-x-host-reset

Debian package that keeps a Razer Core X Chroma PCIe tunnel up when an NVIDIA RTX card is attached.

## The problem

When the Thunderbolt driver loads, Linux resets the host USB4 router. That reset drops the Core X tunnel. The RTX leaves the bus. Waiting for the reset to finish before loading NVIDIA still lets the drop happen. This package removes the reset.

## The setting

`thunderbolt.host_reset=0` disables that reset. The package installs it in two places:

- `/etc/modprobe.d/thunderbolt-host-reset.conf` for the `thunderbolt` module
- `/etc/kernel/cmdline.d/thunderbolt-host-reset.conf` for the kernel command line used by kernel-install

The running kernel keeps the previous value until the next boot. After that, `/sys/module/thunderbolt/parameters/host_reset` is `N`, and the journal no longer shows the tunnel Link Down before the card appears.

## Build and install

```bash
sudo apt install debhelper
dpkg-buildpackage -us -uc -b
sudo apt install ../razer-core-x-host-reset_0.1_all.deb
```

Reboot. On a GRUB system, `/etc/kernel/cmdline.d` is not enough. Add `thunderbolt.host_reset=0` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, run `sudo update-grub`, then reboot.

## Remove

```bash
sudo apt remove razer-core-x-host-reset
```

On GRUB, take the parameter back out of `/etc/default/grub`, run `sudo update-grub`, and reboot.
