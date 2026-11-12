# Vendored copy of GBCC core

This directory is a copy of the GBCC emulator core, previously included as a
git submodule.

- Upstream: https://github.com/philj56/gbcc
- Commit: dd42b9ba4392d9d8fb864afba13f55edca4f1e36 (2022-11-05)
- License: MIT (see LICENSE)

Only the parts the Android app builds against are kept: `src/`, `shaders/`,
`tileset.png`, `camera.png` and `print.wav`. Upstream documentation, test
ROMs and desktop packaging files were left out.

Changes made here after the import are in this repository's git history.
