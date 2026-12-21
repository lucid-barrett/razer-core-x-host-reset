# thinkpad-egpu

Drop-ins for a ThinkPad X1 with a Razer Core X Chroma RTX 5070.

`thunderbolt.host_reset=0` stops the USB4 host router reset. That reset drops the Core X tunnel when the thunderbolt driver binds. The files are installed at:

- `/etc/cmdline.d/thunderbolt-host-reset.conf`
- `/etc/modprobe.d/thunderbolt-host-reset.conf`

The running kernel keeps the previous value until the next boot. On Omarchy, publish the command line with `omarchy-boot-rebuild` before rebooting.
