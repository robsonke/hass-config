# Home battery (Zendure SolarFlow 2400 AC+, 11 kWh) — design

Date: 2026-11-22. Status: approved approach, short design.

## Why

Net metering (saldering) ends on 1 January 2027. After that, every exported kWh earns only the spot price minus the
feed-in fee. Goals, in Rob's words: **lowest bill, and the most of our own solar used.**

## Goals

- Hold grid power near zero: charge from solar surplus, discharge to cover house load.
- On low-sun days (mainly winter), charge in the cheapest Nord Pool slots and discharge during the evening peak.
- Fill up before negative-price slots, next to the existing SolarEdge curtailment.
- Show the battery in the HA Energy dashboard and the Bubble dashboard.

## Non-goals

- Backup power during an outage.
- Selling stored energy to the grid for profit.
- Coordinating the battery with the Altherma cheap-block logic. The 2.4 kW limit keeps the overlap small. Revisit
  after one winter.

## Anti-goals (failure even if it works)

- The battery drains into the Easee (11 kWh against an EV is wasted round-trip loss).
- Two controllers write setpoints at the same time (Zendure HEMS, zenSDK package, Omnibattery).
- A bad update silently stops the battery and nobody notices.

## Constraints

- 2,400 W maximum charge and discharge. A full charge from the grid takes about 5 hours, so it needs a run of
  cheap slots, not the single cheapest hour.
- Single-phase feed. Billing nets all phases, so control must use the **total** grid power.
- Local control only, over the zenSDK HTTP API. The battery needs a fixed IP (DHCP reservation) and Wi-Fi.
- HEMS must be turned off in the Zendure app.
- Above 800 W it needs its own circuit. That's the installer's job.

## Approaches considered

| Approach | Trade-off | Verdict |
|---|---|---|
| Zendure app smart mode | No work, but cloud-based and blind to the Easee, Altherma and Solcast | Rejected |
| Omnibattery (HACS) | Zero-grid control, Nord Pool plus solar forecast, EV exclusion built in; one-developer project | **Picked** |
| Zendure-HA-zenSDK (YAML package) | Fully editable YAML; no solar forecast or EV exclusion out of the box | Fallback |
| Own YAML controller | Full control, but it rebuilds what Omnibattery already has | Rejected |
| EMHASS | Optimises everything together; large new system, duplicates the Altherma logic | Later, if needed |

## Design

1. **Omnibattery runs the battery.** Install it through HACS with the version pinned and no auto-update. Running
   2.0.0b6 since 2026-12-06 (1.6.1 charged at peak prices); move to 2.0 stable once it ships. Settings:
   - Battery: SolarFlow 2400 AC+, 11 kWh nominal capacity, entered by hand.
   - Grid sensor: a new signed net grid-power sensor, described below.
   - Prices: `sensor.nordpool_kwh_nl_eur_3_10_021`.
   - Forecast: Solcast, through the Energy dashboard.
   - Load exclusion: `sensor.easee_sonke_power`. It reports kW, so check that Omnibattery reads the unit correctly.
2. **Grid sensor.** Add a template sensor `grid_power_net` in W (import positive, export negative), built from
   `grid_power_in` and `grid_power_out` in `pkg_energy.yaml`. Never use the aggregate `power_consumed` or
   `power_produced`: they have a 1000 W deadband. The phase sensors are throttled to 5 s in
   `esphome/slimmelezer-p1.yaml`. If the control loop hunts, lower that throttle to 1 s.
3. **`packages/pkg_battery.yaml`** holds only the glue:
   - the battery entities the Energy dashboard needs, only if the Zendure or Omnibattery integration does not
     provide them. Prefer per-direction energy (see 5); fall back to total charge and discharge energy;
   - alerts for "battery offline" and "no setpoint change in N minutes while grid ≠ 0";
   - a **P1 fail-safe**: when the grid sensor goes stale (no update for about 30 s, or `unavailable`), set the
     battery to standby and send a push. The slimmelezer is the only grid meter, so without it Omnibattery steers
     blind. Hand control back automatically once fresh data returns, with a second push.
4. **Dashboard:** a `bpp_battery.yaml` popup with state of charge, power, mode and today's savings, opened from the
   energy section.
