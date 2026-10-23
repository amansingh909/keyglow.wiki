## Where things are

| File | What it holds |
|---|---|
| `~/.config/keyglow/active.json` | The setup on the keyboard now. The window writes it, and `keyglowd` reloads it whenever it changes. |
| `~/.config/keyglow/setups/<name>.json` | Your saved setups, one file each. |
| `$XDG_RUNTIME_DIR/keyglow/status.json` | A small file `keyglowd` writes so the window can show whether it's running and can see the keyboard. |

They are all plain JSON, so any text editor works. Save `active.json` and the keyboard changes right away, even with the window closed.

## The format

This is the default setup:

```json
{
  "name": "Default",
  "fps": 30,
  "brightness": 100,
  "layers": [
    {
      "enabled": true,
      "opacity": 100,
      "effect": { "type": "wave", "palette": { "colors": ["#03FFFA", "#55007F"] }, "speed": 40, "direction": 0, "band": 18 }
    },
    {
      "enabled": true,
      "opacity": 100,
      "effect": { "type": "starlight", "palette": "random", "density": 30, "duration_ms": 1200 }
    },
    {
      "enabled": true,
      "opacity": 100,
      "effect": { "type": "ripple", "palette": { "colors": ["#FFFFFF"] }, "speed": 50, "reach": 12, "thickness": 1.5 }
    }
  ]
}
```

- `fps` is 10 to 60 and `brightness` is 0 to 100.
- `layers` runs from the bottom layer to the top one, which is the reverse of the list in the window.
- Each layer has `enabled`, `opacity` (0 to 100) and `effect`.
- `effect.type` is one of `static`, `breathing`, `spectrum`, `wave`, `wheel`, `starlight`, `reactive`, `ripple` or `fire`. The other fields are that effect's settings from [[Effects]], with fade times written as `duration_ms`, Wheel's turning as `clockwise` (true or false) and Static's colour as `color`.

A palette is written in one of three ways:

```json
"palette": { "colors": ["#FF0000", "#0000FF"] }
"palette": "random"
"palette": "rainbow"
```

Colours are hex codes like `#03FFFA`.

## When a file is wrong

Fields you leave out get their defaults, and numbers outside their range are pulled back into it, so a hand-edited file can't break the lighting.

If `active.json` can't be read at all, `keyglowd` keeps showing the last setup that worked and says why in its log (`journalctl --user -u keyglowd`). The window shows the error too, and leaves the file alone until you change something.
