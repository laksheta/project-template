---
name: hardware-design
description: >-
  Create and maintain hardware project deliverables: Indonesian-marketplace BOMs
  (Shopee Indonesia first), native LTspice schematics, and cross-file design
  sync. Use when designing or updating hardware, BOMs, wiring, schematics, or
  microcontroller pinouts.
---

# Hardware Design

Keep hardware deliverables practical to build in Indonesia, editable in native tools, and consistent across every file in the repository.

## Bill of Materials (`bom/README.md`)

- Complete a BOM for the first build and link it from `## Project files` in the root `README.md`.
- For each row, include:
  - Schematic reference designator (when available)
  - Part name, model, or key specifications
  - Quantity for one build
  - Price in Indonesian rupiah (`Rp`) with the **date checked**, clearly stating whether each price is per part or per line item
  - Basis and purchase or search links
- **Sourcing order**: check **Shopee Indonesia** first; use another Indonesian marketplace only when a suitable Shopee listing is unavailable.
- Clearly label planning **estimates**, **unconfirmed choices**, and **sold-out or unavailable** listings.

## Circuit Schematic (`schematic/ltspice/`)

- Deliver editable schematics as native LTspice `.asc` files inside `schematic/ltspice/`.
- Include `schematic/ltspice/README.md` linking to the `.asc` file (and a schematic screenshot when available), explaining:
  - What the schematic covers (and what is out of scope)
  - How to run the simulation and which nodes or currents to probe
  - Reference simulation results and LTspice version when run
- Link `schematic/ltspice/README.md` from the root `README.md` under `## Project files`.

## Sync & Verification

- Whenever editing a circuit, BOM, or pinout, check and update all affected files together:
  - `schematic/ltspice/` (reference designators, values, nets)
  - `bom/README.md` (matching refs, specs, quantities)
  - `firmware/` (GPIO and peripheral pin assignments)
  - `tests/README.md` (bench procedures and expected measurements)
- Keep LTspice simulation results separate from physical bench measurements in `tests/README.md`.
- Confirm all applicable hardware deliverables are complete and linked before marking a hardware project complete.
