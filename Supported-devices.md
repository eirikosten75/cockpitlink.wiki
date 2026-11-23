# Supported devices

Any Virpil device whose LEDs can be set with `VPC_LED_Control.exe` should work. The devices below have been tested
and are in the [drawing library](Panel-drawings), so they get a ready-made drawing in the control panel.

| Device | PID | LEDs (command numbers) | Drawing |
|---|---|---|---|
| VPC Control Panel #2 | `025B` | 17 (05–21): B1–B10, three gear LEDs, four small indicators | ✅ |
| VPC Control Panel #1 (right) | `0259` | 12 (05–16): B1–B12 | ✅ |
| VPC Control Panel #1 (left) | `8259` | 12 (05–16): B1–B12 | ✅ (same as `0259`) |
| VPC SharKa-50 Panel | `025D` | 10 (05–14): B1–B8, RST, DIR | ✅ |
| VPC MongoosT-50CM3 throttle | `0198` | 6 (05–10): B1–B6 | ✅ |

Command numbers 01–04 are the device LEDs and 05–24 the LEDs on the board, in the same order as in VPC Configuration
Tool. The mapping from command number to the physical button is in `config.example.json`, and was checked against
the real panels. These panels are set up complete when the bridge finds them – by PID, or by product name if the
PID has been changed.

## Your device is not in the list?

It will most likely still work:

1. The bridge finds it on the first start, or with **Find new devices** in the control panel's *Panels* tab, and takes its LEDs from
   the VPC Configuration Tool profile.
2. Use **Setup → Try command number** or **Walk through one by one** in the control panel to find and name its LEDs.
3. It is shown as a grid in the control panel. Press **Make drawing** on its card to draw it yourself – see [Panel drawings](Panel-drawings).

When you have it working, please send its details with the [panel information form](https://github.com/eirikosten75/virpil-led-bridge/issues/new?template=panel_info.yml), so it can be
added to the library and to this list.

## LEDs controlled by the device itself

If a button's LED is set to react to the button in VPC Configuration Tool, the device and the bridge may fight over
it. Set the LEDs you want to drive from the bridge to be externally controlled in VPC Configuration Tool.
