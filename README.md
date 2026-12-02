# BoxNow Parcel Tracker

<!-- ha-marketplace:exclude-start -->
[![Release](https://img.shields.io/github/v/release/ha-parcel-integrations/ha-boxnow.svg)](https://github.com/ha-parcel-integrations/ha-boxnow/releases)
[![Downloads](https://img.shields.io/github/downloads/ha-parcel-integrations/ha-boxnow/total.svg)](https://github.com/ha-parcel-integrations/ha-boxnow/releases)
[![Marketplace](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://hacs.xyz)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!-- ha-marketplace:exclude-end -->

> 📦 Part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/), a family of package-tracking integrations for Home Assistant that all publish the same parcel format, statuses and events, so they plug into cross-carrier automations and the optional [Parcel Aggregator](https://github.com/ha-parcel-integrations/ha-parcel-aggregator). Browse the other carriers on the website.
>
> 💬 Questions or feedback? Join the discussion on the [Home Assistant community](https://community.home-assistant.io/t/packages-postnl-dhl-nl-dpd-and-gls-parcel-integration/112433/).

A custom Home Assistant integration that tracks your [BoxNow](https://boxnow.gr/) parcels — a locker/pickup-point network running in Bulgaria, Greece, Croatia and Cyprus. No account is needed — you enter the tracking code yourself, just like on the BoxNow website.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Options](#options)
- [Removal](#removal)
- [Sensors](#sensors)
- [Parcel status reference](#parcel-status-reference)
- [Events](#events)
- [Services](#services)
- [Examples](#examples)
- [Debugging](#debugging)
- [Troubleshooting](#troubleshooting)
- [Related integrations](#related-integrations)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)

## Features

- Bulgaria, Greece, Croatia and Cyprus backends — pick your country at setup
- Track any number of BoxNow parcels by tracking code — no account needed
- Per-parcel sensor with the canonical status, the carrier's own status, the expected delivery day, the locker it waits in and a tracking deep-link
- Summary sensors: incoming parcels, next delivery, en route to pickup point, awaiting pickup, recently delivered parcels
- Read-only **Deliveries** calendar with the day BoxNow expects each parcel
- `boxnow.track_parcel` / `boxnow.untrack_parcel` services, so a dashboard button can add a parcel
- A `contents` field on every parcel, set in your own words with the `boxnow.update_contents` service
- Events + device triggers for no-code automations (parcel registered, status changed, delivered)
- Opt-in per-parcel status history
- Manual refresh button and a diagnostic last-update sensor

## Requirements

- Home Assistant 2025.12 or newer
- A BoxNow parcel and its tracking code (from the shipping
  confirmation email or the missed-delivery card) — no account needed

<!-- ha-marketplace:exclude-start -->
## Installation

### Marketplace (recommended)

1. Open the Marketplace and search for **BoxNow**.
2. Install it.
3. Restart Home Assistant if it asks you to.

Or click the button below to open it directly in the Marketplace:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ha-parcel-integrations&repository=ha-boxnow&category=integration)

### Manual

Copy `custom_components/boxnow` into your `config/custom_components/` folder and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=boxnow)

Or set it up by hand: add the integration via **Settings → Devices & Services → Add Integration → BoxNow**, and pick your country (Bulgaria, Greece, Croatia or Cyprus) — BoxNow tracking needs no account, so that's the only setup step. All four countries run the identical backend and normalise the same way; the country only picks which host is polled and which tracking link is shown.

Then add parcels via the integration's **Configure** dialog, the [`boxnow.track_parcel`](#services) service, or a [dashboard button](examples/dashboards/add_parcel_card.yaml). The tracking code is on your shipping confirmation email or the missed-delivery card.

## Options

Open **Configure** on the integration entry:

| Section | Option | Default | Description |
|---|---|---|---|
| Parcels | Add / remove | — | Manage the tracked tracking codes. Changes apply immediately, no restart. |
| Delivered parcels | Filter by / amount | last 7 days | How long delivered parcels stay visible on the delivered sensor. |
| Parcel history | Include status history | off | Adds a `history` attribute per parcel with each status update. |

Polling isn't one of these settings: the integration polls on a dynamic,
status-driven schedule with nothing to configure.

## Dynamic polling

Polling isn't a setting here — the integration adjusts its own cadence to
what your tracked parcels are actually doing:

- **Quiet hours** — no polling between 00:00–06:00 local time, aside from one
  catch-up check at each end of that window (around midnight and around 6
  AM), so an overnight update is never missed.
- **Hot (every 15 minutes)** — while any tracked parcel is out for delivery
  today, starting an hour before its delivery window opens (or immediately if
  no window is known yet).
- **Normal (every 45 minutes)** — for anything else still on its way.
- **Fully paused** — once every tracked parcel has been delivered, or nothing
  is tracked at all, polling stops until you add a parcel back (adding one
  always triggers an immediate check, regardless of the pause).
- A small, fixed per-hub offset is added on top, so not every BoxNow hub out
  there polls at exactly the same second.

## Removal

Standard HA removal applies: **Settings → Devices & Services → BoxNow → ⋮ → Delete**. Nothing is stored on BoxNow's side.

## Sensors

| Entity | Description |
|---|---|
| `sensor.boxnow_incoming_parcels` | Number of active tracked parcels, full list under the `parcels` attribute |
| `sensor.boxnow_parcel_<code>` | One per tracked parcel; state is the canonical status, attributes carry the full normalised parcel |
| `sensor.boxnow_next_delivery` | Earliest expected delivery day across all active parcels |
| `sensor.boxnow_en_route_to_pickup_point` | Active parcels on their way to a BoxNow locker, not yet there |
| `sensor.boxnow_awaiting_pickup` | Parcels ready to collect at a BoxNow locker |
| `sensor.boxnow_delivered_parcels` | Recently delivered parcels (see the retention option) |
| `calendar.boxnow_deliveries` | Read-only calendar of expected deliveries, no extra API calls |
| `sensor.boxnow_last_successful_update` | Diagnostic: when BoxNow was last polled successfully |

A delivered parcel moves from its per-parcel sensor to the delivered sensor automatically.

## Parcel status reference

The `status` field is the carrier-agnostic enum shared by the whole integration family:

| Status | Meaning |
|---|---|
| `registered` | BoxNow has the order, the parcel is not handed in yet |
| `in_transit` | Handed in at a locker or on its way through BoxNow's network |
| `at_pickup_point` | Waiting in the destination locker, ready to collect |
| `delivered` | Collected from the locker |
| `returning` | Going back or returned to the sender |
| `problem` | BoxNow reports the parcel as missing, lost or cancelled |
| `unknown` | Not yet scanned, or a status we have not mapped yet |

A status we have not mapped yet takes its status from the newest scan we do
map, and logs a warning once — please [open an issue](https://github.com/ha-parcel-integrations/ha-boxnow/issues/new?template=unrecognised_status.yml) with the logged value if you see one.

The expected delivery is a whole day: BoxNow names the day, not a time.

The carrier's own human-readable text is always available as `raw_status`.

## Events

The integration fires these on the event bus (also available as device triggers on the BoxNow device):

| Event | When |
|---|---|
| `boxnow_parcel_registered` | A new parcel appears in the active list |
| `boxnow_parcel_status_changed` | A parcel's canonical status changes (`old_status` / `new_status` in the payload), except the final hop to delivered |
| `boxnow_parcel_delivered` | A parcel is delivered |
| `boxnow_parcel_delivery_time_changed` | The expected delivery day changes |

Every payload is the full normalised parcel plus the hub's `device_id`. Events are suppressed on the first refresh after start-up.

## Services

| Service | Fields | Description |
|---|---|---|
| `boxnow.track_parcel` | `tracking_code`, `contents` (optional) | Start tracking a parcel, optionally noting what is in it |
| `boxnow.untrack_parcel` | `tracking_code` | Stop tracking a parcel |
| `boxnow.update_contents` | `tracking_code`, `contents` | Set what is in a parcel, tracked or not; an empty `contents` clears it |

The `contents` text is stored locally, never sent to BoxNow, and fills the parcel's `contents` field; it titles the parcel's calendar event and shows on the next-delivery sensor.

## Examples

Ready-to-paste automations and dashboard snippets live in [`examples/`](examples/), including tracking a new parcel straight from a dashboard.

### Community Lovelace cards

Third-party cards that work with this integration's sensors:

- [jonisnet/ha-parcel-card](https://github.com/jonisnet/ha-parcel-card)
- [klaptafel/ha-package-tracker-card](https://github.com/klaptafel/ha-package-tracker-card)

## Debugging

```yaml
logger:
  logs:
    custom_components.boxnow: debug
```

## Troubleshooting

- **A parcel shows `unknown`** — either BoxNow hasn't scanned it yet, the code is wrong, or it carries a status we have not mapped yet (the log then says which) — see [Parcel status reference](#parcel-status-reference).
- **A status logs "Unrecognised BoxNow state" or "... event.type"** — please [open an issue](https://github.com/ha-parcel-integrations/ha-boxnow/issues/new?template=unrecognised_status.yml) with the logged line so the mapping can be extended.

## Related integrations

This integration is part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/) — a family of
parcel-carrier integrations that all publish the same canonical parcel format,
statuses and events.

- [**Parcel Aggregator**](https://github.com/ha-parcel-integrations/ha-parcel-aggregator) rolls every installed carrier
  up into one set of sensors.
- Browse [the organisation](https://ha-parcel-integrations.github.io/) for the current list of supported carriers.

## Disclaimer

This is an independent, community-built project. It is not affiliated with, endorsed by, sponsored by, or supported by BoxNow, Home Assistant, or any other third party referenced in this project. Please don't contact BoxNow for support with this integration.

All third-party trademarks, trade names, product names, logos, and other brand assets are the property of their respective owners. References to them are solely to identify the relevant carrier or service and do not imply affiliation, sponsorship, or endorsement. Nothing in this project grants or implies any licence or right to use third-party brand assets.

This integration may rely on public, unofficial, or undocumented carrier interfaces, accessed with your own account or API key where required. These may change or be withdrawn without notice and may be subject to BoxNow's terms. Data is sent only to BoxNow's own services or those of its group; this project operates no servers of its own. You are responsible for ensuring that your use complies with applicable law and those terms. Use is at your own risk; see the [licence](LICENSE) for warranty limitations.

This integration uses the same public tracking endpoint as the BoxNow consumer website. It only ever looks up tracking codes you enter yourself — it never scrapes the BoxNow website, batch-queries, or enumerates parcel IDs.

## Contributing

Pull requests and issues are welcome. Please open an issue before
submitting a large change.

## License

[MIT](LICENSE)
