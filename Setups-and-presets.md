<p align="center">
  <img src="https://github.com/amansingh909/keyglow/raw/main/docs/media/window.png" alt="The Keyglow settings window with the Wave layer open and its colour picker showing" width="820">
</p>

## What's on the keyboard

Every change you make in the window reaches the keyboard straight away. The window also writes it to `active.json`, so `keyglowd` keeps showing it after a restart or a reboot. You never have to save to keep the current look.

## Saved setups

A saved setup is a named copy you can come back to. The setup menu in the top bar has:

- the list of saved setups, to switch to one
- **Save** (Ctrl+S) and **Save as**
- **Rename**, which renames the saved file too
- **Delete saved setup**

When the setup on the keyboard differs from its saved copy, the top bar shows **● unsaved** and a Save button. If you switch to another setup with unsaved changes, the window asks first.

Deleting a saved setup only deletes its file. The keyboard keeps showing it until you switch to something else.

A name can be up to 64 characters long. It can't contain a slash or start with a dot.

## Razer Chroma Studio presets

Choose **Open Razer preset** in the top bar and pick a `.ChromaEffects` file exported from Chroma Studio. Its layers become Keyglow layers, and the window tells you about anything it couldn't carry over:

- Regions and per-device key lists are ignored, because every Keyglow layer covers the whole keyboard.
- Only Ripple and Reactive react to keys. A Static or Breathing layer that starts on a key press becomes a Reactive layer in the same colour. Any other effect that starts on a key press is skipped.
- Effects that Keyglow doesn't have are skipped.
- A preset whose name contains a slash needs a new name before you can save it.

Presets are read in memory with size limits, and Keyglow never writes anything from them to disk. Once a preset is open it's an ordinary setup, so you can change it and save it like any other.
