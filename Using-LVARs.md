# Using LVARs

Many aircraft – FlyingIron, A2A, PMDG, Fenix, FlyByWire and others – keep the state of their own systems in **L-variables**
(LVARs) instead of the standard simvars. Since version 1.3 rules can use them directly.

## How it works

Write the LVAR's name with `L:` in front where you would normally choose a simvar:

```json
{
  "name": "Fuel indicator test button",
  "simvar": "L:FUEL_IndicatorButton_IsDown",
  "device": "cp2", "led": "b3",
  "states": [{ "if": "== 1", "color": "navgreen" }, { "color": "startup" }]
}
```

In the rule editor, type `L:` and the name in the simvar field and press Enter. SPAD.neXt's notation
`LVAR:FUEL_IndicatorButton_IsDown` is accepted too and converted automatically. The current value is shown live, and
all conditions work – including `moving` for blinking.

LVARs are read straight from MSFS through SimConnect. **No SPAD.neXt, MobiFlight or other WASM module is needed**
(tested in MSFS 2024).

## Finding LVAR names

MSFS has no list of the LVARs an aircraft uses, so the bridge cannot search for them or check that a name exists.
Ways to find them:

- **SPAD.neXt** – its data browser lists the LVARs of the loaded aircraft with live values. Flip a switch in the
  cockpit and see which one changes.
- **MSFS Developer Mode** – *Tools → Behaviors* shows the LVARs of the cockpit element under the mouse.
- **The aircraft's documentation or forums** – many developers publish their LVAR lists.
- **MobiFlight's HubHop** (hubhop.mobiflight.com) – a community database of LVARs and events per aircraft.

## Tips

- **The value stays at 0?** Check the spelling – LVAR names are case-sensitive in some aircraft, and a misspelt name
  simply reads 0. Then check that the LVAR actually changes in SPAD.neXt or Developer Mode.
- **Use `aircraft_contains`** for LVAR rules, since the LVAR only exists in that aircraft.
- **Gauges that move slowly** (pressures, temperatures) work well with `<` / `>` thresholds. Watch the live value in
  the rule editor to choose the threshold.
- **Buttons** that are only “down” while pressed are usually `1` while held and `0` otherwise.

## Example: FlyingIron Spitfire Mk.IX

Tested LVARs (MSFS 2024):

| LVAR | What it does |
|---|---|
| `L:FUEL_IndicatorButton_IsDown` | 1 while the fuel indicator test button is held, otherwise 0 |
| `L:FuelPumpPressure` | Rises to about 3 when the fuel pump runs, then falls slowly to 0 |

Found more useful LVARs for an aircraft? Please add them here or share them in an
[issue](https://github.com/eirikosten75/virpil-led-bridge/issues/new/choose).
