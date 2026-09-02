# SunSpec Modbus for Home Assistant

The [README](https://github.com/hilman2/ha-sunspec2#readme) gets the
integration installed and answers the questions most people have. Two
pages in the repository go deeper where that is needed:

- [Troubleshooting in detail](https://github.com/hilman2/ha-sunspec2/blob/main/docs/troubleshooting.md):
  the plausibility filter, the inverter that vanishes at night, what the
  log lines mean, which diagnostics field answers which question
- [Battery and export control](https://github.com/hilman2/ha-sunspec2/blob/main/docs/write-controls.md):
  every write entity with the register behind it, the revert timer, and
  what is deliberately not writable

This wiki holds what fits in neither place: things to build on top of
the sensors, and how the integration works underneath.

## Recipes

Copy-and-adapt material. Every page starts with the entities it needs.

- [Energy dashboard and statistics](Energy-Dashboard-and-Statistics):
  grid import and export from a SunSpec meter, battery energy without a
  counter, daily and monthly totals, self-consumption
- [Zero export and export limiting](Zero-Export-and-Export-Limiting):
  a fixed cap, the keepalive pattern the revert timer wants, a control
  loop against a grid meter, curtailment at negative prices
- [Battery control](Battery-Control): charge in cheap hours, cap the
  overnight discharge, keep a reserve
- [Alerts and notifications](Alerts-and-Notifications): faults, a silent
  inverter on a sunny day, the daily summary
- [Dashboard cards](Dashboard-Cards): cards that work with what the
  integration exposes
- [n8n workflows](n8n-Workflows): the same controls driven from n8n,
  and events pushed from Home Assistant into n8n
- [Node-RED workflows](Node-RED-Workflows): the same controls from
  Node-RED, and inverter events read straight off the websocket
- [Sharing the inverter with other programs](Sharing-the-Inverter-with-Other-Programs):
  a Modbus proxy in front of a single-slot inverter

## Reference

- [SunSpec models explained](SunSpec-Models-Explained): what the block
  numbers mean and which ones are polled by default
- [Entity names and IDs](Entity-Names-and-IDs): how device and entity
  names are put together, and how to find the id you need
- [Diagnostics file reference](Diagnostics-File-Reference): the download,
  field by field
- [Vendor notes](Vendor-Notes): how to switch Modbus TCP on per brand,
  ports, unit IDs, quirks
- [Hardware reports](Hardware-Reports): which devices have been seen
  working, and with which firmware
- [FAQ](FAQ)

## Under the hood

- [How polling works in depth](How-Polling-Works-in-Depth): the held
  session, the gateway lock, the layout cache, the error categories
- [Contributing and development](Contributing-and-Development)

## Corrections

The vendor notes and hardware reports live from what people send in. If
a page is wrong for your device,
[open an issue](https://github.com/hilman2/ha-sunspec2/issues) with the
page name and what you saw, or edit the page directly if your account
can.
