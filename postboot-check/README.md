# postboot-check

**Problem:** collect a quick health snapshot after a system update or reboot.

**How it works:** waits briefly, then writes kernel, graphics, service, extension, network, display, and recent boot-error status to a Markdown report. Some checks are specific to a Linux desktop with GNOME and NVIDIA tools.

**Install:** put `postboot-check` at `~/.local/bin/postboot-check`, make it executable, and run it manually after reboot. A user systemd oneshot can call it automatically. The report defaults to `$HOME/Documents/docs/postboot-check.md`; set `POSTBOOT_CHECK_OUTPUT` to change this.

**Undo:** remove any user service or timer that invokes it, then delete the script and generated report if desired.
