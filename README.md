# ha-battery-shopping-list

A Home Assistant dashboard that answers one question before a trip to the store:
**which batteries do I need, and how many?**

Set a threshold, and the shopping list, the device list and the "Soon" column all
follow it. Battery data comes from the
[Battery Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) integration.

![Battery dashboard: buy threshold, shopping list and devices to service on the left; other batteries by charge level on the right](docs/images/battery-dashboard.png)

*Threshold at 25%: nothing to buy today, but three CR2450s (amber) will be needed soon.*

## Files

| File | Version | Goes in |
| :--- | :--- | :--- |
| `packages/battery_notes_management.yaml` | v3.2.1 | `/config/packages/` |
| `dashboard/view_battery.yaml` | R06.1 | `/config/dashboard/` |

The version is on line 3 of each file. **Line 2 says `PACKAGE` or `DASHBOARD`: check
it before pasting, so the right contents go in the right file.**

Some editors show `/config` as `/homeassistant`. They are the same folder.

## Requirements

Running on Home Assistant Core 2026.11.3 with Battery Notes 3.9.1.

Integration (HACS):

- Battery Notes, set up for each battery-powered device

Dashboard cards (HACS):

- Mushroom
- Auto Entities
- Template Entity Row
- Card Mod
- Config Template Card
- Expander Card

## Install or update

1. Back up your current copies of both files.
2. Copy the package to `/config/packages/battery_notes_management.yaml`. Keep only one
   copy in that folder.
3. If packages are not already enabled, add this to `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

4. In **Developer tools > YAML**, check the configuration. Fix any warning before you
   restart.
5. Restart Home Assistant if the package changed.
6. Copy the view to `/config/dashboard/view_battery.yaml` and include it in the `views:`
   list of your YAML dashboard.
7. Open the dashboard and choose **Refresh** from the three-dot menu. Reloading the
   browser alone may not pick up a changed view file.

Changing files in this repository does not change Home Assistant. Copy them across.

### First install only

- Set **Buy batteries at or below** on the dashboard. A new helper starts at 0%.
- The threshold watchdog (automation 7) reads
  `sensor.summer_shed_climate_battery_plus` and expects a global low threshold of 25%.
  Change both to suit your own devices.

## How it works

| Setting | Where | What it does |
| :--- | :--- | :--- |
| Buy batteries at or below | Top of the dashboard | Sets what counts as "Buy now" |
| Show batteries up to | Dashboard > Settings | Sets how much of the right-hand list is open |
| Soon range | Package, under `SOON RANGE` | 20 points above the buy threshold, up to 90% |
| Low-battery alert | Battery Notes settings | Separate from the dashboard; 25% |

- **Buy now:** at or below the buy threshold.
- **Soon:** the next 20 points above it, never higher than 90%. With a threshold of 90%
  or more, the Soon column disappears.
- **Show batteries up to** never hides a Soon battery, even if set lower.
- Rechargeable and irreplaceable batteries stay off the shopping list and are never
  marked Soon. They still appear under "Devices Requiring Batteries" when low.

The package also holds seven automations: low-battery and not-reported notifications,
the daily checks behind them, marking batteries as replaced when the level rises, and
the threshold watchdog.

## Design decisions

Please keep these when making changes:

- **Colour means attention.** Red = buy now, amber = soon, grey = nothing to do. Healthy
  batteries are grey on purpose.
- **Two columns, designed for desktop.** The aim is to avoid scrolling. Phone layout is
  not a priority.
- **Shopping comes first.** The left column holds the threshold, shopping list and
  devices to service. Everything else is on the right.
- **The buy threshold is the main control** and stays visible.
- **No device appears in both columns.**
- **Entity IDs and unique IDs do not change,** so history and automations keep working.
- **Dashboard settings never affect notifications.**

## Troubleshooting

| Problem | Likely cause |
| :--- | :--- |
| `Invalid package definition ... at 'title'` | The dashboard was pasted into the package file |
| `sensor.battery_notes_soon_limit` is missing or `unknown` | The package is not loaded, or is older than v3.2 |
| The dashboard does not change after an edit | Choose **Refresh** from the three-dot menu, then reload |
| Tables show grid lines | Card Mod is not loading |
| The watchdog warns that the summer shed sensor is missing | That entity ID was changed; update automation 7 |

## Keep private files out

Never commit `secrets.yaml`, `.storage/`, `home-assistant_v2.db`, log files or backups.
