# PedroNet5G Solar — preliminary engineering study

**Rev 0.2 | Preliminary study — NOT fabrication-ready.** This repository is public. No complete pin-level schematic or routed PCB, simulation, ERC/DRC, physical tests, battery safety validation, or Anatel approval has been completed. Do not build, charge, or power hardware from this study. See the [system requirements worksheet](system-requirements.md) before making component or sizing decisions.

## Concept and draft architecture
Solar-powered remote gateway/router: panel input protection + charger + protected external battery + dedicated regulators + host SoM + socketed M.2 5G, all power-management and modem interfaces on one carrier PCB. Use a vendor-assembled pack with documented integrated BMS; no bare cells on main PCB. This is an operator-network client terminal, not a 5G base station; needs coverage, compatible SIM/data plan and provisioning.

Panel → fuse/reverse-polarity/transient protection/filter → TI BQ24650 synchronous buck solar charger → protected external 4S LiFePO4 pack candidate → protected bus → separate buck-boost 5.1V host supply and dedicated low-impedance modem supply (provisionally 3.8V pending Quectel limits). Host candidate Raspberry Pi Compute Module 4; 5G candidate Quectel RM520N-GL M.2 Key B. Ethernet/Wi-Fi AP/SIM/antenna and high-speed bus are open. Add USB3 host controller only if modem throughput requires it and CM4 PCIe allocation, OS/driver support are verified.

## Verified manufacturer facts vs pending
- **TI BQ24650:** solar input voltage-regulation/MPPT-like synchronous buck charger; VCC operating 5–28V. Supports Li-ion/polymer and LiFePO4 profiles with external power stage, programmed voltage/current, battery temperature sensing. Not a full load-sharing power-path solution; TI calls for application-specific validation. Datasheet: https://www.ti.com/lit/ds/symlink/bq24650.pdf
- **Quectel RM520N family:** 5G Sub-6 GHz M.2, Release 16, SA/NSA, USB/PCIe drivers mentioned for Linux/Windows/Android: https://www.quectel.com/product/5g-rm520n-series/ . Exact RM520N-GL pin map, bands, interface mode, peak current, RF ports and thermal/layout limits still need exact current hardware-design guide. Supplied guide retrieval was blocked/password protected: https://forums.quectel.com/uploads/short-url/1zkjPRnxF5BZ2woox386baCZx4g.pdf . Search index reports 3.135–4.4V (nominal 3.7V); insufficient to design the supply.
- **Raspberry Pi CM4:** input 5V (4.75–5.25V), PCIe Gen2 x1 host, one USB2 high-speed, gigabit Ethernet, optional dual-band Wi-Fi/BT. Datasheet lists typical active operation current 1.4A at 5V, highly application dependent. It has no native USB3 host; external USB3 controller needs PCIe and suitable OS driver. https://pip.raspberrypi.com/documents/RP-008168-DS-cm4-datasheet.pdf
- **TI BQ76952** is a 3–16S pack monitor/protector, not a ready-made safe pack: https://www.ti.com/lit/ds/symlink/bq76952.pdf . **TPS54560** is buck-only, not buck-boost for a pack below 5V: https://www.ti.com/lit/ds/symlink/tps54560.pdf . Candidate 4x MIMO antenna source: https://www.taoglas.com/datasheets/TGX.04.A.001.pdf ; compatibility/certification unverified.

## Transparent sizing scenario (assumptions only)
Assume 25W average load, 45W peak, 4 equivalent full-sun-hours/day, 70% panel-to-usable-energy factor. These are unmeasured planning inputs, not product specs.
- Daily load = 25×24 = 600Wh/day. Panel estimate = 600/(4×0.70)=214Wp; round placeholder to 250Wp, estimating 700Wh/day only under those assumptions. No cloudy-day/seasonal guarantee.
- 8h ride-through at 25W = 200Wh delivered. At assumed 80% DoD and 90% conversion efficiency, nominal storage estimate 200/(.8×.9)=278Wh; placeholder external pack ≥300Wh. Chemistry/4S choice is not approved.
- At assumed 10V low pack voltage, 45W peak and 88% conversion efficiency imply 45/(10×.88)≈5.1A battery-side current. Actual peak load, surge margin and ratings unknown.
- BQ24650 current-sense relation 40mV/Rsense: illustrative 2A ⇒20mΩ; not selected. Actual panel cold Voc/Vmp/Isc and approved battery profile are essential.
- CM4 alone is listed around 7W active typical; modem/radio loads add significantly, and RM520N burst current is unverified.

## Candidate blocks and checks
| Block | Candidate/direction | Pending before freeze |
|---|---|---|
| Solar | BQ24650 | Cold panel Voc/transients, Vmp/Isc, battery charge voltage/current/temp, power stage, load-sharing, layout/thermal validation. |
| Host | CM4 | SKU, OS/router role, thermal, storage/Wi-Fi; bus/USB3 controller, PCIe lane and Linux driver validation. |
| 5G | RM520N-GL M.2 | Exact current guide/revision, operator bands, M.2 mapping, USB vs PCIe, peak current/droop, thermal, SIM/eSIM, antenna ports. |
| Battery | Vendor-assembled protected external 4S LiFePO4 candidate | Actual capacity/autonomy, vendor BMS, charge profile, temperature, fuse/connectors, traceable/certified assembly and transport papers. No loose-cell build. |
| DC conversion | Separate host buck-boost and modem regulator | No IC selected. Need worst-case load/transients, UVLO, thermal, efficiency, EMI, reverse blocking, module rail requirements. |
| RF/protection | Four 50Ω MIMO coax feeds; appropriately rated fuse/TVS/reverse protection/ESD | Verify modem RF map/bands, antenna match/enclosure, surge environment and component ratings. |

## PCB/layout and validation gates (not performed)
Keep charger switching loops compact and away from modem RF/SIM/high-speed links; Kelvin-route charger shunt; short/wide high-current paths; dedicated modem rail/local capacitors per exact guide. Establish PCB stackup with fabricator before controlled-impedance RF/differential routing. M.2 keepouts, mounting, heatsinking, enclosure and connector placement remain open. Add safe test points, status telemetry, sequencing and low-battery shutdown.

1. Freeze location, duty profile, measured average/peak burst load, throughput, autonomy, seasonal solar, environment/enclosure, budget and carrier/bands.
2. Obtain current exact Quectel guide and vendor pack specifications; recalculate solar/battery/rails and test load-sharing in charge/brownout/battery-absent/low-voltage cases.
3. Build KiCad schematic with exact pin maps, symbols, real footprints/BOM and peer review; no schematic/PCB exists yet.
4. Run ERC, DRC with fabricator stackup/classes, layout/antenna review and thermal analysis; none has been run.
5. First bench work with isolated/current-limited lab supplies and battery simulator/load, not loose cells. Verify startup, burst droop, protections, charge/load coexistence, thermal, efficiency, EMI/RF; none performed.
6. Determine Brazilian Anatel route for exact module + antenna + final equipment and required lab review/homologation before any product claim. None asserted.

## Biggest missing requirement
**Intended load/duty cycle and uptime at a specific site**, including actual router+5G average/peak consumption and required no-sun autonomy. Without this, 250Wp/300Wh/25W remain illustrative placeholders; charger, battery, rail and thermal ratings cannot be responsibly frozen.