5. **Energy dashboard** (needs HA 2026.12 or later): add the battery through `ha_manage_energy_prefs` or the new
   full-page Settings > Energy screen.
   - **Per-direction measurement:** if the battery reports it, enter energy per direction (from grid, from solar, to
     home, to grid). This stops night-time grid charging from showing as solar charging, which matters for the
     winter cheap-slot charging. If it only reports total in and out, use that; HA then estimates the split.
   - **Capacity:** pick the battery's usable-capacity sensor instead of typing 11 kWh, if the integration exposes
     one. It follows capacity loss over the years.
   - After adding the battery, check the "Energy meters you forgot about" list in Settings > Energy and dismiss or
     add what it suggests (cabin node, Zendure sensors).

## Omnibattery settings (chosen during the test install)

Status on 2026-12-06: batteries live, Omnibattery upgraded to 2.0.0b6. The config migrated without loss. The HA
sensors below already exist in `pkg_energy.yaml` and are live.

- Grid sensor `sensor.grid_power_net` (W, import positive), meter sign not inverted.
- Maximum grid import (1.6.1: maximum contracted power) 15000 W: the 3 × 25 A main breaker with the same margin
  as the phase limits.
- Solar forecast `sensor.solcast_pv_forecast_forecast_remaining_today`; solar production `sensor.solaredge_ac_power`.
- Three-phase protection on: `sensor.grid_current_net_l1..l3` (signed, from phase power over voltage), 22 A per
  phase. Ask the installer for L1 or L2; L3 is already the heaviest phase.
- Battery: discharge 2400 W, SOC 12–100 %, hysteresis 2 %, phase L1 (provisional), re-find by MAC on.
  Capacity entered by hand, not 0: auto-detection can miss the AB3000L packs. Omnibattery's effective min SOC
  follows the device's own min SOC, `number.zendure_solarflow_min_soc`: set to 12 % on 2026-12-06.
- Dynamic pricing: integration Nord Pool (HACS), sensor `sensor.nordpool_kwh_nl_eur_3_10_021`. Export price
  `sensor.grid_export_price`, integration Nord Pool (HACS) (see below). Zonneplan bonus off.
- Excluded device (set 2026-12-06): power `sensor.easee_sonke_power`, activity `binary_sensor.easee_sonke_charging`
  (on/off, so the strict 2.0b5 state words do not apply). Included in consumption, solar surplus allowed, EV charger.

## Export price from 1 January 2027

With net metering gone, an empty export price makes Omnibattery value export at the import price. It then exports
solar instead of storing it. Before 1 January 2027:

- Add a template sensor `grid_export_price` (EUR/kWh) to `pkg_energy.yaml`: the Nord Pool spot price minus the
  supplier's feed-in fee. Check whether the contract pays the spot price with or without VAT and energy tax.
- Give it the same `today`/`tomorrow` attribute layout as the Nord Pool sensor, or Omnibattery cannot read the
  curve. Verify this against Omnibattery's docs before building.
- Set it as Omnibattery's export/feed-in price sensor, export price integration Nord Pool (HACS).
- Built 2026-12-06 in `pkg_energy.yaml`. Rob confirmed: fee €0.0248 (`input_number.solar_feed_in_cost`), spot
  excl. VAT. Slots before 2027 equal the import spot, so nothing changes until the switch. Omnibattery's import
  curve is the bare spot (no energy tax or markup), so it underrates self-consumption from 2027: export ~€0.21
  against import ~€0.29, while the real gap is ~€0.40 against ~€0.21. Revisit after January.

## Activation checklist (once the batteries are installed)

1. Installer: dedicated circuit, battery on L1 or L2. Note the phase.
2. Router: DHCP reservation for the battery. Check Wi-Fi signal in the closed cabin.
3. Zendure app: turn HEMS off. Read the real usable capacity.
4. Omnibattery: add the battery over the zenSDK local API, enter the usable capacity, then the settings above.
   Prices `sensor.nordpool_kwh_nl_eur_3_10_021`; load exclusion `sensor.easee_sonke_power` (kW, check the unit).
5. HACS: pin the Omnibattery version, auto-update off.
6. Watch one day: grid near zero, no hunting. If it hunts, lower the P1 phase throttle to 1 s.
7. Then build `pkg_battery.yaml` (P1 fail-safe, alerts), the cabin ESPHome node, `bpp_battery.yaml` and the
   Energy dashboard entry. That needs design approval first.

