# PedroNet5G Solar hardware — DRAFT — NOT FOR FABRICATION

Preliminary block-level KiCad artifact set. It deliberately makes no pin-level connections: symbols, verified pinouts, component ratings, footprints, routing and power integrity have not been designed.

- `pedronet5g_solar_draft.kicad_sch`: functional block diagram and TBD notes (not an electrical schematic).
- `pedronet5g_solar_outline_draft.kicad_pcb`: placeholder 100 × 70 mm board outline and placement-zone notes only; no footprints/copper. Dimensions are illustrative, not validated.
- `BOM.csv`: candidate/placeholder list, not procurement BOM.
- `NETLIST_CONNECTION_MAP.txt`: functional relationships, expressly not a pin-level netlist.

Design facts/assumptions follow existing README and `docs/engineering-draft.md`: BQ24650 and CM4 candidates; RM520N-GL input 3.135–4.4 V, nominal 3.7 V; 25 W average / 45 W peak planning assumptions; >=300 Wh pack placeholder. Ratings are not frozen.

**Not fabricated, energized, simulated, tested, ERC/DRC checked, safety reviewed, or homologated.** Verify latest datasheets, connector/pinout variants, battery/BMS compatibility, high-current transient/thermal design, solar cold Voc/surge, RF layout, Anatel requirements, enclosure and mechanical fit before detailed design.
