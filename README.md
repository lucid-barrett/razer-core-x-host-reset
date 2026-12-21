# thinkpad-egpu

Boot setting for a ThinkPad X1 docked to a Razer Core X Chroma with an RTX 5070.

## The problem

When the Thunderbolt driver loads, Linux resets the host USB4 router. That reset drops the Core X PCIe tunnel. The graphics card leaves the bus. Waiting for the reset to finish before loading NVIDIA still lets the drop happen. This repository removes it.

## The setting

`thunderbolt.host_reset=0` disables that reset. Two files carry the same value, one for the kernel command line and one for the module:

- `etc/cmdline.d/thunderbolt-host-reset.conf`
- `etc/modprobe.d/thunderbolt-host-reset.conf`

## Install

Copy the files to the same paths under `/etc`, then publish the boot image. On Omarchy:

```bash
sudo install -D -m 644 etc/cmdline.d/thunderbolt-host-reset.conf /etc/cmdline.d/thunderbolt-host-reset.conf
sudo install -D -m 644 etc/modprobe.d/thunderbolt-host-reset.conf /etc/modprobe.d/thunderbolt-host-reset.conf
omarchy-boot-cmdline set thunderbolt-host-reset thunderbolt.host_reset=0
omarchy-boot-rebuild
```

The running kernel keeps the previous value. `/sys/module/thunderbolt/parameters/host_reset` becomes `N` on the next boot. The journal should no longer show the Thunderbolt port Link Down before the card appears.

To undo it, remove both files, remove the `thunderbolt-host-reset` command-line group, rebuild the image, and reboot.
