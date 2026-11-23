# Supported devices

Any Virpil device whose LEDs can be set with `VPC_LED_Control.exe` should work. The devices below have been tested
and are in the [drawing library](Panel-drawings), so they get a ready-made drawing in the control panel.

| Device | PID | LEDs (command numbers) | Drawing |
|---|---|---|---|
| VPC Control Panel #2 | `025B` | 17 (01–17): B1–B10, three gear LEDs, four small indicators | ✅ |
| VPC Control Panel #1 (right) | `0259` | 12 (01–12): B1–B12 | ✅ |
| VPC Control Panel #1 (left) | `8259` | 12 (01–12): B1–B12 | ✅ (same as `0259`) |
| VPC SharKa-50 Panel | `025D` | 10 (01–10): B1–B8, RST, DIR | ✅ |
| VPC MongoosT-50CM3 throttle | `0198` | 6 (01–06): B1–B6 | ✅ |
| VPC WarBRD Grip (on a stick base) | the base's PID | 1 (01): the LED at the top | ✅ (1.8) |

The command numbers are those of Virpil firmware 20261027 (required since bridge 2.0), the same as VPC Configuration
Tool shows: the LEDs on the board are 01–20, slave boards start at 21. (Older firmware used 05–24; bridge 2.0 converts an
older `config.json` automatically.) The mapping from command number to the physical button is in `config.example.json`, and was checked against
the real panels. These panels are set up complete when the bridge finds them – by PID, or by product name if the
PID has been changed.

## Drawings not yet checked on real hardware (1.8)

These are in the drawing library, made from pictures and marked **unverified** – the control panel says so under the
drawing. If you own one, please check the LEDs with **Setup → Walk through one by one** and send what you find with the
[panel information form](https://github.com/eirikosten75/virpil-led-bridge/issues/new?template=panel_info.yml), so the drawing can be marked verified.

| Device | How the bridge finds it | LEDs (assumed) |
|---|---|---|
| VPC Control Panel #3 | product name *VPC Control Panel 3* | 10: B1–B4, B8–B13 (as on the SharKa-50 Panel) |
| VPC VMAX Prime Throttle | product name *VPC VMAX Prime Throttle* | 6 KEYBOARD buttons (01–06, as on the MongoosT-50CM3) |
| Vector Gear / Lighting / Engine MCP | choose by hand (*Use a library drawing*) | names only, numbers not known |
| Constellation VEGA Yoke Handle | choose by hand | 6 buttons, numbers not known |
| FLNKR Grip | choose by hand | 2 (grip LEDs 01 and 02) |

## Grips and stick bases (1.8)

Many grips have LEDs, and grips can be moved between bases. The grip's LEDs belong to the base it sits on, as
command numbers **01–04** (one LED tested: the VPC WarBRD Grip's LED is 01).

- **Find new devices** lists stick bases too, with `grip_led1`–`grip_led4`. They are not ticked, because many grips have
  no LEDs – tick the base if yours has some.
- If the base's VPC profile says which grip it has and the library knows that grip, its drawing and LED names are used
  straight away. Otherwise, choose the grip's drawing with **Drawings → Use a library drawing**, and check which LEDs
  the grip really has with *Walk through one by one*.

## Your device is not in the list?

It will most likely still work:

1. The bridge finds it on the first start, or with **Find new devices** in the control panel's *Panels* tab, and takes its LEDs from
   the VPC Configuration Tool profile.
2. Use **Setup → Try command number** or **Walk through one by one** in the control panel to find and name its LEDs.
3. It is shown as a grid in the control panel. If a drawing in the library fits (e.g. a module or grip), choose it with
   **Drawings → Use a library drawing**; otherwise press **Make drawing** on its card to draw it yourself – see
   [Panel drawings](Panel-drawings).

When you have it working, please send its details with the [panel information form](https://github.com/eirikosten75/virpil-led-bridge/issues/new?template=panel_info.yml), so it can be
added to the library and to this list.

## LEDs controlled by the device itself

If a button's LED is set to react to the button in VPC Configuration Tool, the device and the bridge may fight over
it. Set the LEDs you want to drive from the bridge to be externally controlled in VPC Configuration Tool.
