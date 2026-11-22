# Rule cookbook

Ready-made rules you can use as they are or adapt. Make them in the control panel (**New rule**), or paste them into
the `rules` list in `config.json` and press **Reload config**.

Change `device` and `led` to your own names (see **Setup** in the control panel). The colour names used here are
defined in the `colors` section of `config.json`:

```json
"colors": {
  "dimyellow":  [64, 64, 0],
  "geargreen":  [0, 64, 0],
  "gearupblue": [0, 0, 64],
  "gearred":    [255, 0, 0],
  "brakered":   [128, 0, 0],
  "navgreen":   [0, 128, 0],
  "apgreen":    [0, 128, 0]
}
```

Virpil LEDs only have four levels per colour channel – 0, 64, 128 and 255 (off, dim, medium, full) – so these are the
values worth using.

## How rules work – in 30 seconds

- A rule reads one **simvar** (or [LVAR](Using-LVARs)) and sets one **LED**.
- It has a list of **states**; the **first** one whose condition matches decides the colour.
- A state without `if` is “otherwise” and always matches – put it last.
- Conditions: `==`, `!=`, `>`, `>=`, `<`, `<=`, `between 10 90`, `moving`, `stopped`.
- `moving` is true while the value changes (and for 0.7 s after) – perfect for blinking during transitions.
- `"color": "startup"` means the LED's base colour.

## Landing gear (one LED per wheel)

Green when down and locked, dim blue when up, blinking red in transit.

```json
{
  "name": "Left gear",
  "simvar": "GEAR_LEFT_POSITION",
  "device": "cp2", "led": "gear_left",
  "states": [
    { "if": ">= 0.99", "color": "geargreen" },
    { "if": "<= 0.01", "color": "gearupblue" },
    { "color": "gearred", "blink": true }
  ]
}
```

Make the same for `GEAR_RIGHT_POSITION` and `GEAR_CENTER_POSITION`.

### Nose gear only on tricycle aircraft

Tail-draggers (Spitfire, Cub …) have no nose gear, so the nose LED should stay off. `only_if` checks another simvar
first:

```json
{
  "name": "Nose gear",
  "simvar": "GEAR_CENTER_POSITION",
  "only_if": { "simvar": "IS_TAIL_DRAGGER", "if": "== 0" },
  "otherwise": "off",
  "device": "cp2", "led": "gear_nose",
  "states": [
    { "if": ">= 0.99", "color": "geargreen" },
    { "if": "<= 0.01", "color": "gearupblue" },
    { "color": "gearred", "blink": true }
  ]
}
```

Tested with the Spitfire (LED off) and the A2A Comanche 250 (LED on).

## Flaps

Off when retracted, blinking red while moving, green when extended.

```json
{
  "name": "Left flaps",
  "simvar": "TRAILING_EDGE_FLAPS_LEFT_PERCENT",
  "device": "cp2", "led": "ind_bottom_left",
  "states": [
    { "if": "moving", "color": "gearred", "blink": true },
    { "if": "<= 0.01", "color": "off" },
    { "color": "geargreen" }
  ]
}
```

## Canopy

Green when closed, red when open, blinking while it moves.

```json
{
  "name": "Canopy",
  "simvar": "CANOPY_OPEN",
  "device": "cp2", "led": "ind_top",
  "states": [
    { "if": "moving", "color": "gearred", "blink": true },
    { "if": "<= 0.01", "color": "geargreen" },
    { "color": "brakered" }
  ]
}
```

## Parking brake

```json
{
  "name": "Parking brake",
  "simvar": "BRAKE_PARKING_POSITION",
  "device": "cp2", "led": "b1",
  "states": [{ "if": "> 0", "color": "brakered" }, { "color": "startup" }]
}
```

## Navigation lights / autopilot

Any on/off simvar works the same way – green when on, base colour when off:

```json
{
  "name": "Nav lights",
  "simvar": "LIGHT_NAV_ON",
  "device": "cp2", "led": "b2",
  "states": [{ "if": "== 1", "color": "navgreen" }, { "color": "startup" }]
}
```

Other useful on/off simvars: `AUTOPILOT_MASTER`, `LIGHT_BEACON_ON`, `LIGHT_STROBE_ON`, `LIGHT_LANDING_ON`,
`LIGHT_TAXI_ON`, `PITOT_HEAT`, `GENERAL_ENG_STARTER:1`.

## Fuel pressure warning

Red when fuel pressure is low, green when it is OK. The threshold depends on the aircraft – check the live value in
the rule editor with the engine running.

```json
{
  "name": "Fuel pressure",
  "simvar": "GENERAL_ENG_FUEL_PRESSURE:1",
  "device": "cp2", "led": "ind_center",
  "states": [{ "if": "< 8", "color": "brakered" }, { "color": "geargreen" }]
}
```

`:1` is the engine number – use `:2` for engine 2.

## Only for one aircraft

Add `"aircraft_contains"` to make a rule apply only when the aircraft title contains some text:

```json
{ "name": "Spitfire fuel button", "aircraft_contains": "Spitfire", ... }
```

For other aircraft, the LED keeps whatever it last had – combine with a rule without `aircraft_contains` higher up if
you want a default.

## Tips

- If several rules drive the same LED, the **last** one in the list wins.
- Use **dim** colours for “normal” states and **medium/full** for things that need attention.
- Use `blink` for anything in transit, so it also works for colour-blind pilots.
- Turn a rule off temporarily with the switch in the rules list (`"enabled": false`).

Have a good rule for a specific aircraft? Share it in an
[issue](https://github.com/eirikosten75/virpil-led-bridge/issues/new/choose)!
