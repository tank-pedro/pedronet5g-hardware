# PedroNet5G Solar Hardware

**Status: early concept study — not a build-ready design.**

This repository documents an early study for a solar-powered remote gateway using a host computer and a 5G modem. It is an operator-network client concept, not a 5G base station. Component names are candidates unless explicitly identified as verified facts in the engineering study.

> **Safety notice:** Do not fabricate, assemble, charge, or energize hardware from these files. The KiCad files are incomplete study artifacts; they do not contain a validated electrical schematic or PCB layout. No simulation, ERC/DRC, physical test, battery safety review, or Anatel approval has been completed.

This GitHub repository is public. Do not add credentials, private network or customer data, or supplier material that is not authorized for publication.

## Project status

| Area | Current status |
|---|---|
| System concept | Solar-powered remote gateway; deployment and operating requirements are not defined |
| Host and modem | Raspberry Pi CM4 and Quectel RM520N-GL are candidates; exact variants and interfaces are not frozen |
| Power and battery | Architecture is conceptual; no power-path, regulator, battery pack, or protection design is approved |
| Schematics and PCB | Draft/block-level artifacts only; not electrically complete and not for fabrication |
| Verification | No simulation, ERC/DRC, bench test, safety review, or regulatory approval performed |

The most important next step is to define the deployment conditions, measure the real load profile, and set the required autonomy. Until then, panel, charger, battery, and regulator sizing remain illustrative only. See the [system requirements worksheet](docs/system-requirements.md) and [engineering study](docs/engineering-draft.md).

## Repository contents

| Path | Purpose and limitations |
|---|---|
| `docs/system-requirements.md` | Requirements to collect before sizing or selecting components |
| `docs/engineering-draft.md` | Concept, candidate components, assumptions, and validation gates |
| `hardware/pedronet5g_solar_charger.kicad_sch` | Unvalidated charger draft; known wiring concerns are documented in `hardware/ALERTA_CARREGADOR.md` |
| `hardware/pedronet5g_arquitetura.kicad_sch` | Functional architecture study, not a pin-level schematic |
| `hardware/pedronet5g_solar_charger.kicad_pcb` | Illustrative board outline only; no placed components or routing |
| `BOM.csv` | Candidate/placeholder list, not a procurement BOM |
| `NETLIST_CONNECTION_MAP.txt` | Functional relationships, not an electrical netlist |

## Engineering workflow

1. Complete the requirements worksheet with measured or source-backed evidence.
2. Verify exact component variants, current manufacturer documents, and battery-pack data.
3. Review and freeze the power architecture before creating a pin-level schematic.
4. Complete peer review, ERC/DRC, layout and thermal analysis before any controlled bench validation.
5. Determine the applicable Brazilian Anatel requirements before making product or compliance claims.

Every gate is still open. Keep assumptions visibly labeled, record document revisions and test evidence, and update the status before presenting any artifact as complete.
