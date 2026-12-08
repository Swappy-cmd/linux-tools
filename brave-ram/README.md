# brave-ram

**Problem:** frequent browser profile and cache writes can add SSD writes.

**How it works:** when enabled, it links Brave's profile and cache into `/tmp`, seeds the profile from an SSD copy, and periodically syncs the profile back while Brave runs and when it closes. Rebuildable cache directories are excluded. A crash or power loss can lose changes since the last sync. It requires Bash, `rsync`, `pgrep`, and Brave Flatpak.

**Install:** put `brave-ram` at `~/.local/bin/brave-ram`, make it executable, and configure a user service to run `brave-ram run` if you want automatic syncing. Close Brave before running `brave-ram on`; use `brave-ram status` to inspect the mode.

**Undo:** close Brave, run `brave-ram off` to save and restore the normal profile path, then disable/remove the user service and script. Keep the `BraveSoftware.disk` copy until you have confirmed the restored profile works.
