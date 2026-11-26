# Getting started

This walks you from download to your first working LED. It takes about 15 minutes.

## 1. What you need

- Windows 10 or 11.
- Microsoft Flight Simulator 2020 or 2024.
- One or more Virpil devices with LEDs (control panels, throttles, the SharKa-50 panel …).
- **VPC Software Suite VPC-JOY-20261027 or newer** from Virpil, installed, and **the firmware of your devices updated**
  with its VPC Configuration Tool (required since bridge 2.0 – that firmware numbers the LEDs differently). It contains
  `VPC_LED_Control.exe`, which the bridge uses to set the LEDs. The control panel warns you at the top if the VPC
  software or a device's firmware is too old.

## 2. Install

**From the Microsoft Store (easiest):** install [CockpitLink from the Microsoft Store](https://apps.microsoft.com/detail/9PD2QM3K4D3X),
plug in your Virpil devices and go on to step 3 – start it from the Start menu instead of double-clicking the exe. The
Store keeps it updated.

**Or from GitHub (zip):**

1. Download `CockpitLink-vX.Y.Z.zip` from the
   [latest release](https://github.com/eirikosten75/cockpitlink/releases/latest).
2. Unzip it to a folder of your choice, for example `Documents\CockpitLink` or `C:\Program Files\CockpitLink`.
   Your settings are not kept there but in `%LOCALAPPDATA%\CockpitLink` (see below).
3. Plug in your Virpil devices before the first start.

> Windows may warn that the exe is from an unknown publisher. Choose **More info → Run anyway**. Some antivirus tools
> flag exes built with PyInstaller by mistake; add an exception for the folder if needed.

## 3. Start it

Double-click `CockpitLink.exe`. On the first start it finds your Virpil devices and writes your own
`config.json` in its data folder, `%LOCALAPPDATA%\CockpitLink` – *Settings → About → Open data folder* opens it
(version 3.1 and later; before that the files were next to the exe). Nothing opens – look for the icon in the system tray (it may be hidden under the
**^** arrow). Double-click it to open the **control panel** at http://127.0.0.1:8765/.

The version number is shown next to the title and at the top of the tray icon's right-click menu.

## 4. Check your devices

The control panel shows a card for each device the bridge found:

- **Known panels** (see [Supported devices](Supported-devices)) come complete: LED names, a drawing and example
  rules (gear, flaps, parking brake, lights and more).
- **Other devices** get the LEDs from their newest VPC Configuration Tool profile, named `led01`, `led02` … If there
  is no profile, LEDs 01–20 are guessed. Press **Setup** on the card and **Walk through one by one**: each LED blinks
  white on the real panel in turn – type a name (e.g. `b3`) and press Enter. **Try command number** finds LEDs that
  are missing.
- Devices whose profile has no LEDs (most sticks) are left out.

Plugged in a device later? Press **Find new devices** in the *Panels* tab and tick the ones to add.

If the log says it cannot find `VPC_LED_Control.exe`, fix `vpc_led_control.exe` in `config.json` (normally
`C:\Program Files (x86)\VPC Software Suite\tools\VPC_LED_Control.exe`) and press **Reload config**.

See [Supported devices](Supported-devices) for panels that already have a drawing in the control panel.

## 5. Your first rule

Let's light an LED green when the parking brake is set.

1. In the **Panels** tab, choose the panel in the list on the left and click the LED you want to use. Its rules are
   shown on the right.
2. Press **+ New rule for this LED**. The panel and LED are already filled in.
3. Name: `Parking brake`.
4. Simvar: type `parking` and choose `BRAKE_PARKING_POSITION`. With MSFS running, the current value is shown.
5. States: `> 0` → a red colour, and *otherwise (always)* → **Base colour**.
6. Press **Save rule**.

![The Panels tab with the parking brake LED chosen and its rule on the right](https://raw.githubusercontent.com/eirikosten75/cockpitlink/main/docs/images/overview-dark.png)

![The rule editor: simvar, LED, and the states with their colours](https://raw.githubusercontent.com/eirikosten75/cockpitlink/main/docs/images/rule-editor-dark.png)

Start MSFS, toggle the parking brake, and watch the LED. More examples are in the [Rule cookbook](Rule-cookbook).

## 6. Base colours

The **startup** section of `config.json` sets the colour each LED shows when no rule says otherwise – also when MSFS
is closed and when the bridge quits. A dim colour such as `dimyellow` makes the panel easy to read in the dark without
being distracting.

## 7. Start with Windows (optional)

Tick **Start with Windows** in the tray menu or in the control panel's *Settings* tab. It only affects your Windows user
and needs no admin rights. If you move the exe, tick it again.
