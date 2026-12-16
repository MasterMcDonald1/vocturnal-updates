# Vocturnal updates

The Vocturnal plugin looks here for a newer editor (everything in its window, and the sound engine).

- `manifest.json` names the newest editor, the plugin level it needs, and its SHA-256.
- `editor-<number>.zip` is that editor.

Made with `tools/make_update.py` in the plugin's repository. Nothing here is installed by hand.
