# PedroNet5G Solar — system requirements worksheet

**Status: open — requirements have not been approved.**

Use this worksheet to capture deployment facts before selecting or sizing power, battery, RF, or compute hardware. `TBD` means information is missing; it is not permission to guess a value. Record a source, measurement, owner, and revision for each decision. Keep unverified assumptions separate from approved requirements.

## Project boundary

The current concept is a solar-powered remote gateway that connects a host computer to an operator-network 5G modem. It is not a 5G base station. A suitable service plan, network coverage, provisioning, and compatible modem variant are prerequisites, not functions provided by this hardware.

## Requirements to resolve

| ID | Requirement | Current value | Evidence needed before approval |
|---|---|---|---|
| SYS-01 | Intended use and deployment site | TBD | Use case, country/region, installation location, coverage and access constraints |
| SYS-02 | Operating environment | TBD | Ambient temperature range, sun/shade, rain/dust exposure, mounting, enclosure and ventilation |
| PWR-01 | Connected equipment and operating modes | TBD | Exact host, modem, peripherals, radios, storage and simultaneous operating modes |
| PWR-02 | Average energy use | TBD | Measured or manufacturer-supported power by operating mode and time spent in each mode |
| PWR-03 | Peak power and transients | TBD | Instrumented peak load, duration, startup behavior, coincidence with transmit activity, and test conditions |
| UPT-01 | Required no-sun autonomy | TBD | Required hours or days of operation without useful solar input and allowed low-battery behavior |
| SOL-01 | Solar resource and panel constraints | TBD | Site/season resource, orientation, shading, mounting area, and candidate panel datasheet including cold-condition limits |
| BAT-01 | Battery pack and protection | TBD | Exact vendor-assembled pack datasheet, chemistry, usable energy, BMS/protection, charge limits, temperature range and traceability |
| NET-01 | 5G service and modem configuration | TBD | Exact modem SKU/revision, supported local bands, carrier requirements, interface, antenna configuration and current hardware guide |
| HOST-01 | Host and software requirements | TBD | Exact host SKU, OS, compute/storage needs, network interfaces, software support and thermal constraints |
| MECH-01 | Mechanical and service constraints | TBD | Enclosure, dimensions, connectors, cable routing, maintenance access and installation method |
| REG-01 | Regulatory and deployment pathway | TBD | Applicable Brazilian Anatel requirements and any other site, radio, electrical or installation rules |
| COST-01 | Cost and service-life targets | TBD | Budget, availability, repairability, expected life and replaceable-part policy |

## Measurement and sizing record

For each load profile, record the equipment configuration, supply voltage, measurement method and instrument, average power, peak power, peak duration, and environmental conditions. Include idle, typical service, high-throughput/transmit, startup, and recovery modes where applicable. Do not treat a typical datasheet value as a measured system load.

After requirements are approved, derive daily energy, required stored energy, panel output, charging limits, rail ratings, and thermal margins from those inputs and the exact component/pack documentation. Record equations, efficiency and derating sources, margins, and reviewer. The values in `docs/engineering-draft.md` are planning examples only; they are not approved requirements or component ratings.

Battery and charging work must use an appropriately specified, vendor-assembled protected pack and controlled test procedures. Do not prototype with loose cells or use the draft KiCad files to build or energize hardware.

## Readiness gates

| Gate | Exit evidence | Status |
|---|---|---|
| G0 — Requirements | Deployment, load profile, autonomy, environment, service and regulatory needs reviewed and approved | **Open** |
| G1 — Component data | Exact host, modem, panel and protected pack variants; current manufacturer documents and compatibility review | **Open** |
| G2 — Architecture | Reviewed power-path, charging, protection, conversion, interfaces and thermal concept | **Open** |
| G3 — Design verification | Complete pin-level schematic and PCB; peer review; ERC/DRC and analysis results with tool/configuration revisions | **Open** |
| G4 — Controlled validation | Approved test plan, current-limited supplies or suitable battery simulator, recorded electrical/thermal results and issue disposition | **Open** |
| G5 — Deployment readiness | Required safety and regulatory review completed; applicable Anatel path documented | **Open** |

Do not describe the project as build-ready or product-compliant until the applicable gates have evidence and approval.
