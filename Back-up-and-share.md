# Back up and share

Your setup – devices, LED names, rules, aircraft profiles, base colours, your own colours and drawings – can be saved
in one file. Use it to keep a copy before you change things, to move the bridge to another PC, or to share a panel with
another Virpil owner.

## Export

- **Everything:** *Settings → Back up and share → Export setup …* saves a file called
  `VirpilLedBridge-setup-<date>.vlb-setup.json`. It holds all your devices with their LED names, the rules for all
  aircraft, your aircraft profiles, base colours, your own colours, your drawings from `layouts.json` and the general
  settings (update rate, blink speed, the colours when MSFS is not connected and on exit, profiles on/off).
- **One panel:** choose the panel in the **Panels** tab and press **Export** above its drawing. The file holds that panel's LED names,
  its drawing (if you made or changed one), the rules that drive its LEDs – also those in aircraft profiles – its base
  colour, and the colours of your own those rules use.

Not in the file: the path to `VPC_LED_Control.exe` and the ports of the bridge (they belong to each PC), and photos
traced in the drawing editor (they stay on your PC).

## Import

*Settings → Back up and share → Import …* reads either kind of file. Nothing is changed until you press **Import** –
first you see what is in the file:

- **Each device in the file** is matched to one of yours: same key and PID first, then the same PID, then the same
  name. For each one, choose:
  - **Replace** – your device gets the file's LED names, drawing, rules and base colour. Its own rules (also in
    aircraft profiles) are removed. It keeps its USB IDs, so it works even if the PID in the file is different.
  - **Add as a new device** – when nothing matches.
  - **Skip** – leave it out, with its rules.
- **Aircraft profiles** in the file are added; a profile with the same name as one of yours gets the imported rules
  added to it.
- **Own colours** are added. If you already have a colour with the same name, yours is kept.
- **General settings** are only imported when you tick *Also import the settings* (whole-setup files only).

`config.json` and `layouts.json` are backed up to the `backups` folder first, so you can always go back. A file made
for the old Virpil firmware (before VPC-JOY-20261027) has its LED numbers converted (05–24 → 01–20).

> Aircraft profiles on their own are shared from the **Rules** tab (*Export …* / *Import …*), see
> [Aircraft profiles](Aircraft-profiles).

## Sharing a panel with another owner

1. Set the panel up the way you like it – LED names, drawing, rules and base colour.
2. Press **Export** on its card and send the file.
3. The other owner chooses *Settings → Import …*, and *Replace* for their panel.

If you think the drawing and LED names would help everyone with that panel, send them in with the
[panel information form](https://github.com/eirikosten75/virpil-led-bridge/issues/new?template=panel_info.yml) too,
so they can go into the library.
