# Home battery glue — implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Guard, show and price the live Zendure battery: P1 fail-safe, fire detection, alerts, Energy dashboard,
a Bubble popup and the post-net-metering export price.

**Architecture:** One new package `packages/pkg_battery.yaml` holds helpers, the rate-of-rise sensor and all battery
automations. Omnibattery keeps control; every safety action pauses it through `switch.omnibattery_manual_mode`,
which sets the battery to 0 W. Two `input_boolean` latches record who paused it, so recovery never undoes a pause
it did not make.

**Tech Stack:** Home Assistant 2026.12 YAML packages, template and derivative sensors, Omnibattery 2.0.0b6,
Bubble Card 3.4.0, HA MCP tools for verification.

**Spec:** `docs/superpowers/specs/2026-11-22-home-battery-design.md`

## Global Constraints

- This directory is the live HA config. Validate before reloading. Reloads are fine; ask Rob before any restart.
- Rob commits himself: no `git add`, `git commit` or `git push`. Leave work in the working tree.
- Comments: English, max 120 characters per line, 2–3 lines per block, the why only (`CLAUDE.md`, Comment Style).
- Automation aliases, friendly names, notification text and TTS: Dutch.
- Every `float`/`int` filter takes a default. Render each template with `ha_eval_template` before it lands in YAML,
  including the failure paths (entity missing, `unavailable`, non-numeric).
- Never use `sensor.power_consumed` / `sensor.power_produced` (1000 W deadband).
- Two controllers must never write setpoints at once: only Omnibattery and its own manual-mode switch touch the
  battery. No automation writes `number.zendure_solarflow_*` directly.
- Push to both phones: `notify.all_phones`. Critical push uses the `push:` block of automation
  `alarm_triggered_alert` (`automations.yaml:117`): `sound: alarm.caf`, `critical: 1`, `volume: 1`,
  `interruption-level: critical`.
- TTS: `script.sonos_say` with `message`, `sonos_entity`, `volume`.

## Entity contract (verified live on 2026-12-06)

| Purpose | Entity |
|---|---|
| Pause / resume control (0 W on pause) | `switch.omnibattery_manual_mode` |
| Grid, signed W | `sensor.grid_power_net` (unavailable when P1 drops) |
| P1 heartbeat | `sensor.grid_power_net`, `last_reported` (re-renders on any of six phase sensors, every ~4 s) |
| Cabin temperature / node | `sensor.batterijhuis_batterijhok_temperatuur` |
| Pack temperatures | `sensor.zendure_solarflow_pack1_temperature` … `pack4_temperature` |
| Battery Wi-Fi | `sensor.zendure_solarflow_wifi_signal_strength` (dBm) |
| SOC | `sensor.omnibattery_system_soc` |
| Charge / discharge power, W (AC side) | `sensor.omnibattery_system_charge_power`, `sensor.omnibattery_system_discharge_power` |
| Controller state | `sensor.omnibattery_integration_status` (attrs `charge_blocked`, `discharge_blocked`) |
| Controller alarm | `sensor.omnibattery_alarm_status` (`OK` when fine), `sensor.omnibattery_non_responsive_batteries` (`None`) |
| Energy in / out (total_increasing, kWh) | `sensor.zendure_solarflow_total_charging_energy`, `…_total_discharging_energy` |
| Capacity (kWh) | `sensor.zendure_solarflow_battery_total_energy` |
| Today's savings | `sensor.omnibattery_daily_savings` |

## Review Focus

1. **Rob pauses Omnibattery by hand, then the P1 blips.** P1 recovery must not resume control: it resumes only when
   its own latch is on. Test in Task 1.
2. **Fire alarm while the P1 is stale.** P1 recovery must not resume after a fire pause. Test in Task 2.
3. **Cabin node reboots (OTA, power blip).** `unavailable` and the first value after it must not fire the
   rate-of-rise alarm. Test in Task 2.
4. **Battery idle on purpose** (`price_reserve_hold`, SOC at 12 %, full at 100 %). The "not following" alert must
   stay silent. Test in Task 3.
5. **HA restart.** Latches survive (`input_boolean` restores state); no alert fires on the `unavailable` window of
   start-up. Test in Task 3.

---

### Task 1: Package skeleton and P1 fail-safe

**Files:**
- Create: `packages/pkg_battery.yaml`

