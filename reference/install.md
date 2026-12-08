# The CLI on this machine

The plugin ships no program. The `starzero` CLI is one binary published at https://github.com/ijw-fyi/starzero-cli-releases, and the user installs it once with the step under "Install the CLI" in `${CLAUDE_PLUGIN_ROOT}/README.md`, which pins the version and the SHA-256 sum of each release asset. The pinned version is 0.18.0.

## Where it lives

`$HOME/.starzero/bin/0.18.0/starzero` (`starzero.exe` on Windows); `$STARZERO_CONFIG_DIR` replaces `$HOME/.starzero` when it is set. Nothing puts it on PATH, so every command runs it by that path, and a `starzero` found elsewhere on the machine is another install, not the plugin's. The file being there means it is installed. A version folder left by an earlier plugin stays until the user deletes it.

## When it is missing

The skills download nothing. Say that the CLI is not installed, that `/starzero:setup` shows the README's install step and runs it after their yes, and that the step can also be run in their own terminal; then stop until the file is there. A failed install names the URL or the file; relay that with the error.

## ffprobe

Optional. It powers the upload credit estimate and the non-media filter in `media upload`, and checks a graphic rendered as MP4; everything else works without it. The CLI looks for `ffprobe` next to its own binary first, then on PATH. When `command -v ffprobe` finds nothing, tell the user once, with the line for their system, and carry on:

| System | Install |
| --- | --- |
| macOS | `brew install ffmpeg` |
| Debian, Ubuntu | `sudo apt install ffmpeg` |
| Fedora | `sudo dnf install ffmpeg` |
| Windows | `winget install Gyan.FFmpeg` |
