# razer-core-x-host-reset

Debian package that keeps a Razer Core X Chroma PCIe tunnel up when an NVIDIA RTX card is attached.

## The problem

`thunderbolt.host_reset` defaults to `Y`. When the Thunderbolt driver loads, it resets the host USB4 router so the router starts from a known state. That reset tears down the PCIe tunnels. The Razer Core X Chroma tunnel drops, and the NVIDIA RTX at the far end leaves the bus. If the NVIDIA driver is already bound, the card is reported as gone: Xid 79, "GPU has fallen off the bus".

Loading NVIDIA later does not remove the drop. The tunnel still goes down, then comes back. Setting `thunderbolt.host_reset` to `0` stops the reset, so the Core X tunnel stays up while the driver loads.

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
