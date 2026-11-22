# Panel drawings

The control panel draws your Virpil panels with each LED where it is on the real panel. The drawings live in
`layouts.json` next to `config.json`. Panels without a drawing are shown as a simple grid, which works just as well.

Changes to `layouts.json` show up in the control panel within a second – no restart or rebuild needed.

## Make a drawing for a new panel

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