**Interfaces:**
- Produces: `input_boolean.battery_paused_p1`, `input_boolean.battery_paused_fire` (both `initial` unset, so they
  restore); automation ids `battery_p1_failsafe_pause`, `battery_p1_failsafe_resume`.

- [ ] **Step 1: Render the stale test.** With `ha_eval_template`, render the condition below and confirm `false`
  now. Then render it with `states.sensor.does_not_exist` in place of the heartbeat and confirm `true`. Do not use a
  single phase sensor as heartbeat: ESPHome reports only on change, and `power_consumed_phase_1` sat at 0 W for
  20 minutes on 2026-12-06.

```jinja
{% set hb = states.sensor.grid_power_net %}
{{ hb is none or not has_value('sensor.grid_power_net')
   or (now() - hb.last_reported).total_seconds() > 30 }}
```

- [ ] **Step 2: Write `pkg_battery.yaml`** with the two latches and two automations:
  - `battery_p1_failsafe_pause`, alias `Batterij - P1 weg, batterij stil`: `time_pattern` every 10 s, the condition
    above, `switch.omnibattery_manual_mode` off. Actions: latch `battery_paused_p1` on, then the switch on, then
    a normal push: "P1-meter geeft geen data. Batterij staat stil tot de meter terug is." Mode `single`.
  - `battery_p1_failsafe_resume`, alias `Batterij - P1 terug, sturing hervat`: `time_pattern` every 10 s.
    Conditions: heartbeat `last_reported` age < 15 s and `has_value('sensor.grid_power_net')`; `battery_paused_p1`
    on for at least 60 s (`state` condition with `for`); `battery_paused_fire` off. Actions: switch off, latch off,
    push "P1-meter is terug. Omnibattery stuurt weer." A template trigger with `for:` would never fire when the
    pause began while the P1 was already healthy, hence the polling.

- [ ] **Step 3: Reload and check.** `homeassistant.reload_all`. `ha_get_logs(source="error_log", search="battery")`
  shows nothing. Both automations exist and are `on`.

- [ ] **Step 4: Test the guard (Review Focus 1).** Turn `switch.omnibattery_manual_mode` on by hand and wait 30 s.
  The latch stays off. Run `automation.trigger` on `battery_p1_failsafe_resume` with `skip_condition: false`: the
  switch stays on. Turn the switch off again.

- [ ] **Step 5: Test the pause path.** Run `automation.trigger` on `battery_p1_failsafe_pause` with
  `skip_condition: true`. Expect: latch on, switch on, battery 0 W, a push on both phones. The resume automation then
  fires within about 70 s, because the P1 is healthy: switch off, latch off, second push. Warn Rob before this step.

### Task 2: Fire detection

**Files:**
- Modify: `packages/pkg_battery.yaml`

**Interfaces:**
- Consumes: `input_boolean.battery_paused_fire` (Task 1).
- Produces: `sensor.batterijhok_temperatuurstijging` (°C/min); automation ids `battery_fire_alarm`,
  `battery_cabin_warm`, `battery_cabin_node_offline`.

- [ ] **Step 1: Add the derivative sensor.** Put it under `sensor:` with `platform: derivative`, source the cabin
  temperature, `unit_time: min`, `time_window: "00:01:00"`, `round: 2`, `name: Batterijhok temperatuurstijging`,
  `unique_id: batterijhok_temperatuurstijging`. A new YAML platform needs a restart: ask Rob, then restart.

- [ ] **Step 2: Write `battery_fire_alarm`**, alias `Batterij - BRAND in batterijhok`, mode `single`.
  - Triggers:
    - the rate of rise `above: 5`;
    - the cabin temperature `above: 57`;
    - any of the four pack temperatures `above: 60`.
  - Condition, for the rate trigger only: the cabin sensor has been valid for at least 2 minutes, i.e.
    `last_changed` from `unavailable` lies more than 120 s back. This covers Review Focus 3.
  - Actions, in order:
    1. latch `battery_paused_fire` on;
    2. `switch.omnibattery_manual_mode` on;
    3. a critical push to `notify.all_phones`: "🔥 Mogelijk brand in het batterijhok! {{ temperatuur }} °C, stijging
       {{ stijging }} °C/min. Batterij staat stil.";
    4. `script.sonos_say` on `media_player.eetkamer`, `media_player.living_room` and
       `media_player.slaapkamer_sonos` at volume 0.6: "Let op. Mogelijk brand in het batterijhok.".
  - Fire never resumes on its own. Rob clears `battery_paused_fire` and the switch by hand.

