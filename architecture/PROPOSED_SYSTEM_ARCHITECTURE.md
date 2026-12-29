# Proposed System Architecture

**Document status:** Draft for discussion  
**Version:** 0.1  
**Decision status:** Not approved  
**Current phase:** G0 — Baseline research

## 1. Purpose

This document records a candidate system-level architecture for a hybrid power-generation concept. It is not a final design, wiring diagram, fabrication drawing or permission to build.

## 2. Candidate input sources

- External engine or externally powered motor
- Wind turbine
- Hydro turbine
- Human-powered mechanical drive

Solar PV is outside the current project scope.

## 3. Candidate architecture: independent source modules with electrical aggregation

Each source would have a mechanical interface and a generator selected for its own speed and torque range. Source-specific electrical conditioning and protection would feed a managed common DC bus.

```text
External engine/motor -> Generator module -> Source conditioning/protection --+
Wind turbine ---------> Generator module -> Rectifier/controller ------------+
Hydro turbine --------> Generator module -> Rectifier/controller ------------+--> Managed DC bus
Human drive ----------> Generator module -> Rectifier/converter -------------+
                                                                                |
                                                       Future storage / DC loads / inverter
```

This is a candidate because the sources have different speed, torque, availability and control characteristics. Electrical aggregation may avoid forcing all inputs to share one shaft speed.

## 4. Alternative under study: shared mechanical transmission

A common shaft or gearbox could combine multiple mechanical inputs, but would require careful analysis of:
- Different input speed and torque ranges
- Clutches, overrunning/freewheel devices and back-driving
- Torque transients and source interaction
- Overspeed and emergency shutdown
- Mechanical guarding, bearings, alignment and structural loads

This alternative has not been rejected. It requires a comparative study before architecture selection.

## 5. Interfaces requiring future definition

| Interface | Unknowns to resolve |
|---|---|
| Mechanical input | Torque, RPM, duty cycle, direction, coupling |
| Generator | Topology, rating, winding, magnetic circuit, cooling |
| Source conditioning | Rectifier/converter topology, control envelope |
| DC bus | Voltage window, current, grounding/reference, protection |
| Storage | Chemistry, configuration, BMS, charge/discharge limits |
| Loads | DC/AC, continuous/peak power, operating profile |
| Safety | Isolation, overcurrent, overspeed, thermal and emergency controls |

## 6. Design constraints

- No perpetual-motion or over-unity assumption.
- All input energy must be accounted for.
- Gearboxes and conversion electronics do not create energy.
- Permanent magnets provide excitation, not continuous energy.
- Component ratings must be verified from labels or manufacturer documentation.
- Battery integration is prohibited until cells and limits are positively identified.
- A conceptual DC bus must not be interpreted as a wiring plan.

## 7. Decision criteria

Architecture alternatives should be scored against:
1. Energy conversion efficiency across realistic operating points
2. Independent operation of sources
3. Mechanical complexity and reliability
4. Electrical control and protection complexity
5. Maintainability and modularity
6. Cost, availability and manufacturability
7. Safety and controllability
8. Measurement and verification capability

## 8. Current decision

**No architecture selected.** Independent generator modules with a common protected DC bus are the leading candidate for further analysis only. The decision remains open until hardware inventory, user requirements and calculations are available.
