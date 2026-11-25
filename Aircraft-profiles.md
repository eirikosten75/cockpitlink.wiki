# Aircraft profiles

Out of the box the bridge uses **one set of rules for every aircraft** – gear, flaps, parking brake and lights work
the same way in most aircraft, so for most people that is all they need.

Some aircraft are different: the A320's parking brake is an LVAR, a helicopter has no flaps, a warbird wants other
colours. For those you can make an **aircraft profile** – extra rules that are used only in that aircraft.

> **Needs MSFS and SimConnect:** the profile is chosen from the aircraft name, which the bridge reads from MSFS through
> SimConnect. Automatic switching therefore only works while MSFS is running and the bridge is connected (the top bar
> shows *MSFS connected* and the aircraft). You can always choose a profile by hand, but like all rules, its rules only
> drive the LEDs while MSFS is connected.

## Turn profiles on

Open the **Settings** tab and tick **Use aircraft profiles**. It is off by default; with it off, the bridge works
exactly as before. Turning it off again keeps your profiles, so you can turn them back on later.

## Make a profile

1. Start MSFS and load the aircraft.
2. Open the **Rules** tab and press **+ Profile for this aircraft**. The profile gets the aircraft's name, and the full
   aircraft title is used to recognise it.
3. Shorten the **Aircraft names** if you like – e.g. `Fenix A320` instead of the full title with the livery, so all
   liveries match. Several names are separated by commas: `Fenix A320, FBW A32NX`. Upper/lower case does not matter.
4. Press **New rule** to add rules to the profile, or **Copy rules from all aircraft** to start from a copy and change
   what you need.

## How a profile works

A profile **builds on the rules for all aircraft**:

- The profile's rules **take over the LEDs they drive**.
- **Every other LED keeps the rules for all aircraft.**

So a profile only needs the rules that are different. Example: your *All aircraft* rules light gear, flaps, parking
brake and lights. The *Fenix A320* profile has one rule – the parking brake from an LVAR. In the A320, gear, flaps and
lights work as always, and the parking brake LED follows the LVAR.

While a profile is in use, the rules it takes over are marked **Not used now** in the *All aircraft* tab.

If you would rather have a profile start from scratch, set **Other LEDs** to *only this profile's rules*.

## Automatic or by hand

The **Profile** list at the top of the page (also in the tray icon's menu) shows what is in use:

| Choice | What happens |
|---|---|
| **Automatic** | When the aircraft changes, the first profile whose aircraft names appear in the title is used. No match: the rules for all aircraft. |
| **All aircraft** | Only the rules for all aircraft, whatever the aircraft. |
| *A profile* | That profile, whatever the aircraft. |

A choice made by hand **stays – also after a restart – until you choose Automatic again**. That is handy for testing
a profile without loading the aircraft, or for an aircraft whose name changes with each livery.

Profiles higher in the list win when several match. Change the order with **Move up** / **Move down** in the profile's
settings.

## Share a profile

- **Export …** in a profile's settings saves it as a `.cockpitlink-profile.json` file.
- **Import …** in the Rules tab adds a profile from such a file.

Devices are matched by their name in `config.json`, their USB PID or their product name. Rules for devices or LEDs you
do not have are left out, and the message after the import says which. Custom colours used by the profile come along.

Made a good profile for a popular aircraft? Share it in an
[issue](https://github.com/eirikosten75/cockpitlink/issues/new/choose) so others can use it.

## In config.json

```json
"profiles_enabled": true,
"profile_select": "auto",
"profiles": [
  {
    "name": "Fenix A320",
    "match": ["Fenix A320", "FBW A32NX"],
    "rules": [
      { "name": "Parking brake (A320)", "simvar": "L:S_MIP_PARKING_BRAKE", "device": "cp2", "led": "b5",
        "states": [ { "if": "== 1", "color": "red" }, { "color": "startup" } ] }
    ]
  }
]
```

- `profile_select`: `auto`, `default` (all aircraft) or a profile name.
- `mode`: `"replace"` for a profile that uses only its own rules (default: builds on the rules for all aircraft).
- `enabled: false` keeps a profile without using it.

The LVAR in the example is for illustration – check the real name for your aircraft (see [Using LVARs](Using-LVARs)).

The older rule option *Only when the aircraft name contains …* (`aircraft_contains`) still works for single rules.