- [ ] **Step 3: Write `battery_cabin_warm`**, alias `Batterij - Batterijhok warm`. Trigger: the cabin temperature
  above 40 for 5 minutes. Action: a normal push with the temperature.

- [ ] **Step 4: Write `battery_cabin_node_offline`**, alias `Batterij - Sensor batterijhok offline`. Trigger: the
  cabin temperature `to: unavailable` for 5 minutes. Action: a normal push: "Sensor in het batterijhok is offline.
  Brandmelding werkt niet."

- [ ] **Step 5: Verify the conditions without firing.** Use `ha_eval_template(condition=…)` on the rate-trigger
  condition with a fake `trigger` variable. It returns `true` with the sensor valid for 10 minutes and `false` at
  30 s after `unavailable`. `sensor.batterijhok_temperatuurstijging` shows a number near 0.

- [ ] **Step 6: Test the actions once (Review Focus 2).** Warn Rob and Steffi first. Run `automation.trigger` on
  `battery_fire_alarm` with `skip_condition: true`. Expect the critical push, TTS on three speakers, the battery at
  0 W and both the fire latch and the switch on. Then trigger `battery_p1_failsafe_resume` with
  `skip_condition: false`: the switch stays on. Clear the fire latch and the switch by hand.

### Task 3: Battery health alerts

**Files:**
- Modify: `packages/pkg_battery.yaml`

**Interfaces:**
- Produces: automation ids `battery_offline`, `battery_not_following`, `battery_pack_temperature`,
  `battery_wifi_weak`, `battery_controller_alarm`.

- [ ] **Step 1: Render the "not following" condition.** Render this with `ha_eval_template` against live state. It
  must be `false` now, while the status is `price_reserve_hold` and SOC is below the minimum.

```jinja
{% set s = 'sensor.omnibattery_integration_status' %}
{% set g = states('sensor.grid_power_net') | float(0) %}
{% set soc = states('sensor.omnibattery_system_soc') | float(0) %}
{{ has_value(s) and has_value('sensor.grid_power_net')
   and is_state('switch.omnibattery_manual_mode', 'off')
   and states(s) in ['balanced', 'charging', 'discharging']
   and ((g > 300 and state_attr(s, 'discharge_blocked') == false
         and states('sensor.omnibattery_system_discharge_power') | float(0) < 50)
     or (g < -300 and state_attr(s, 'charge_blocked') == false and soc < 99
         and states('sensor.omnibattery_system_charge_power') | float(0) < 50)) }}
```

- [ ] **Step 2: Write the five automations.** Each sends a normal push in Dutch with the value. Every trigger has a
  `for:`, so start-up blips do not fire (Review Focus 5).

| id | alias | trigger |
|---|---|---|
| `battery_offline` | `Batterij - Offline` | `sensor.omnibattery_system_soc` `to: unavailable` for 10 min |
| `battery_not_following` | `Batterij - Volgt net niet` | template above `true` for 15 min |
| `battery_pack_temperature` | `Batterij - Packtemperatuur` | any pack `below: 0` or `above: 50` for 10 min |
| `battery_wifi_weak` | `Batterij - Wifi zwak` | Wi-Fi `below: -75` for 30 min |
| `battery_controller_alarm` | `Batterij - Omnibattery alarm` | alarm status not `OK`, or non-responsive not `None`, for 5 min |

- [ ] **Step 3: Reload and check the logs**, as in Task 1 Step 3.

- [ ] **Step 4: Check that each trigger stays silent.** For every template trigger, `ha_eval_template` returns
  `false` on live state. For the numeric triggers, `ha_eval_template(condition={numeric_state…})` returns `false`
  now. No push arrived during the reload.

### Task 4: Energy dashboard and house load

**Files:**
- Modify: `packages/pkg_energy.yaml:460-472` (`net_power_consumption`)
- Energy prefs through `ha_manage_energy_prefs`

**Interfaces:**
- Produces: a battery entry in `energy_sources`.

- [ ] **Step 1: Prove the house load is wrong.** While the battery charges, compare `sensor.net_power_consumption`
  with the grid plus solar minus the charge power. Then record whether the Omnibattery charge and discharge sensors
  report AC power: `sensor.omnibattery_home_consumption` should equal grid + solar + discharge − charge.

