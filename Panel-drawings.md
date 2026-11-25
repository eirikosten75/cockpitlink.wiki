# Panel drawings

The control panel draws your Virpil panels with each LED where it is on the real panel. Panels without a drawing are
shown as a simple grid, which works just as well.

## Where the drawings come from (1.6 and later)

- **The library** – drawings built into the bridge, one file per panel in the
  [`layouts`](https://github.com/eirikosten75/cockpitlink/tree/main/layouts) folder. Each is marked
  **verified** (checked on a real panel) or **unverified** (made from pictures – the control panel then says so under
  the drawing, and you should check it with *Setup → Walk through one by one*).
- **Your own drawings and changes** – in `layouts.json` in the data folder (next to `config.json`). A drawing there wins over the library
  drawing for the same PID. Updates never touch this file, and it is not in the zip.

Under each drawing the control panel says which it is: *Library drawing*, *Library drawing, changed by you* or *Your
own drawing*. Changes to `layouts.json` show up within a second – no restart or rebuild needed.

**Changing a library drawing:** just press **Edit drawing** and save – your version is stored in `layouts.json`. To
undo it, open the editor and press **Go back to the library drawing**. Your own drawings of other panels can be
removed the same way (**Delete this drawing**).

## Use a library drawing (1.8 and later)

At the top of the *Drawings* tab you can choose any drawing in the library for the panel shown – for a panel the bridge
does not recognise, a module you have swapped (such as a Vector module) or a grip on another base. Choose *This panel's
own drawing* to go back.

- If the library knows the LED numbers, tick **also add its LED names**: they are added as extra names, so your
  existing names and rules keep working.
- Spots in the drawing that no LED on the panel has yet are shown **dashed**. In **Setup**, the names the drawing
  expects are listed as buttons: select an LED (or use *Walk through one by one*) and click the name it should have.

## Make or change a drawing in the control panel (1.5 and later)

Open the **Drawings** tab and choose the panel, or press **Edit drawing** on the panel in the *Panels* tab (**Make drawing** if it has none yet). (In 1.6 and older the editor opens as a window.)

1. **Load a photo** (optional): take a photo of the panel straight from the front, crop it to the panel face and
   choose it with **Photo …**. Press **Match photo shape** so the drawing gets the same proportions. The photo stays
   on your PC in the `photos` folder in the data folder – it is not part of `layouts.json`.
2. **Move the LEDs** onto the buttons and lamps: drag them, or select one and use the arrow keys (Shift = larger
   steps). Under *Selected* you can change the shape (button, round or long lamp) and the label, and press **Blink on
   the panel** to see which LED it is.
3. **LEDs not on the drawing** are listed on the right: click one to put it on the drawing, or use **Place the rest in
   a grid**.
4. **Boxes** for switches, knobs and levers: **+ Box**, drag it into place and drag the blue corner to change the size.
5. **Save drawing**. It is saved in your `layouts.json`; the old one is copied to `backups` first. **Undo** (Ctrl+Z) takes back one change at a time, and **Discard changes** goes back to the saved drawing.

Tick **Show the photo in the control panel too** if you want the photo behind the drawing in the normal view as well.
Left- and right-hand panels that share a drawing with `same_as` are saved into the shared drawing, so both change.

The editor shows the drawing large, so it is easy to place things. In the *Panels* tab the same drawing is scaled to
the window: positions and sizes are in per cent of the drawing, so everything stays in place, and a wide or tall
drawing gets about the same area as a Virpil panel and is never taller than the window (2.2.2 and later).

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
- If `layouts.json` has an error, the control panel says so and uses only the library drawings until it is fixed.

## Share your drawing

Drawings of more Virpil panels are very welcome – they make the library grow. Fill in the
[panel information form](https://github.com/eirikosten75/cockpitlink/issues/new?template=panel_info.yml) with the PID, the LED names and numbers and your drawing from
`layouts.json`, or open a pull request that adds a file to the `layouts` folder (see
[CONTRIBUTING.md](https://github.com/eirikosten75/cockpitlink/blob/main/CONTRIBUTING.md)). See
[Supported devices](Supported-devices) for what is already there.
