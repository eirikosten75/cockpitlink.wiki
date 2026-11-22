# Getting started

This walks you from download to your first working LED. It takes about 15 minutes.

## 1. What you need

- Windows 10 or 11.
- Microsoft Flight Simulator 2020 or 2024.
- One or more Virpil devices with LEDs (control panels, throttles, the SharKa-50 panel …).
- **VPC Software Suite** from Virpil, installed. It contains `VPC_LED_Control.exe`, which the bridge uses to set the
  LEDs. Use the same version as the VPC Configuration Tool your devices were set up with.

## 2. Install

1. Download `VirpilLedBridge-vX.Y.Z.zip` from the
   [latest release](https://github.com/eirikosten75/virpil-led-bridge/releases/latest).
2. Unzip it to a folder you can write to, for example `Documents\VirpilLedBridge`. Avoid `C:\Program Files` – the
   bridge saves your settings next to the exe.
3. Open `config.json` in Notepad and check that `vpc_led_control.exe` points to your `VPC_LED_Control.exe`. The default
   is `C:\Program Files (x86)\VPC Software Suite\tools\VPC_LED_Control.exe`.

> Windows may warn that the exe is from an unknown publisher. Choose **More info → Run anyway**. Some antivirus tools
> flag exes built with PyInstaller by mistake; add an exception for the folder if needed.

## 3. Start it

Double-click `VirpilLedBridge.exe`. Nothing opens – look for the icon in the system tray (it may be hidden under the
**^** arrow). Double-click it to open the **control panel** at http://127.0.0.1:8765/.

The version number is shown next to the title and at the top of the tray icon's right-click menu.

## 4. Tell the bridge about your devices

The included `config.json` is the author's own setup, so your devices will probably differ. Each device is listed with
its USB **PID** – VPC Configuration Tool shows it, and Virpil's VID is always `3344`.

1. Edit the `devices` section in `config.json` so it lists your devices (name, `vid`, `pid`) – you can start with an
   empty `leds` list. Press **Reload config** in the control panel.
2. Press **Setup** on the device's card and use **Try command number** to find the LEDs. Command numbers 05–24 are
   usually the LEDs on the board.
3. Or press **Walk through one by one**: each LED blinks white on the real panel in turn – type a name (e.g. `b3`) and
   press Enter.

See [Supported devices](Supported-devices) for panels that already have a drawing in the control panel.

## 5. Your first rule

Let's light an LED green when the parking brake is set.

1. Press **New rule**.
2. Name: `Parking brake`.
3. Panel and LED: the LED you want to use.
4. Simvar: type `parking` and choose `BRAKE_PARKING_POSITION`. With MSFS running, the current value is shown.
5. States: `> 0` → a red colour, and *otherwise (always)* → **Base colour**.
6. Press **Save rule**.

Start MSFS, toggle the parking brake, and watch the LED. More examples are in the [Rule cookbook](Rule-cookbook).

## 6. Base colours

The **startup** section of `config.json` sets the colour each LED shows when no rule says otherwise – also when MSFS
is closed and when the bridge quits. A dim colour such as `dimyellow` makes the panel easy to read in the dark without
being distracting.

## 7. Start with Windows (optional)

Tick **Start with Windows** in the tray menu or at the top of the control panel. It only affects your Windows user
and needs no admin rights. If you move the exe, tick it again.