- [ ] **Step 2: Fix `net_power_consumption`.** Add `+ discharge/1000 − charge/1000`, in kW, and add both sensors to
  `availability`. Update the comment above it in 2 lines. Render the new template first. It must match
  `sensor.omnibattery_home_consumption` within 50 W.

- [ ] **Step 3: Add the battery to the Energy dashboard.**
  1. Run `ha_manage_energy_prefs(mode="get")`.
  2. Append a source to `energy_sources` with `type: battery`, `stat_energy_to` = total charging energy and
     `stat_energy_from` = total discharging energy. Add the capacity sensor if the schema accepts it.
  3. Send it back with the `energy_sources` hash.
  4. If the schema rejects the capacity field, set capacity in Settings > Energy instead and note that.
  - Per-direction energy is not exposed by the Zendure integration, so HA estimates the split.

- [ ] **Step 4: Verify.** `post_save_validation_errors` is empty. In Settings > Energy, the "Energy meters you forgot
  about" list shows no battery meters left over. Ask Rob to dismiss the ones that remain.

### Task 5: Bubble popup `#batterij`

**Files:**
- Create: `dashboards/popups/bpp_battery.yaml`
- Modify: `dashboards/bubble-dashboard.yaml`:
  - the popup include list, around line 979;
  - a sub-button on the Energie card, around line 1351.

**Interfaces:**
- Consumes: the entity contract above.

- [ ] **Step 1: Write the popup.** Copy the header structure of `bpp_energy_dhw.yaml`: `hash: '#batterij'`,
  `auto_close: 60000`, `width_desktop: 900px`, name `Thuisbatterij`, icon `mdi:home-battery`.
  - Header `state_content`: SOC % · "laadt 1,2 kW" / "levert 0,8 kW" / "rust", taken from the two power sensors.
  - Cards:
    1. buttons for SOC, power and the integration status, with Dutch labels for `grid_charging`,
       `price_reserve_hold` and `idle`;
    2. today's savings;
    3. cabin temperature;
    4. a 24 h history graph of SOC and grid power.
  - Text in `state_content`, colour in `styles:` JS (`CLAUDE.md`, Bubble Card).

- [ ] **Step 2: Wire it up.** Add the include line with a `# #batterij` comment. Add a sub-button to the Energie
  card on `sensor.omnibattery_system_soc` with `tap_action` navigate `#batterij`.

- [ ] **Step 3: Reload and check.** Run `shell_command.refresh_lovelace`. In Claude-in-Chrome (the in-app browser
  cannot reach the LAN), open the dashboard, tap the sub-button, and check that the popup renders and the console
  shows no Bubble Card warnings.

### Task 6: Export price from 1 January 2027

**Files:**
- Modify: `packages/pkg_energy.yaml`, next to `current_price_electricity_return` (around line 489)

**Interfaces:**
- Produces: `sensor.grid_export_price` (EUR/kWh) with attributes `raw_today` and `raw_tomorrow`: lists of
  `{start, end, value}`. That is the layout Omnibattery reads for Nord Pool sensors
  (`custom_components/omnibattery/pricing/calculations.py:38`).

- [ ] **Step 1: Confirm the inputs with Rob.** Is the fee in `input_number.solar_feed_in_cost` (default 0.0248)
  right for 2027? Is export paid on spot excl. VAT, as the comment at `pkg_energy.yaml:486` already assumes? Do not
  build until he answers.

- [ ] **Step 2: Render the template.** `ha_eval_template` maps every entry of the Nord Pool `raw_today` and
  `raw_tomorrow` to `value / 1.21 - fee`, rounded to 4 decimals, keeping `start` and `end`. Before 2027 it uses the
  same net-metering formula as `current_price_electricity_return`. Check: the first entry's value equals the formula
  applied to `today[0]`. An empty `raw_tomorrow` stays an empty list.

- [ ] **Step 3: Add the sensor.** State = the current slot's value. Same `availability` as
  `current_price_electricity_return`. Reload with `template.reload`.

- [ ] **Step 4: Set it in Omnibattery.** Rob sets `sensor.grid_export_price` as the export price sensor, with export
  integration Nord Pool, in the Omnibattery options. Verify in `.storage/core.config_entries`: `export_price_sensor`
  and `export_price_integration_type` are filled. The `price_data_status` attribute stays `ok`.

- [ ] **Step 5: Update the spec.** Under Omnibattery settings, the export price line names the sensor. Remove the
  item under "Open before 1 January 2027".
