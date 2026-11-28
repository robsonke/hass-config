# Pakketten & post: dashboard chip, popup and yearly counter

Date: 2026-11-18 · Size: small change (about an hour to build and check)

## Intent

One place on the Home dashboard that answers "what arrives today, what is on its way, what came in,
and what post is there", plus a fun yearly package count. Data comes from the Parcel Aggregator
(DHL, PostNL, Dragonfly/Amazon) and PostNL Mijn Post letter scans.

## Goals

- Status-strip chip that shows today's parcel situation at a glance and opens `#pakketten`.
- Popup with sections: Vandaag, Binnenkort, Ophalen (only when non-zero), Bezorgd, Post, Dit jaar.
- Yearly package counter with per-carrier and per-sender breakdown, reset on 1 January.

## Non-goals

- Notifications, TTS, doorbell or courier-detection logic (possible follow-ups, not now).
- Outgoing parcels.
- Backfilling earlier deliveries; the counter starts at 0 on build day.

## Anti-goals

- Plain text where the rest of the dashboard is Bubble Card.
- A counter that double counts a parcel or loses count after a restart.

## Approaches considered

- **A. Markdown card with Jinja:** simplest and densest, but reads as plain text.
- **B. auto-entities over per-carrier parcel sensors:** native look, but Amazon has no per-parcel
  sensor, delivered parcels vanish quickly, and a tap cannot open track-and-trace.
- **C. auto-entities template building Bubble buttons from the aggregator's `parcels` list.
  Chosen.** Bubble look, all carriers, a tap opens track-and-trace.

## Design

### Chip (`dashboards/bubble-dashboard.yaml`, status strip)

- Bubble `button_type: state` chip named "Pakketten", icon `mdi:package-variant-closed`,
  placed in row 1 next to Kliko and Papier.
- Text via `state_content`: "N vandaag" when parcels are due today, otherwise "N onderweg",
  otherwise "Geen".
- Badges: green dot when a parcel is due today; amber dot when one awaits pickup.
- Strip CSS: mobile row 1 becomes three equal columns (Kliko, Papier, Pakketten); desktop gains a
  third 160px column. Child order and the `nth-child` rules move to match.

### Popup (`dashboards/popups/bpp_parcels.yaml`, hash `#pakketten`)

- Same shell as `bpp_picnic.yaml`: centred, 680px desktop, auto-close after 60 s, header shows the
  same text as the chip.
- **Vandaag / Binnenkort:** from `sensor.huis_parcel_aggregator_incoming_parcels`. "Vandaag" means
  `planned_from` is today, or status `out_for_delivery`. Everything else is "Binnenkort", sorted by
  `planned_from` with no-date parcels last.
- **Ophalen:** from `sensor.huis_parcel_aggregator_awaiting_pickup`, shown only when it is above 0,
  with the pickup point name.
- **Bezorgd:** from `sensor.huis_parcel_aggregator_delivered_parcels`, newest first, dimmed.
- Each parcel is a Bubble button: name = sender (carrier when the sender is unknown), second line =
  "carrier · status or window", carrier colour on the icon, `tap_action: url` to the parcel's `url`.
  Built by a `custom:auto-entities` `filter.template` returning Bubble card configs.
- **Post:** auto-entities over `image.huis_postnl_*_letter_*`, newest first, as a 4-wide thumbnail
  grid; a tap opens the scan.
- **Dit jaar:** three tiles: total, top sender, top carrier.
- Dutch labels and statuses: registered → aangemeld, in_transit → onderweg,
  out_for_delivery → bezorger onderweg, delivered → bezorgd.

### Counter (`packages/pkg_parcels.yaml`)

- Trigger-based template sensor `sensor.pakketten_dit_jaar`; trigger-based entities restore state and
  attributes across restarts.
- Triggers on any change of `sensor.huis_parcel_aggregator_delivered_parcels`, attributes included,
  and on 1 January 00:00.
- Keeps `seen` (the carrier:barcode keys counted this year) plus `by_carrier` and `by_sender`. A
  delivered parcel counts once, when its key is new and its `delivered_at` falls in the current year.
- Counting from the delivered bucket rather than the `parcel_aggregator_parcel_delivered` event:
  carriers fire that event only for a transition seen while HA is running, so a delivery during a
  restart would be missed. The bucket is already deduplicated across sources.

## Left to the builder

- Exact Bubble styles and carrier colours, kept consistent with the existing chips.
- Render every Jinja template with `ha_eval_template` first, including empty buckets, a missing
  sender and a null `planned_from`.
- Verify in Claude-in-Chrome that auto-entities renders Bubble cards from template output (browser
  console clean) before polishing.
