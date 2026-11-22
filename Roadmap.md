# Roadmap

What is planned for Virpil LED Bridge, and what has been done. This is a spare-time project, so there are no dates –
but the order below is the plan. Ideas and feedback are welcome in the
[issues](https://github.com/eirikosten75/virpil-led-bridge/issues/new/choose).

## Next

### 1. Drawing editor in the control panel

Making a [panel drawing](Panel-drawings) today means measuring positions by hand. The plan is an **Edit drawing**
mode in the control panel:

- Drag the LEDs to where they are on the panel, and draw outlines for switches, knobs and levers.
- Optionally use a photo of your panel as a background while drawing (kept on your PC, not shared).
- Saved straight to `layouts.json`.

Together with *Walk through one by one*, anyone with a new panel can then map and draw it in a few minutes – and
share it.

### 2. A library of panel drawings

- One drawing per panel in the repository, marked **verified** (checked on a real panel) or **unverified** (made from
  pictures).
- When the bridge finds a panel, it uses the drawing from the library. Unverified drawings are clearly marked, with a
  hint to check them with *Walk through one by one*.
- Real PIDs and LED order for panels we do not have are researched first, not guessed. Contributions from owners of
  other panels are what will make the library grow – see
  [CONTRIBUTING.md](https://github.com/eirikosten75/virpil-led-bridge/blob/main/CONTRIBUTING.md).

## Done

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

See [CHANGELOG.md](https://github.com/eirikosten75/virpil-led-bridge/blob/main/CHANGELOG.md) for details.
