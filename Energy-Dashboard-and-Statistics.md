# Energy dashboard and statistics

Getting solar production into the Energy dashboard takes one click and
is in the [README](https://github.com/hilman2/ha-sunspec2#adding-it-to-the-energy-dashboard).
This page is for the rest: grid import and export from a SunSpec
meter, a battery that has no energy counter, daily and monthly totals,
and the self-consumption numbers people want on a dashboard.

## Entities used on this page

Placeholder ids, replace them with yours. [Entity names and
IDs](Entity-Names-and-IDs) says how to find them; the `sunspec_key`
column is what to search for in *Developer tools -> States*.

| Placeholder | Block | `sunspec_key` | Meaning |
|---|---|---|---|
| `sensor.inverter_ac_power` | 103 | `W` | Inverter AC output, W |
| `sensor.inverter_lifetime_energy_produced` | 103 | `WH` | Lifetime production, Wh |
| `sensor.inverter_module_0_dc_power` | 160 | `module:0:DCW` | DC power of string input 1, W |
| `sensor.grid_meter_ac_power` | 203 | `W` | Power at the grid connection, W |
| `sensor.grid_meter_total_real_energy_imported` | 203 | `TotWhImp` | Energy taken from the grid, Wh |
| `sensor.grid_meter_total_real_energy_exported` | 203 | `TotWhExp` | Energy fed into the grid, Wh |
| `sensor.battery_total_power` | 802 | `W` | Battery power, W |
| `sensor.battery_state_of_charge` | 802 | `SoC` | State of charge, % |

The meter and battery blocks exist only if your inverter publishes
them. `detected_models` in the diagnostics download is the list.

## Grid consumption and return from a SunSpec meter

A meter block carries two lifetime counters, energy imported and
energy exported. Both are `total_increasing` energy sensors, so the
Energy dashboard accepts them directly:

- *Grid consumption*: `sensor.grid_meter_total_real_energy_imported`
- *Return to grid*: `sensor.grid_meter_total_real_energy_exported`

They come in watt-hours like the production counter; convert to kWh
the same way if you prefer.

Which direction the meter's power reading counts as positive depends
on how it was wired. Check at midday on a sunny day: with more
production than consumption the reading should be negative on most
installations. The templates below assume **positive means import**.
If yours is the other way round, multiply by -1 where the meter
appears.

## A battery without an energy counter

Block 802 reports power and state of charge but no energy counters,
and block 124 has none either. Build them from the power reading with
Home Assistant's integration sensor. First split the signed power into
two positive ones, then integrate each:

```yaml
template:
  - sensor:
      - name: "Battery charge power"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: "{{ [0, states('sensor.battery_total_power') | float(0)] | max }}"
      - name: "Battery discharge power"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: "{{ [0, -(states('sensor.battery_total_power') | float(0))] | max }}"

sensor:
  - platform: integration
    name: Battery energy in
    source: sensor.battery_charge_power
    unit_prefix: k
    round: 2
    method: left
  - platform: integration
    name: Battery energy out
    source: sensor.battery_discharge_power
    unit_prefix: k
    round: 2
    method: left
```

The two results go into the Energy dashboard's battery section as
*energy going in* and *energy coming out*. The split above assumes
positive means charging; if your device reports the opposite, swap the
two templates. `method: left` is the right choice for a value that is
sampled every 30 s and held in between.

## Daily, monthly and yearly totals

The Energy dashboard does this on its own. For an automation or a card
that needs "today's production" as a plain number, a utility meter
does it:

```yaml
utility_meter:
  solar_energy_daily:
    source: sensor.inverter_lifetime_energy_produced
    cycle: daily
  solar_energy_monthly:
    source: sensor.inverter_lifetime_energy_produced
    cycle: monthly
  grid_import_daily:
    source: sensor.grid_meter_total_real_energy_imported
    cycle: daily
  grid_export_daily:
    source: sensor.grid_meter_total_real_energy_exported
    cycle: daily
```

The unit follows the source, so these count in Wh unless you converted
the source entity to kWh.

## Self-consumption and self-sufficiency

Live values, from the inverter and the meter:

```yaml
template:
  - sensor:
      - name: "House consumption"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: >
          {{ (states('sensor.inverter_ac_power') | float(0)
              + states('sensor.grid_meter_ac_power') | float(0)) | round(0) }}
      - name: "Grid export power"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: "{{ [0, -(states('sensor.grid_meter_ac_power') | float(0))] | max | round(0) }}"
      - name: "Self consumed power"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: >
          {{ [0, states('sensor.inverter_ac_power') | float(0)
                 - states('sensor.grid_export_power') | float(0)] | max | round(0) }}
```

Daily ratios, from the utility meters above:

```yaml
template:
  - sensor:
      - name: "Self consumption ratio today"
        unit_of_measurement: "%"
        state_class: measurement
        state: >
          {% set prod = states('sensor.solar_energy_daily') | float(0) %}
          {% set exp = states('sensor.grid_export_daily') | float(0) %}
          {{ (100 * (prod - exp) / prod) | round(0) if prod > 0 else 0 }}
      - name: "Self sufficiency today"
        unit_of_measurement: "%"
        state_class: measurement
        state: >
          {% set prod = states('sensor.solar_energy_daily') | float(0) %}
          {% set exp = states('sensor.grid_export_daily') | float(0) %}
          {% set imp = states('sensor.grid_import_daily') | float(0) %}
          {% set house = prod - exp + imp %}
          {{ (100 * (prod - exp) / house) | round(0) if house > 0 else 0 }}
```

On a hybrid inverter the AC output already includes what the battery
contributes, so these numbers stay right with a battery in the loop.

## Energy per string

Block 160 gives DC power per input but no energy. Integrate the same
way as the battery:

```yaml
sensor:
  - platform: integration
    name: String 1 energy
    source: sensor.inverter_module_0_dc_power
    unit_prefix: k
    round: 2
    method: left
```

Useful for spotting a string that underperforms after a storm, or for
comparing an east and a west roof.

## Keeping the statistics clean

Three things put bad numbers into long-term statistics, and the
integration handles two of them for you:

- **Dawn and dusk garbage.** A power reading of several megawatts or a
  lifetime counter that jumps by terawatt-hours is dropped before it
  reaches the recorder. The ceiling comes from the inverter's own
  nameplate, or from the **Peak AC power** option. If a real reading
  gets dropped, the log says so by name.
  [The plausibility filter](https://github.com/hilman2/ha-sunspec2/blob/main/docs/troubleshooting.md#the-plausibility-filter)
  has the rules.
- **Short outages.** The sensors hold their last value for about three
  minutes before going unavailable, so a WiFi hiccup does not leave a
  gap. A `total_increasing` counter survives a longer gap as well; the
  dashboard simply attributes the missing energy to the first reading
  after the gap.
- **Unit changes.** Changing the lifetime counter from Wh to kWh
  through the entity settings converts the history. Changing it any
  other way starts a new series. Do it once, through the cog.
