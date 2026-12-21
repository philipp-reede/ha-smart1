# smart1 EMS for Home Assistant

[![CI](https://github.com/philipp-reede/ha-smart1/actions/workflows/ci.yml/badge.svg)](https://github.com/philipp-reede/ha-smart1/actions/workflows/ci.yml)
[![HACS validation](https://github.com/philipp-reede/ha-smart1/actions/workflows/validate.yml/badge.svg)](https://github.com/philipp-reede/ha-smart1/actions/workflows/validate.yml)
[![Latest release](https://img.shields.io/github/v/release/philipp-reede/ha-smart1?display_name=tag&sort=semver)](https://github.com/philipp-reede/ha-smart1/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/philipp-reede/ha-smart1/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/custom_components/smart1_ems/brand/icon.png" width="128" alt="smart1 EMS integration icon">
</p>

An unofficial, read-only Home Assistant integration for the smart1 energy
management system. It reads measurements from the smart1 CSV portal API and
represents the complete EMS, including photovoltaic production, grid exchange,
battery, wallbox, heat pump and auxiliary heating.

> **Unofficial community project:** This integration is not an official smart1
> release and is not affiliated with or endorsed by smart1. It is built against
> the [official smart1 CSV portal API documentation](https://data.smart1.eu/s/W3M4E8EkqMAPWqL?dir=/01%20SOFTWARE%20%26%20FIRMWARE/02%20PORTAL&editing=false&openfile=true).

> **Development disclosure:** The entire integration was created through an
> AI-assisted vibe-coding workflow with OpenAI Codex. Changes are covered by
> automated tests and validated against a real smart1 installation.

> This project is an early public beta. It has been validated repeatedly with
> one real smart1 installation and Home Assistant Core 2026.7.4, 2026.8.3,
> 2026.9.3, 2026.10.2 and 2026.11. Home Assistant OS 18.3 was confirmed with
> Core 2026.9.3.

[Deutsche Anleitung](docs/README.de.md) ·
[Installation](#installation-with-marketplace-or-hacs) ·
[Screenshots](#screenshots) ·
[Energy Dashboard](#energy-dashboard) ·
[Troubleshooting](#troubleshooting) ·
[Roadmap](#roadmap)

## At a glance

| | |
| --- | --- |
| Access | Read-only cloud polling through the official CSV portal API |
| Setup | Home Assistant UI with a masked personal API key |
| Devices | EMS, PV, inverter, grid, battery, wallbox, heat pump and auxiliary heater |
| Energy Dashboard | PV, grid, battery and selected individual consumers |
| Energy history | Automatic import of up to 365 days of Energy Dashboard energy and hourly power statistics |
| Tested hardware | M-TEC Energy Hero, Energy Butler, Energy Heater, AP440 heat pump and KEBA wallbox |

## Features

- UI-based setup using a personal smart1 portal API key
- Automatic plant and measurement-point discovery
- Initial Energy Dashboard role selection with detected recommendations;
  selections remain editable later from the integration's Configure dialog
- Home Assistant devices for the EMS, PV, grid, battery, wallbox, heat pump and
  auxiliary heater
- Optional physical inverter devices discovered from the documented inverter
  endpoint, with per-string AC/DC power, DC voltage and inverter temperature
  diagnostic sensors
- Stable physical-inverter device identities when the portal changes only the
  letter case or numeric zero-padding of an inverter ID. Equivalent legacy
  registry devices are consolidated while retaining entity assignments, areas
  and user customizations
- Optional PV module-field diagnostics for installed capacity, azimuth, tilt
  and configured shadow intervals
- Optional static diagnostics for active inverter bus systems and their
  documented manufacturer protocols
- Automatic retry and recovery when optional inverter, module-field or bus
  topology is temporarily unavailable during setup
- Bounded sequential live polling with short retries for transient portal
  overload responses, avoiding oversized all-points requests on larger systems
- Live power, energy, temperature, percentage and diagnostic sensors where the
  portal exposes suitable points
- Battery state of charge detected from the structured smart1 `SOC` signal
- Exact PV production from the documented cumulative photovoltaic endpoint
- Energy Dashboard statistics for grid import/export, battery charge/discharge,
  wallbox, heat pump and auxiliary-heater consumption
- Automatic background import of up to 365 days of Energy Dashboard energy
  history, with persistent catch-up after longer Home Assistant or portal
  outages
- Safe hourly external power history for photovoltaic production, signed grid
  power and signed battery power without overwriting Recorder-owned live-entity
  statistics
- Persistent, bounded daily single-day probes for time-zone and local-day
  boundaries that cannot yet be reconstructed safely. The affected energy role
  remains unchanged while independent roles continue to update
- Redacted Home Assistant diagnostics without API keys, plant IDs, linear IDs or
  measurement values

All portal access is read-only. The integration does not expose controls,
switches or commands.

## Screenshots

**Masked API-key setup**

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/setup-api-key.jpg" width="720" alt="smart1 EMS setup with a masked API-key field">
</p>

<details>
  <summary><strong>Suggested power points for derived-energy roles during setup</strong></summary>
  <p align="center">
    <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/setup-energy-roles.png" width="500" alt="Initial smart1 EMS setup showing suggested measurement points for grid import and export, battery charge and discharge, wallbox, heat pump and auxiliary-heater energy">
  </p>
</details>

**Automatically discovered devices**

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/device-overview.jpg" width="900" alt="Home Assistant device overview for smart1 EMS">
</p>

<details>
  <summary><strong>Battery Energy Dashboard configuration with live power</strong></summary>
  <p align="center">
    <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/energy-battery.jpg" width="500" alt="Battery charge, discharge, live power and state-of-charge configuration">
  </p>
</details>

## Compatibility

The integration uses the common, officially documented smart1 CSV portal API
and should therefore work with all smart1 portals that expose the documented
endpoints and compatible measurement metadata. Real-world validation has so far
been limited to one installation:

| Component | Tested hardware | Tested versions | Validation | Evidence |
| --- | --- | --- | --- | --- |
| EMS and portal | M-TEC Energy Hero PV V2 EMS | Hardware `RevA.2024`, software `1.28.57` and `1.28.59` | Real-world tested | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Inverter and battery storage | M-TEC Energy Butler 20 kW 3G40 | Firmware `V04.02.00.02-V23.54.05.00` | Real-world tested | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Auxiliary heating | M-TEC Energy Heater 9 kW 3P 1G | Hardware `V12.12`, firmware `V47.22.18.24` | Real-world tested | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| EV charging | KEBA P40 M-TEC | Software `1.4.5` through release `1.5.2`; all intervening releases tested without observed functional limitations | Real-world tested | [#13 for 1.4.5](https://github.com/philipp-reede/ha-smart1/issues/13); versions through 1.5.2 reported 2026-11-05 |
| Heat pump | M-TEC AP440 | Not reported | Real-world tested | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Home Assistant host | Home Assistant OS | Core `2026.7.4`, `2026.8.3`, `2026.9.3`, `2026.10.2` and `2026.11`; OS `18.3` and Supervisor `2026.09.2` tested with Core `2026.9.3` | Real-world tested | [#13 through Core 2026.9.3](https://github.com/philipp-reede/ha-smart1/issues/13); Core 2026.10.2 setup test reported 2026-10-19; Core 2026.11 migration and Marketplace installation tests reported 2026-11-05 |

These are confirmed test combinations, not minimum version requirements.
Report [#13](https://github.com/philipp-reede/ha-smart1/issues/13) used
smart1 EMS `v0.6.1` with Home Assistant Core `2026.7.4` on `portal.smart1.eu`.
The same installation was retested successfully with Energy Hero software
`1.28.59` and Home Assistant Core `2026.8.3`. The latest reference test upgraded
smart1 EMS in place from `v0.6.6` to `v0.7.0` on Home Assistant OS `18.3`,
Supervisor `2026.09.2` and Home Assistant Core `2026.9.3`. It confirmed stable
startup without integration warnings or observed anomalies, unchanged
plausible device and entity assignments, all seven Energy Dashboard roles,
completed photovoltaic and derived-energy history imports, and an Energy
Dashboard without anomalies.
The redacted diagnostic reported 77 measurement points, one inverter with two
active strings and two complete module fields. Its PV probe covered all 288
five-minute samples of the previous day without gaps and differed from the
exact daily total by only 0.78%. Reauthentication was not triggered during this
normal upgrade test. The full test history is documented in
[compatibility report #13](https://github.com/philipp-reede/ha-smart1/issues/13#issuecomment-5828037865).

In a separate follow-up test, the initial setup, including confirmation of all
seven suggested derived-energy roles, was completed successfully with Home
Assistant Core `2026.10.2`.

Two Home Assistant Core `2026.11` follow-up tests also succeeded. On the
production system, smart1 EMS `v0.9.3` continued to work after the Core upgrade
and then updated successfully to `v0.9.4`. On a separate test system,
`v0.9.4` installed successfully through the built-in Marketplace after the
previous `custom_components/smart1_ems` directory had been removed.

The KEBA P40 M-TEC wallbox was also updated from software `1.4.5` through
release `1.5.2`. Every intervening release operated without observed
functional limitations.

Active inverter-bus configurations, installations with multiple inverters and
other smart1 portal or hardware combinations have not yet been confirmed on a
real installation.

Other smart1 installations and hardware combinations may use different point
names or interface metadata. Diagnostic reports from those systems are welcome
and help extend the discovery rules. Please use the
[compatibility report](https://github.com/philipp-reede/ha-smart1/issues/new?template=compatibility_report.yml)
for successful or partially successful tests.

## Installation with Marketplace or HACS

smart1 EMS is available in the community catalog used by Home Assistant's
built-in Marketplace starting with Core 2026.11 and by HACS on earlier Core
versions:

[![Open your Home Assistant instance and open this repository in Marketplace or HACS](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=philipp-reede&repository=ha-smart1&category=integration)

### Home Assistant Core 2026.11 and later

1. Open **Settings → Marketplace** and accept the community-content warning
   if Home Assistant shows it.
2. Search for **smart1 EMS**, open its repository page and select **Install**.
3. Confirm the version and select **Install** again.
4. Continue with the integration setup page that opens after installation.

The config flow lets a new Marketplace installation load without a restart.
After updating or removing an already loaded integration, follow the repair
shown by Home Assistant to restart when required.

### Home Assistant Core 2026.10 and earlier

1. Open HACS in Home Assistant.
2. Search for **smart1 EMS** under integrations.
3. Select **Download**.
4. Restart Home Assistant.

The former custom-repository step is no longer required. When a system with
HACS is upgraded to Home Assistant 2026.11, Marketplace automatically takes
over installed repositories, custom repositories and update entities. Existing
installations continue to receive updates and do not need to be reinstalled.
The button above intentionally keeps the cross-version `hacs_repository` link:
it opens HACS before Core 2026.11 and Marketplace starting with Core 2026.11.

## Manual installation

Copy `custom_components/smart1_ems` from this repository into the
`custom_components` directory of your Home Assistant configuration, then
restart Home Assistant.

## Configuration

Using the smart1 CSV portal API does not require a separate license or a
Portal Premium subscription. You still need a personal API key with access to
your installation.

1. In Home Assistant, open **Settings → Devices & services**.
2. Select **Add integration** and search for **smart1 EMS**.
3. Enter your personal API key from the smart1 portal. The field is masked and
   the key is stored in the Home Assistant config entry.
4. If the key has access to multiple installations, select the desired plant.
5. In **Configure derived energy**, review the suggested power points for the
   detected Energy Dashboard roles. Leave a role set to **—** if it should
   remain disabled. The selected points are used to calculate energy from the
   five-minute power history. Confirm the page to finish setup; the selections
   can be changed later through **Configure**.

Each plant can be configured only once. If the portal later rejects the stored
key, Home Assistant opens a repair flow. The replacement key is saved only if
it still provides access to the same plant; devices, entities and Energy
Dashboard statistics keep their existing identities.

Live entities are available after setup. The energy-history import starts in
the background and also runs automatically after future Home Assistant
restarts. Depending on portal response times, the first import can take several
minutes.

## Energy Dashboard

During initial setup, the integration suggests and preselects detected power
points for the available energy roles. The selection remains explicit because
a smart1 installation can expose multiple measurement paths for the same
physical device. To review or change the selections later, open **Settings →
Devices & services → smart1 EMS → Configure**.

After saving the roles, add these statistics in **Settings → Dashboards →
Energy**:

| Energy Dashboard section | smart1 EMS statistic |
| --- | --- |
| Solar production | smart1 EMS PV production |
| Grid consumption | smart1 EMS grid import |
| Return to grid | smart1 EMS grid export |
| Energy going into the battery | smart1 EMS battery charge |
| Energy coming out of the battery | smart1 EMS battery discharge |
| Individual devices | Wallbox, heat pump and auxiliary-heater consumption |

The PV total is taken from the documented cumulative endpoint. To keep the
Energy Dashboard's hourly flow calculation consistent, that exact daily total
is distributed across the measured five-minute PV power profile.

Other energy totals are estimates calculated from five-minute power samples
using guarded trapezoidal integration. Gaps longer than 15 minutes are not
bridged, so incomplete portal data can make these totals lower than actual
consumption. Changing a selected source creates a new statistic rather than
combining measurements from different sources.

The integration also imports up to 365 days of hourly external power statistics
for photovoltaic production, signed grid power (consumption minus return to
grid) and signed battery power (discharge minus charge). It never backfills or
overwrites Recorder-owned statistics of the live power entities.

According to smart1's customer notice and subsequent clarification, starting
January 1, 2027, the portal retains five-minute detail data for 12 months both
without a Premium subscription and with Portal Premium Basic. Smart1 expects
historical PV daily totals to remain accessible after the Premium Basic
subscription expires; this has not yet been verified in practice.
The integration requests up to 365 days of
history, subject to what the portal still makes available through the API.
Monthly and yearly totals cannot replace the detail needed for hourly
statistics. Statistics already imported into Home Assistant are unaffected
by the portal's retention limit.

Select the desired statistic manually under **Power / Power sources** in the
Energy Dashboard settings. The integration does not change this preference
automatically. Home Assistant supports only one `stat_rate` selection per
source, so it cannot combine the two available views:

| Power-source selection | Result |
| --- | --- |
| smart1 EMS external power statistic | Up to 365 days of portal history, but no live entity state; the current **Now**/Sankey flow is therefore `0` |
| Existing smart1 EMS live power entity | Current **Now**/Sankey flow, but history starts when Recorder began collecting that entity's statistics |

The selectable external statistics are named `smart1 EMS PV power
(<time zone>)`, `smart1 EMS grid power (<time zone>)` and `smart1 EMS battery
power (<time zone>)` when their complete source set is available.

For the historical view, change only the power measurement fields. Keep the
cumulative energy statistics, costs, forecasts and battery state of charge
unchanged:

| Energy Dashboard source | Keep these energy selections | Historical power selection |
| --- | --- | --- |
| PV modules | `smart1 EMS PV production` | Set **Power of solar production** to `smart1 EMS PV power (<time zone>)` |
| Grid connection | `smart1 EMS grid import` and `smart1 EMS grid export` | Select **Standard**, then set **Power measurement** to `smart1 EMS grid power (<time zone>)` |
| Battery system | `smart1 EMS battery charge`, `smart1 EMS battery discharge` and the existing state-of-charge sensor | Select **Standard**, then set **Power measurement** to `smart1 EMS battery power (<time zone>)` |

For the external grid and battery statistics, use **Standard**. Do not select
**Inverted** or **Two sensors** with an external statistic: Home Assistant uses
those modes to create a helper from live entity states, while an external
statistic has no entity state. The helper would therefore remain at zero and
the imported battery history would not appear in **Power sources**.

The first import runs in the background and can take several minutes. After
saving the Energy Dashboard settings, reload the dashboard. Interrupted annual
scans and longer Home Assistant outages resume from their last verified day;
temporarily incomplete historical days are retried at a bounded rate. Missing
portal samples are not assumed to mean zero: an already stored hour is retained
until a complete replacement can be calculated.

The statistic identity includes both the selected portal sources and the Home
Assistant time zone used to interpret portal timestamps. After changing either
one, reload the integration and select the newly created external statistic in
the Energy Dashboard. The old statistic is deliberately preserved instead of
being destructively remapped or deleted.

## Troubleshooting

- Confirm that the Home Assistant host can reach `portal.smart1.eu`.
- Check **Settings → System → Logs** for messages mentioning `smart1_ems`.
- Download integration diagnostics from the smart1 EMS entry under
  **Settings → Devices & services** when reporting a discovery, mapping or
  history problem.
- Diagnostics generated by this integration are designed to omit credentials,
  identifiers and measurements, but review any diagnostic file before sharing
  it publicly.

Please report reproducible problems using the structured
[bug-report form](https://github.com/philipp-reede/ha-smart1/issues/new?template=bug_report.yml).
Successful tests with another portal or hardware combination can be shared
through the
[compatibility-report form](https://github.com/philipp-reede/ha-smart1/issues/new?template=compatibility_report.yml).
Never include an API key or other credentials. Review logs and diagnostics
before attaching them, even though integration diagnostics are designed to
redact credentials, identifiers and measurements.

## Known limitations

- In the tested installation, the M-TEC Energy Hero with software `1.28.59`
  could manage only one wallbox at a time.
- The smart1 CSV portal is a cloud dependency and controls data availability.
- Inverter diagnostics depend on the optional inverter metadata and detailed
  photovoltaic endpoints. If a portal does not expose them, all other devices
  and sensors continue to work.
- Module-field configuration depends on the optional documented module-field
  endpoint and is omitted when a portal does not expose it.
- Inverter-bus configuration depends on the optional documented bus endpoint.
  Empty bus slots and portals without that endpoint do not create entities.
- Non-PV historical energy is derived rather than read from native cumulative
  meter totals because the tested installation does not expose usable linear
  cumulative data.
- Home Assistant allows only one `stat_rate` selection per source in the
  Energy Dashboard. The external power statistic provides up to 365 days of
  history but no live state, so the current **Now**/Sankey flow is `0`. The
  existing live power entity provides the current flow, but its history starts
  only when Recorder began collecting it. Selection remains manual and the
  integration does not change the Energy Dashboard preference automatically.
- A Home Assistant time-zone change or a different selected portal source
  creates a new external power-statistic ID. Reload the integration and select
  the new statistic; the old series remains available intentionally.
- Persistent per-statistic coverage resumes failed or interrupted history
  requests and performs one supported-window repair for older installations.
  A successful no-data response remains unknown rather than becoming zero.
  Within the supported 365-day window it is retained for bounded round-robin
  rechecks, one old day at a time, so late portal data can be recovered without
  repeating a full backfill; data outside that window cannot be recovered.
- If Recorder loses only part of an already imported external power series, the
  integration cannot always distinguish that database loss from intentionally
  sparse portal data. A complete loss is rebuilt automatically; isolated
  missing Recorder rows may require manual Recorder repair or recreating the
  integration to request the supported window under a new statistic ID.
- During a time-zone migration, a stored positive hourly value can be
  indivisible at a local-day partition, an internal source day can return no
  data, or an adjacent source-day pair needed to rebuild a whole-hour boundary
  can be missing. That role then fails closed: at most one affected date per
  statistic is rechecked each day, while other safe roles continue and no
  destructive replacement is attempted.
- Device classification is based on structured interface metadata and known
  smart1 naming conventions; unusual installations may require additional
  mapping rules.
- The integration is read-only and cannot control the EMS or connected devices.

## Roadmap

- Validate discovery and device mapping with additional smart1 portals and
  hardware combinations.
- Validate the new inverter and PV-string diagnostics with additional inverter
  models and multi-inverter installations.
- Validate module-field assignments and orientation metadata with additional
  roof layouts.
- Validate inverter-bus configuration and manufacturer protocols with
  additional EMS and inverter combinations.
- Make the historical import range configurable if longer or shorter imports
  prove useful across installations.

Technical API findings and implementation details are documented in
[`API_NOTES.md`](API_NOTES.md).

## Support the project

If this integration is useful to you, you can support its continued development
here:

[![Buy me a beer](https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/buy-me-a-beer.svg)](https://www.buymeacoffee.com/philipp_reede)

## Releases

The integration version is stored in
`custom_components/smart1_ems/manifest.json`. Release notes are maintained in
[`CHANGELOG.md`](CHANGELOG.md). GitHub releases use matching `vX.Y.Z` tags so
HACS can offer stable, selectable versions.

## License

This project is available under the [MIT License](LICENSE).
