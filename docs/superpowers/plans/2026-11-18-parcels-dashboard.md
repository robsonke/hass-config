# Pakketten & post Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a "Pakketten" status-strip chip, a `#pakketten` Bubble popup and a yearly package counter.

**Architecture:** `packages/pkg_parcels.yaml` turns the aggregator buckets into two template sensors.
One holds the classified parcel lists plus the chip text; the other is the yearly counter. The
dashboard only reads those sensors: the popup renders Bubble buttons from their attributes through
`custom:auto-entities`, and the chip shows the status sensor's state.

**Tech Stack:** HA YAML packages (template integration, trigger-based), Bubble Card 3.4.0,
`custom:auto-entities`, HA MCP (`ha_eval_template`, `template.reload`, `shell_command.refresh_lovelace`),
Claude-in-Chrome for console checks.

**Spec:** `docs/superpowers/specs/2026-11-18-parcels-dashboard-design.md`

## Global Constraints

- Rob commits and pushes himself: no `git add`, `git commit` or `git push` in any step.
- Live config: render every template with `ha_eval_template` before it lands in YAML; reloads are
  fine, restarts are not.
- Comments in English, at most 120 characters per line, 2–3 lines per block. Names, labels and
  status text are Dutch.
- Bubble Card: text through `state_content` or entity state, colour through `styles:` JS. A `styles:`
  comment never quotes a backtick, a dollar-brace or a Jinja delimiter.
- `float` and `int` always take a default.
- Status labels: registered → aangemeld, in_transit → onderweg, out_for_delivery → bezorger onderweg,
  at_pickup_point → bij afhaalpunt, delivered → bezorgd, returning → retour, problem → probleem,
  unknown → onbekend.
- Source entities: `sensor.huis_parcel_aggregator_incoming_parcels`, `_awaiting_pickup` and
  `_delivered_parcels` (attribute `parcels`), and the letters at `image.huis_postnl_*_letter_*`.

## Review Focus

1. **Aggregator unavailable after a restart** (no `parcels` attribute): sensors keep their last good
   value or show "Geen"; no template errors in the log. Test in Task 1.
2. **Parcel without sender, `planned_from`, or url** (the Amazon/Dragonfly rows): the button falls back
   to the carrier name, sorts last, and does nothing on tap rather than opening an empty URL.
   Tests in Tasks 1 and 2.
3. **Timestamp formats**: `planned_from` comes as `…Z`, `…+01:00`, or naive (`2026-11-11T13:26:48`).
   "Vandaag" is decided in local time and naive values are treated as local. Test in Task 1.
4. **Same parcel seen twice by the counter** (an attribute-only change re-fires the trigger): the count
   stays the same. Test in Task 1.
5. **Year rollover**: the first trigger in a new year resets the count, even when HA was down at
   midnight. Test in Task 1.

---

### Task 1: Parcel sensors package

**Files:**
- Create: `packages/pkg_parcels.yaml`

**Interfaces:**
- Produces `sensor.pakketten_status`:
  - State: "N vandaag" if today's count is above 0, otherwise "N onderweg" if any are incoming or
    awaiting pickup, otherwise "Geen".
  - Count attributes: `vandaag_count`, `onderweg_count`, `ophalen_count` (int).
  - List attributes: `vandaag`, `binnenkort`, `ophalen`, `bezorgd`. Each is a list of
    `{carrier, title, subtitle, url, status}`. `title` is the sender, or the carrier when there is no
    sender. `subtitle` is "carrier · window or Dutch status", plus the pickup point for `ophalen` and
    a "do 19 nov 10:27"-style date for `bezorgd`.
- Produces `sensor.pakketten_dit_jaar`:
  - State: int.
  - Attributes: `year` (int), `seen` (list of "carrier:barcode"), `by_carrier` and `by_sender`
    (dict of str to int), `top_sender`, `top_carrier` (str or none).

- [ ] **Step 1: Render the classification template against live state**

Write the `sensor.pakketten_status` template and run it through `ha_eval_template`. Expected with
today's data: `vandaag` holds Coolblue/DHL (out_for_delivery); `binnenkort` holds IKEA (19 Nov) first
and Winit (no date) last; `bezorgd` holds 3 rows, newest first; the state reads "1 vandaag".

Rules the template must follow:
- **Vandaag:** `status == 'out_for_delivery'`, or `planned_from` is a local date equal to today.
- **Binnenkort:** every other incoming parcel, sorted by `planned_from` with missing dates last.
- **Window:** "HH:MM–HH:MM" when the parcel is due today. Otherwise "dd ddd HH:MM–HH:MM" with a Dutch
  weekday (ma, di, wo, do, vr, za, zo). When `planned_from` is missing, use the Dutch status.

- [ ] **Step 2: Render the failure paths**

In `ha_eval_template`, feed the same template with a `{% set %}` override for each of these:
- `parcels` is none: expect the state "Geen" and empty lists.
- A parcel with `sender: none, planned_from: none, url: none`: expect title = carrier, sorted last,
  and `url` stays none.
- A naive `planned_from` set to today 10:00: expect it lands in `vandaag`.

- [ ] **Step 3: Render the counter template with simulated `this`**

Simulate `this.attributes` with `{% set %}` and check four cases:
- (a) Empty start, 3 delivered parcels from 2026: expect 3, with `by_carrier` {PostNL: 2, Dragonfly: 1}.
- (b) Same input again, with (a)'s output as `this`: expect still 3.
- (c) Stored `year: 2025`: expect a reset, counting only parcels with a 2026 `delivered_at`.
- (d) A parcel with `delivered_at` in 2025: expect it is not counted.

- [ ] **Step 4: Write `packages/pkg_parcels.yaml`**

