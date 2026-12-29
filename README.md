# Hybrid Electromagnetic Power Generation System

Evidence-based research and development of a modular hybrid power-generation concept using multiple **mechanical energy inputs**.

> **Current phase:** G0 — Baseline research  
> **Architecture:** Candidate only; not approved or frozen  
> **Implementation:** Not started  
> **Prototype or performance claims:** None

## Project overview

The project investigates whether a modular electromagnetic generation system can accept energy from independently controlled mechanical sources, condition the resulting electrical power, and supply a common managed electrical system.

### Current input-source scope

1. External engine or externally powered motor
2. Wind turbine
3. Hydro turbine
4. Human-controlled mechanical drive

Solar photovoltaic input is outside the current project scope.

Permanent magnets are considered as generator excitation components, not as an independent continuous energy source. All energy inputs and conversion losses must be accounted for.

## Documentation

| Document | Purpose | Status |
|---|---|---|
| [Baseline Evidence Research Report v1.0](research/BASELINE_EVIDENCE_REPORT_V1.md) | Scientific principles, technology review, source feasibility, equations, evidence and open questions | Published baseline |
| [Research Index](research/RESEARCH_INDEX.md) | Research topics and evidence register | Initial |
| [Project Status](PROJECT_STATUS.md) | Current phase, workstream status and development gates | Current |
| [Proposed System Architecture](architecture/PROPOSED_SYSTEM_ARCHITECTURE.md) | Candidate system-level architecture and alternatives | Draft; not approved |
| [Hardware Inventory Template](hardware/HARDWARE_INVENTORY_TEMPLATE.md) | Evidence-led inventory of available components | Blank template |
| [Safety and Verification Policy](safety/SAFETY_AND_VERIFICATION_POLICY.md) | Preliminary hazards, hold points and evidence requirements | Preliminary |
| [Contributing](CONTRIBUTING.md) | Documentation, evidence and change-control rules | Current |

## Candidate architecture

The leading candidate for further study is **independent source/generator modules with source-specific electrical conditioning feeding a protected common DC bus**.

This is not a final design decision. A shared mechanical transmission remains an alternative for comparison. Both options require hardware inventory, requirements, calculations and safety review.

## Development process

| Gate | Activity | Exit evidence |
|---|---|---|
| G0 | Baseline research | Reviewed principles, references and open questions |
| G1 | Hardware inventory | Verified component identity, ratings and condition |
| G2 | Requirements | Approved electrical/mechanical operating requirements |
| G3 | Architecture review | Documented comparison and approved architecture |
| G4 | Engineering analysis | Reviewed electromagnetic, mechanical, thermal and electrical calculations |
| G5 | Design review | Component selection and safety review |
| G6 | Test planning | Approved procedure, instrumentation and acceptance criteria |
| G7 | Prototype and verification | Traceable measurements and repeatable test results |

## Evidence and safety policy

- Distinguish established principles, published evidence, engineering analysis, proposals and unknowns.
- Never present a proposed design as a built or tested system.
- Do not claim output power, efficiency or successful operation without traceable measurements.
- Account for all input energy and conversion losses; gears and power electronics do not create energy.
- Do not assemble or charge unidentified battery cells.
- Do not begin fabrication, wiring, battery integration or live testing without an approved design, risk review and explicit authorisation.
- Preserve architecture decisions through documented review and version control.

## Current limitations

The available motors, magnets, gears, batteries and electrical equipment have not yet been inventoried or verified. Output voltage, continuous/peak power, duty cycle, operating location, wind resource and hydro head/flow are also undefined. Therefore no generator topology, rating, efficiency target or battery configuration is selected.

## Next milestone

**G1 — Hardware Inventory.** Identify the available components from labels, datasheets, dimensions and condition evidence. Do not infer specifications from appearance.

---

This repository is a research and development record, not a certified engineering design or construction manual.
