# spotify-admute

**Problem:** Spotify ads can play unexpectedly loud.

**How it works:** launches Spotify in Flatpak, listens for MPRIS metadata changes, and mutes matching Spotify audio streams while metadata looks like an ad. When Spotify closes, it unmutes if needed and exits. It relies on `Gio`, `GLib`, `pactl`, Flatpak, and Spotify's MPRIS interface.

**Install:** put `spotify-admute` at `~/.local/bin/spotify-admute`, make it executable, then point a Spotify desktop-entry copy or launcher at it.

**Undo:** restore the normal Spotify launcher or remove the desktop entry that invokes this wrapper.