## Left to the builder

- The exact Omnibattery option names and the PD tuning profile. Start with its default profile.
- Which Solcast entity Omnibattery should read.
- The exact battery fields in the 2026.12 Energy form. The release notes do not name them; check
  https://www.home-assistant.io/docs/energy/ and which per-direction sensors the Zendure integration exposes.
- Alert thresholds, chosen after a week of data.
- Whether `net_power_consumption` needs the battery power added, so the house load stays correct once the battery
  sits behind the meter.

## Hardware and location

- SolarFlow 2400 AC+ (2.4 kWh built in) plus 3 × AB3000L extension packs (8.64 kWh), 11.04 kWh in total.
  Enter the real usable total from the Zendure app as Omnibattery's nominal capacity.
- Placed in an unheated cabin on the east side of the house, on the local Wi-Fi.
- **Cold:** LiFePO4 cells may not charge below about 0 °C. The built-in pack and the AB3000L packs all heat
  themselves, which costs some energy on frost nights. Expect lower round-trip efficiency in winter.
- **Cabin temperature sensor:** the ESPHome node described under fire detection. It feeds the frost and heat alerts
  as well, so no separate battery sensor is needed.
- **Heat:** a closed cabin in summer sun can pass the cells' upper limit. Leave ventilation and shade.
- **Shed insulation (metal shed), mainly against condensation:** roof first, then the wall behind the battery and the
  east wall. Stone wool (A1/A2) with an aluminium vapour barrier facing inward, seams taped; never PIR, PUR or EPS.
  One vent low, one high. Battery a few cm off the wall and floor.
  RockSono Solid Alu turned out not to be sold; still looking for a stone wool roll with an alu vapour barrier or an
  alu lamella mat. Simplest fallback: self-adhesive anti-condensation fleece on the roof.
- **Extinguisher:** a lithium extinguisher (e.g. Ecofex LB6-EF, tested to 600 Wh) cannot stop an 11 kWh pack in
  runaway; it only helps against an early fire around it. Not frost-proof, so it hangs inside near the cabin door.
- Alerts in `pkg_battery.yaml` also cover pack temperature (too cold to charge, too hot) and Wi-Fi signal (RSSI),
  if the integration exposes them.

## Fire detection in the cabin

- An **ESPHome node**: M5Stack Atom Lite (ESP32) with an M5Stack ENV III unit (SHT30 plus QMP6988) on a Grove
  cable at the cabin ceiling (ordered). No soldering; it also gives humidity. ESPHome `sht3xd` and `qmp6988`. Powered by USB-C from the new cabin circuit, on the existing
  Wi-Fi. Mains power allows an update every few seconds; a battery sensor reports too slowly for fire.
  New file in `esphome/`, using the shared `.common.yaml`.
  Built 2026-11-25 as `esphome/battery-cabin.yaml` (192.168.0.56). Main entity:
  `sensor.batterijhuis_batterijhok_temperatuur`, plus `_luchtvochtigheid`, `_luchtdruk`, `_wifi_signaal`.
- No siren, by choice. Detection depends on the ESP, Wi-Fi, HA and the phones all working; Rob accepted that.
  An optical smoke detector was ruled out: it false-alarms on condensation and dust in an unheated cabin.
- HA computes the rate of rise from the probe (a template or derivative sensor in °C per minute).
- An automation in `pkg_battery.yaml` (Dutch alias) runs on a rise of about 5 °C per minute or more, or above
  57 °C:
  1. a critical push notification to Rob and Steffi;
  2. a Dutch TTS announcement on the Sonos speakers;
  3. the battery set to standby, so no current flows in or out.
- The battery's own pack temperatures, if exposed, act as a second source for the same automation.
- A lower fixed-threshold alert on the cabin temperature gives an earlier warning.
- Because there is no siren, the node going `unavailable` is itself an alert (push after a few minutes).
- Thresholds are the builder's starting point; tune them after a summer week so sun on the cabin roof does not
  trigger them.

## Open before install day

- Wi-Fi signal inside the closed cabin: test with a phone before mounting.