Add one `template:` key with two blocks:
- **The status sensor (no triggers):** `unique_id: pakketten_status`, `icon: mdi:package-variant-closed`,
  and a `json_attributes`-style attribute per list.
- **The counter (trigger-based):** `unique_id: pakketten_dit_jaar`. Its triggers are
  `trigger: state` on `sensor.huis_parcel_aggregator_delivered_parcels` with no `to`, `from` or `not_to`
  (so attribute-only changes fire), plus `trigger: time` at `"00:00:05"` for the year reset. When the
  source has no `parcels` attribute, it keeps its previous state and attributes.

- [ ] **Step 5: Reload and verify**

Run `template.reload` through the HA MCP, then check:
- `ha_get_state` on both sensors matches Steps 1 and 3(a).
- `sensor.pakketten_dit_jaar` starts at 3, because the delivered bucket already holds 3 parcels from 2026.
- `ha_get_logs` shows no template errors.

---

### Task 2: `#pakketten` popup

**Files:**
- Create: `dashboards/popups/bpp_parcels.yaml`
- Modify: `dashboards/bubble-dashboard.yaml`, adding the include next to `bpp_picnic.yaml` (around line 902)

**Interfaces:**
- Consumes: `sensor.pakketten_status` and `sensor.pakketten_dit_jaar` from Task 1.
- Produces: hash `#pakketten`.

- [ ] **Step 1: Render the auto-entities card-config template**

Write a Jinja template that maps one list attribute to a list of Bubble card dicts, and check it in
`ha_eval_template`. Each dict has:
- `type: custom:bubble-card`, `card_type: button`, `button_type: state`.
- `entity: sensor.pakketten_status`, with `name` = title and `state_content` = subtitle (plain text).
- `icon` by status: `mdi:truck-delivery` when out for delivery, `mdi:check` when delivered, `mdi:store`
  at a pickup point, otherwise `mdi:package-variant-closed`.
- `tap_action`: `{action: url, url_path: url}` when there is a url, otherwise `{action: none}`.
- `styles`: the icon colour per carrier (DHL `#FFCC00`, PostNL `#FF6600`, Dragonfly and Amazon `#232F3E`,
  anything else grey). Rows in `bezorgd` get opacity 0.7.

Expected: valid YAML/JSON dicts for all 3 delivered rows, including the Amazon row without a sender.

- [ ] **Step 2: Write `bpp_parcels.yaml`**

Use the shell of `bpp_picnic.yaml`:
- Settings: centred, `width_desktop: 680px`, `auto_close: 60000`, `hash: '#pakketten'`, name
  "Pakketten & post", `entity: sensor.pakketten_status`.
- Sections, each a Bubble separator plus a `custom:auto-entities` block with `filter.template` and
  `card_param: cards` inside a `vertical-stack`, with `show_empty: false`:
  - **Vandaag, Binnenkort and Ophalen:** each separator is hidden with a `visibility` numeric/template
    condition when its list is empty.
  - **Bezorgd.**
  - **Post:** auto-entities over `image.huis_postnl_*_letter_*`, sorted by state, newest
    first, as `picture-entity` cards with `show_name: true` and `show_state: false` inside a
    4-column `grid`.
  - **Dit jaar:** a 3-column grid of Bubble buttons showing the total, `top_sender` and `top_carrier`.
    Plain `state` or attribute display, no Jinja.

- [ ] **Step 3: Add the include, refresh, and check in the browser**

1. Add `- !include popups/bpp_parcels.yaml   # #pakketten` after the Picnic line.
2. Run `shell_command.refresh_lovelace`.
3. In Claude-in-Chrome, open the Home dashboard with `#pakketten` appended.

Expected:
- Every section renders with the live parcels.
- Tapping Coolblue opens the DHL track-and-trace page.
- Letter thumbnails show.
- The console has no Bubble Card or auto-entities errors.

---

### Task 3: Status-strip chip

**Files:**
- Modify: `dashboards/bubble-dashboard.yaml`, in the status chip strip (about lines 562–830)

**Interfaces:**
- Consumes: `sensor.pakketten_status` (state and `vandaag_count`, `ophalen_count`) and hash `#pakketten`.

- [ ] **Step 1: Insert the chip as the third child, after Papier**

Use the same shape as the Kliko chip:
- `button_type: state`, `entity: sensor.pakketten_status`, name "Pakketten", icon `mdi:package-variant-closed`.
- `tap_action` and `button_action.tap_action` navigate to `#pakketten`.
- Badges: a green dot when `vandaag_count` is above 0, and an amber dot when `ophalen_count` is above 0
  and `vandaag_count` is 0. Use numeric_state conditions on the attribute, no Jinja.
- Styles: an orange accent (`#e08a2c`) in the same radial-gradient pattern as Papier.

- [ ] **Step 2: Rewrite the strip grid CSS and its leading comment**

- **Mobile:** row 1 places children 1–3 at `1 / 3`, `3 / 5` and `5 / 7`. Row 2 places children 4–7 at
  columns 1–4 and child 8 (Picnic) at `5 / 7`.
- **Desktop:** `grid-template-columns: 160px 160px 160px 1fr 64px 64px 64px 64px 160px`. Children 1–3
  go in columns 1–3, children 4–7 in columns 5–8, and child 8 in column 9.
- Update the comment above the strip so its child order lists Pakketten.

- [ ] **Step 3: Refresh and check both widths**

1. Run `shell_command.refresh_lovelace`.
2. In Claude-in-Chrome, check the dashboard at desktop width and at 375px.

Expected:
- Row 1 reads "Kliko | Papier | 1 vandaag" with a green dot.
- The icon chips and Picnic are not overlapping.
- Tapping the chip opens the popup.
- The console is clean.
