# Roadmap

What is planned for CockpitLink, and what has been done. This is a spare-time project, so there are no dates –
but the order below is the plan. Ideas and feedback are welcome in the
[issues](https://github.com/eirikosten75/cockpitlink/issues/new/choose).

## Next

### More panels in the library

The library has the panels and the grip that have been checked on real hardware, and – since 1.8 – unverified
drawings of Control Panel #3, the VMAX Prime Throttle, the Vector modules, the VEGA yoke handle and the FLNKR grip, made
from pictures. They become verified when owners check them and send in PIDs and LED numbers with the [panel information form](https://github.com/eirikosten75/cockpitlink/issues/new?template=panel_info.yml).

## Done

- **3.2** – In the [Microsoft Store](https://apps.microsoft.com/detail/9PD2QM3K4D3X) since 26 November 2026; an MSIX
  package is built with each release; a privacy policy.
- **3.1** – Your setup is kept in `%LOCALAPPDATA%\CockpitLink` (portable mode with `portable.txt`), with *Open data
  folder* in Settings and the tray – the groundwork for the Microsoft Store version.
- **3.0.1** – New logo.
- **3.0** – New name: Virpil LED Bridge is now **CockpitLink**. Same program, settings and files; files exported
  before 3.0 can still be imported.
- **2.2.1 / 2.2.2** – The control panel follows the window size, also on phones; drawings of any shape fit the
  Panels tab.
- **2.2** – New layout for the Panels tab: choose a panel on the left, click an LED and see and make
  its rules on the right.
- **2.1** – [Back up and share](Back-up-and-share): export the whole setup or one panel to a file, and import
  it with a preview of what changes.
- **2.0** – Made for Virpil firmware 20261027 (VPC-JOY-20261027, required): its LED numbers 01–20 are used
  everywhere, older configs are converted, and the control panel warns about old VPC software or firmware.
- **1.9** – LED control status in the top bar (VPC_LED_Control found, writes OK, devices plugged in).
- **1.8** – Grip LEDs on stick bases, *Use a library drawing*, and more devices in the drawing library (see
  [Supported devices](Supported-devices)).
- **1.7** – [Aircraft profiles](Aircraft-profiles): extra rules for some aircraft, switched automatically from the
  aircraft name or by hand, with export and import. The control panel is organised in tabs.
- **1.6** – [Library of panel drawings](Panel-drawings), marked verified or unverified; library drawings can be
  changed to suit your panel, and reset again. A form for sending in new panels.
- **1.5** – [Drawing editor](Panel-drawings) in the control panel: drag LEDs into place, draw boxes and trace a photo
  of your own panel – no more measuring by hand.
- **1.4** – Automatic device detection: a starter `config.json` from the connected devices, and **Find new
  devices** in the control panel. `config.json` is no longer shipped, so updates never overwrite it.
- **1.3.3** – Faster start and quit: panels are written in parallel, and LEDs driven by rules come first
  (about 35 s → 15 s with five panels).
- **1.3.2** – Accessibility: keyboard-reachable LEDs, screen-reader labels, reduced motion. Releases are built by
  GitHub Actions.
- **1.3.1** – Version number in the control panel and the tray menu.
- **1.3** – [LVARs](Using-LVARs) in rules, read directly through SimConnect.
- **1.2** – First public release: rules, control panel, LED setup, panel drawings in `layouts.json`,
  *Start with Windows*.

See [CHANGELOG.md](https://github.com/eirikosten75/cockpitlink/blob/main/CHANGELOG.md) for details.
