# FAQ and troubleshooting

## Questions

**Do I need Python?**
No. The exe from the [Releases page](https://github.com/eirikosten75/cockpitlink/releases/latest) has everything
built in. Python is only needed if you want to change the code.

**Do I need SPAD.neXt, MobiFlight or FSUIPC?**
No. The bridge reads simvars and [LVARs](Using-LVARs) directly through SimConnect. You can still use SPAD.neXt or a
script to send commands to the bridge's API (see the README).

**MSFS 2020 or 2024?**
Both use SimConnect the same way. LVAR support has been tested in MSFS 2024.

**Does it change anything in MSFS?**
No. It only reads values from the sim.

**Can several rules use the same LED?**
Yes – they are checked top to bottom and the last one that sets the LED wins.

**Why only four brightness levels?**
That is what the Virpil hardware supports: 0, 64, 128 and 255 per colour channel. Other values are rounded.

**How do I update to a new version?**
Quit the bridge, replace `CockpitLink.exe` with the new one, and start it again. From 3.1 your setup is in `%LOCALAPPDATA%\CockpitLink` (*Settings → About → Open data folder*); a setup next to the exe is copied there on the first start. Your own `config.json` is not in the zip,
so it is never overwritten – and neither is `layouts.json` with your own drawings (from 1.6 it is not in the zip either).

## Troubleshooting

**Nothing lights up**
1. Look at the **LED control status** at the top of the control panel (1.9 and later), next to *MSFS connected*.
   Green *LEDs OK · 5/5* means the LEDs are being written and all devices are plugged in. Red means
   `VPC_LED_Control.exe` is not found or writes fail; yellow means a device is not plugged in. Hover over it for
   details: the last error and which devices are missing.
2. Check the **Log** in the control panel – every LED command is logged.
3. Check that the path to `VPC_LED_Control.exe` in `config.json` is right.
4. Test by hand from a command prompt:
   `"C:\Program Files (x86)\VPC Software Suite\tools\VPC_LED_Control.exe" 3344 025B 01 00 FF 00`
   (use your own PID). If that does not light the LED, the problem is outside the bridge.

**“Could not find VPC_LED_Control.exe”**
The path in `config.json` is wrong, or the VPC Software Suite is not installed.

**The wrong LEDs light up, and the last few never do**
The device has firmware older than 20261027, which numbers the LEDs 4 higher. Bridge 2.0 needs VPC Software Suite
VPC-JOY-20261027 and updated firmware – update the firmware in VPC Configuration Tool. (The top bar says *Update
firmware* or *VPC software too old*.)

**VPC_LED_Control fails** (red *LED writes failing*)
It must be the same version as the VPC Configuration Tool your firmware setup was made with. After updating the VPC
Software Suite, update the firmware of your devices too, and check in VPC Configuration Tool that each device still
has its own profile.

**A device is shown as not plugged in** (yellow, e.g. *4/5*)
Check the cable. If you have changed the device's PID in VPC Configuration Tool, press **Find new devices** to add it
again.

**MSFS shows as not connected**
Start MSFS first and load a flight; the bridge connects automatically and retries every 5 seconds.

**A rule does nothing**
Open it in the rule editor and look at the live value and which state is highlighted. Check the device and LED names,
and that the rule is switched on.

**An LVAR always reads 0**
Probably a spelling mistake – see [Using LVARs](Using-LVARs#tips).

**The LED flickers between two colours**
Two rules (or a rule and the device itself) set the same LED. See
[Supported devices](Supported-devices#leds-controlled-by-the-device-itself).

**The control panel looks out of date**
Press F5. It also reloads itself when the bridge restarts.

**Startup takes a while**
At start, every LED gets its base colour one at a time through `VPC_LED_Control.exe`, which takes some seconds per
device.

**Antivirus or SmartScreen warning**
Exes built with PyInstaller are sometimes flagged by mistake. Choose *More info → Run anyway*, add an exception for
the folder, or run from Python.

Still stuck? [Open an issue](https://github.com/eirikosten75/cockpitlink/issues/new/choose) with the version,
your devices and the relevant lines from the log.
