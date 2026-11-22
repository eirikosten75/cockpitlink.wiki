# Panel drawings

The control panel draws your Virpil panels with each LED where it is on the real panel. The drawings live in
`layouts.json` next to `config.json`. Panels without a drawing are shown as a simple grid, which works just as well.

Changes to `layouts.json` show up in the control panel within a second – no restart or rebuild needed.

## Make or change a drawing in the control panel (1.5 and later)

Press **Edit drawing** on the device's card (**Make drawing** if it has none yet).

1. **Load a photo** (optional): take a photo of the panel straight from the front, crop it to the panel face and
   choose it with **Photo …**. Press **Match photo shape** so the drawing gets the same proportions. The photo stays
   on your PC in the `photos` folder next to `config.json` – it is not part of `layouts.json`.
2. **Move the LEDs** onto the buttons and lamps: drag them, or select one and use the arrow keys (Shift = larger
   steps). Under *Selected* you can change the shape (button, round or long lamp) and the label, and press **Blink on
   the panel** to see which LED it is.
3. **LEDs not on the drawing** are listed on the right: click one to put it on the drawing, or use **Place the rest in
   a grid**.
4. **Boxes** for switches, knobs and levers: **+ Box**, drag it into place and drag the blue corner to change the size.
5. **Save drawing**. The old `layouts.json` is copied to `backups` first. **Undo** (Ctrl+Z) works until you save.

Tick **Show the photo in the control panel too** if you want the photo behind the drawing in the normal view as well.
Left- and right-hand panels that share a drawing with `same_as` are saved into the shared drawing, so both change.

## Make a drawing by hand

1. **Take a photo** of the panel straight from the front, as square-on as possible.
2. **Crop** it to the panel face. Note the width and height in pixels – this becomes `aspect`, e.g. `"1120 / 1300"`.
3. **Measure each LED's centre** in pixels (any image editor shows the cursor position) and divide by the width/height:
   `x = 100 × px / width`, `y = 100 × py / height`.
4. **Add an entry** to `layouts.json`, keyed by the device's PID:

```json
"0259": {
  "title": "Control Panel #1",
  "aspect": "1120 / 1300",
  "btn": 9.6,
  "deco": [
    { "x": 6, "y": 3.5, "w": 35, "h": 33, "text": "EMERG  T1 · T2" }
  ],
  "leds": {
    "b7":  [51.3, 10.8, "btn", "B7"],
    "b10": [52, 25.4, "btn", "B10"]
  }
}
```

- `leds` – one entry per LED **name** from `config.json`: `[x, y, shape, label]`.
  - `shape`: `btn` (square button), `round` or `rect` (small indicators).
  - `label`: optional text shown above the LED.
- `btn` – button width in percent of the panel width (default 10.5).
- `deco` – outlines of switches, knobs and levers (`x`, `y`, `w`, `h` in percent, plus `text`). Purely decorative.
- `same_as` – reuse a drawing, e.g. for left- and right-hand versions:
  `"8259": { "same_as": "0259", "title": "Control Panel #1 (left)" }`.

LEDs that exist in `config.json` but not in the drawing are shown in a grid under it, so nothing gets lost.

## Tips

- Start with only the LEDs and add `deco` later – the LEDs are what matters.
- Labels sit above the LED, so leave a little space above buttons near the top edge.
- If the file has an error, the control panel says so and uses the built-in drawings until it is fixed.

## Share your drawing

Drawings of more Virpil panels are very welcome. Open a pull request that adds your panel to `layouts.json`, or paste
the entry into an [issue](https://github.com/eirikosten75/virpil-led-bridge/issues/new/choose) with a photo of the
panel. See [Supported devices](Supported-devices) for what is already there.
