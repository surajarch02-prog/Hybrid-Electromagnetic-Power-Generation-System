# Baseline Evidence Research Report
## Hybrid Electromagnetic Power Generation System

**Document ID:** HERP-BER-001  
**Version:** 1.0  
**Research date:** 29 December 2026  
**Status:** Baseline research complete; design not frozen; implementation not started  
**Repository:** https://github.com/surajarch02-prog/Hybrid-Electromagnetic-Power-Generation-System

---

## 1. Executive Summary

This report establishes an evidence-based starting point for researching a modular hybrid power-generation system. The concept under discussion includes four possible mechanical-energy inputs: (1) an external engine or externally powered motor drive, (2) a wind turbine, (3) a water turbine (hydro), and (4) a human-controlled mechanical drive. Solar photovoltaic input is outside the current project scope.

The proposed electrical concept is to convert each source's mechanical input through a suitable generator module, condition each module's output, and combine compatible outputs on a managed DC bus. Battery storage and inverter-fed AC output are possible later subsystems, not confirmed requirements.

No rated output, voltage, current, efficiency, operating duration, or performance claim is established. Those values cannot responsibly be selected until the available hardware, energy resources, load requirements, and test conditions are documented.

The strongest initial architecture hypothesis is a modular electrical-coupling approach: independent source/generator modules feeding a common, protected electrical bus. This is a research recommendation, not a final design decision.

## 2. Scope, Boundaries and Evidence Labels

### In scope
- Electromagnetic generator principles and permanent-magnet topologies
- Rotor, stator, winding, air-gap and magnetic-circuit considerations
- Mechanical input power, torque, speed and transmission
- Engine, wind, hydro and human-powered input modules
- Rectification, DC conversion, protection and energy-storage interfaces
- Thermal, mechanical and electrical safety
- Feasibility calculations and future verification requirements

### Out of scope for this baseline
- Solar PV integration
- Construction instructions, fabrication drawings or wiring instructions
- Claims that a prototype exists or has been tested
- Self-running, over-unity or energy-multiplication claims
- Grid connection or export approval
- Battery chemistry or pack configuration selection before cell identification

### Evidence labels
- **Established principle:** supported by standard physics or engineering references.
- **Published evidence:** reported in a cited technical paper, report or official guide.
- **Engineering assessment:** reasoned interpretation of cited evidence.
- **Proposal:** a candidate design direction requiring review.
- **Unknown:** requires hardware data, resource measurements, calculations or controlled testing.

## 3. Fundamental Electromagnetic Principles

An electrical generator converts mechanical input into electrical output through electromagnetic induction. Faraday's law relates induced electromotive force to the rate of change of magnetic flux linkage:

e = -N(dΦ/dt)

Here e is induced electromotive force in volts, N is the number of series turns, and Φ is magnetic flux through one turn in webers.

The negative sign represents Lenz's law: induced current produces an electromagnetic effect opposing the change that created it. Under load, this electromagnetic reaction produces counter-torque at the generator shaft. Consequently, extracting more electrical power requires more mechanical input power.

A permanent magnet supplies magnetic excitation; it is not a continuous energy source. A stationary magnet and stationary coil do not provide continuous electrical output. Continuous generation requires relative motion or another time-varying flux mechanism and an external energy input.

**Evidence**
- OpenStax, University Physics Volume 2, Lenz's law: https://openstax.org/books/university-physics-volume-2/pages/13-2-lenzs-law
- OpenStax, University Physics Volume 2, Electric Generators and Back EMF: https://openstax.org/books/university-physics-volume-2/pages/13-6-electric-generators-and-back-emf
- U.S. Department of Energy Fundamentals Handbook, Electrical Science, Volume 1: https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL1.pdf

## 4. Generator Topology Review

### 4.1 Radial-flux permanent-magnet machine

In a radial-flux machine, the principal air-gap magnetic flux crosses radially between rotor and stator. The cylindrical arrangement is widely used in electric machines and benefits from mature design and manufacturing methods.

Potential strengths include established design practice, broad speed/rating applicability and conventional cylindrical packaging. Design issues include rotor retention, magnet mechanical integrity, air-gap concentricity, bearing alignment, winding temperature, core loss, cooling and cogging torque.

### 4.2 Axial-flux permanent-magnet machine

In an axial-flux machine, the main air-gap flux is parallel to the shaft axis. Disc-like rotor and stator arrangements can provide a large active radius and may be attractive where low-speed torque and a compact axial package matter.

Potential strengths include geometry suited to direct-drive or low-speed concepts, large effective radius and multiple rotor/stator arrangements. Design issues include tight and uniform axial air-gap control, disc stiffness and deflection, bearing loads, magnet retention under centrifugal/vibration loads, and three-dimensional thermal and structural design.

Axial flux is not automatically more efficient or more powerful than radial flux. A fair comparison requires equal rating, cooling assumptions, active-material basis, speed, duty cycle and measurement method.

### 4.3 Axial-radial and other hybrid-flux concepts

A 2026 review describes axial-radial permanent-magnet synchronous machines as a developing family using multiple axial and radial air gaps. It identifies possible gains in torque density and material utilisation, while also noting more complex three-dimensional flux paths, end effects, cooling and manufacturing challenges.

**Assessment:** This is a legitimate advanced research candidate, but it should not be selected solely because it sounds more powerful. It requires electromagnetic simulation, mechanical analysis, thermal analysis and a realistic manufacturing plan.

**Evidence**
- Komorowski & Wardach, Axial-Radial Flux Permanent Magnet Synchronous Machines: A Comprehensive Review, Energies, 18 June 2026: https://www.mdpi.com/1996-1073/19/12/2893
- Samanta et al., A comparative review of radial and axial Flux PMSMs, 2025: https://www.sciencedirect.com/science/article/pii/S277318632500129X
- Mostaman et al., A Review: Various Designs of Radial Flux Permanent Magnet Generator Technologies, IOP Conference Series, 2023: https://iopscience.iop.org/article/10.1088/1755-1315/1261/1/012006

## 5. Mechanical Power, Torque and Speed

The mechanical power available at a rotating shaft is:

P_mech = T × ω = (2π × n × T) / 60

Here P_mech is shaft power in watts, T is torque in newton-metres, n is rotational speed in RPM, and ω is angular speed in rad/s.

A gearbox can trade speed for torque; it cannot create mechanical power. Real transmissions reduce output power because of friction, bearing, belt, gear-mesh and alignment losses.

Electrical output is lower than mechanical input:

P_electric = η_generator × P_shaft

For a complete chain, overall efficiency is the product of the efficiencies of the relevant stages, for example turbine, transmission, generator, rectifier, DC converter, battery charge/discharge and inverter. The exact chain depends on the chosen source and load.

A useful verification measurement must record shaft RPM, shaft torque (or a defensible method to determine it), voltage, current, waveform/power factor where relevant, temperature and operating duration. Voltage alone is not a measure of useful output power.

**Evidence**
- U.S. DOE Fundamentals Handbook, Electrical Science, Volume 3: https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL3.pdf
- Engineering ToolBox, Work, torque and power transmitted: https://www.engineeringtoolbox.com/amp/work-torque-d_1377.html

## 6. Input-Source Feasibility

### 6.1 External engine or motor drive

An engine can act as a prime mover if it receives energy from an external fuel or other independent energy source. An externally powered electric motor can also drive a generator, but its electrical input must be counted as an input to the overall system.

If a battery powers a motor which drives a generator that attempts to recharge the same battery, the arrangement is a lossy conversion loop, not a net energy source. Motor, generator, transmission and power-electronic losses make recovered energy lower than energy consumed.

**Required data:** prime-mover type, rated/continuous shaft power, RPM range, torque curve, duty cycle, fuel or electrical input, control method and operating limits.

### 6.2 Wind input

The kinetic power in undisturbed wind passing through a swept area is:

P_wind = 0.5 × ρ × A × v³

Here ρ is air density, A is rotor swept area and v is wind speed. This is the power in the wind, not the electrical power delivered by a turbine. Aerodynamic capture, drivetrain, generator and converter losses reduce output.

Wind speed is highly influential because of the cubic relationship. A wind system also needs safe overspeed control, braking or other protection appropriate to its design. A permanent-magnet alternator may produce variable voltage and frequency as speed changes; rectification and a suitable charge/control interface may be needed.

NREL research on small wind battery-charging systems warns that rotor, generator and electrical load characteristics must be matched; nameplate ratings alone do not guarantee expected energy capture. An NREL field-test report documents a three-phase rectifier, 48 V battery bus, controller and resistive dump-load arrangement for its specific test system. Those ratings are examples from that system, not design values for this project.

**Evidence**
- U.S. DOE, Small Wind Guidebook: https://www.energy.gov/cmei/systems/windexchange/small-wind-guidebook
- NREL, Optimizing Small Wind Turbine Performance in Battery Charging Applications: https://www.nrel.gov/docs/legosti/old/7808.pdf
- NREL wind turbine control and test report: https://www.nrel.gov/docs/fy01osti/30299.pdf

### 6.3 Hydro input

The theoretical hydraulic power available from water is:

P_hydraulic = ρ × g × Q × H

Here ρ is water density in kg/m³, g is gravitational acceleration in m/s², Q is usable flow rate in m³/s, and H is net head in metres.

Electrical output is lower after hydraulic, turbine, transmission, generator and electrical conversion losses. Flow rate and net head must be measured at the proposed site; a statement that water is available is not enough to estimate power.

Micro-hydro guidance stresses matching turbine speed, generator speed, load type, voltage regulation and drive arrangement. Gearboxes introduce alignment, maintenance, cost and loss considerations; direct coupling may be preferable where turbine and generator speed ranges match.

**Evidence**
- NCAT, Micro-Hydro Power: A Beginners Guide to Design and Installation: https://www.ncat.org/publication/micro-hydro-power-a-beginners-guide-to-design-and-installation/
- Yukon Energy, Mines and Resources, Micro-Hydropower Systems: A Buyer's Guide: https://emrlibrary.gov.yk.ca/ebooks/micro-hydropower-systems-a-buyers-guide.pdf
- JICA, Guideline and Manual for Hydropower Development, Volume 2: https://openjicareport.jica.go.jp/pdf/12024899.pdf

### 6.4 Human-powered input

Human mechanical power is suitable for an auxiliary, demonstration, emergency or low-power input. It should not be assumed to be a high-capacity continuous source.

The Canada Energy Regulator gives an illustrative value of 175 W sustained for one hour for a recreational cyclist, while noting that output varies with fitness, duration and effort. This is a contextual example, not a guaranteed rating for an individual operator.

**Evidence:** Canada Energy Regulator, Is it possible to power your home with a bicycle? (2 June 2021): https://www.cer-rec.gc.ca/en/data-analysis/energy-markets/market-snapshots/2021/market-snapshot-possible-power-your-home-with-bicycle.html

## 7. Proposed System Architecture (Not Approved)

### Candidate architecture: independent mechanical inputs, shared electrical bus

Each source has its own mechanical interface and appropriately selected generator. Each generator output is conditioned and protected before connection to a common DC bus.

Conceptual flow:

- External Engine/Motor → Generator Module → Protection/Conversion ┐
- Wind Turbine → Generator Module → Rectifier/Controller ─────────┤
- Hydro Turbine → Generator Module → Rectifier/Controller ────────┼→ Managed DC Bus
- Human Drive → Generator Module → Rectifier/Converter ───────────┘
- Managed DC Bus → Future Battery System and/or DC Loads/Inverter

This arrangement is proposed because the four sources have different speed, torque, intermittency and control characteristics. Electrical coupling can avoid forcing all sources to operate at one common shaft speed.

A shared mechanical shaft remains a possible alternative for a later study, but it introduces source synchronisation, clutching/freewheeling, back-driving, overspeed, torque transients and mechanical isolation issues. It should not be assumed to be simpler.

### Electrical integration requirements

- Each source requires a compatible rectifier or conversion stage where applicable.
- Each source needs voltage and current limits appropriate to its generator and operating envelope.
- Reverse-current paths and unintended motor operation must be prevented.
- Battery charging requires a controller matched to exact cell chemistry, series count and manufacturer limits.
- A DC bus needs appropriately rated isolation, fusing, wiring, disconnects and fault protection.
- AC output, if required, needs a properly rated inverter and a separate safety/compliance review.
- Wind and hydro sources need safe shutdown and energy-management strategies when the load or battery cannot accept power.

This block diagram is conceptual only. It is not a wiring diagram or construction instruction.

## 8. Permanent Magnets and Magnetic Design

The available heavy magnets are a potential hardware resource, but their type and properties are unknown. Before design selection, record:
- Magnet material/grade if known (for example, NdFeB, ferrite or SmCo)
- Dimensions and geometry
- Pole orientation and intended array arrangement
- Manufacturer data or measured flux density, if available
- Temperature rating and corrosion protection
- Physical condition, chips, cracks and coating damage

The useful magnetic design depends on the flux crossing the active coil area, flux waveform, air gap, pole count, winding turns, conductor area, speed and magnetic return path. A magnet's holding force or apparent strength does not by itself specify generator performance.

Surface-mounted magnets can be exposed to higher mechanical and thermal stress; magnet retention, rotor structural integrity and temperature-dependent demagnetisation must be considered. Advanced arrays such as Halbach arrangements may improve field distribution in some geometries but increase assembly and manufacturing complexity. These are candidates for analysis, not assumed upgrades.

## 9. Power Electronics and Storage

Generator output may be variable-frequency AC, three-phase AC, or DC depending on machine topology. The interface must be selected from measured generator characteristics, not guessed from a nominal voltage.

Potential stages include rectification where AC-to-DC conversion is required, DC/DC conversion or charge control matched to the source and load, DC bus protection and monitoring, battery charge management after battery identification, and an inverter for AC loads if later required.

The NREL wind-battery research demonstrates that the electrical load and converter characteristics influence how much energy a wind-generator system captures. A rectifier alone does not guarantee optimal or safe charging.

The available battery cells must not be connected into a pack or charged until chemistry, manufacturer, capacity, condition, cell matching and safe operating limits are established. Lithium-ion packs require monitoring and protection against operation outside specified voltage, current and temperature limits. A suitable BMS normally provides protective switching, sensing and, where applicable, cell balancing.

**Evidence:** onsemi, Battery Protection Module in Battery Management System, application note AND90435/D: https://www.onsemi.com/download/application-notes/pdf/and90435-d.pdf

## 10. Thermal, Mechanical and Electrical Safety

This is a high-energy rotating and electrical system concept. The safety case must be developed before any physical testing.

Key hazard groups:
- **Rotating machinery:** shaft failure, imbalance, entanglement, bearing failure, vibration and overspeed.
- **Magnetic assemblies:** strong attraction forces, pinch/crush injuries, sudden magnet collision, brittle magnet fragments and interference risks for magnetically sensitive devices.
- **Electrical output:** shock, arcing, short circuits, hot conductors, overcurrent and unexpected stored energy.
- **Batteries:** short-circuit heating, incorrect charging, cell mismatch, thermal runaway and fire propagation.
- **Wind/hydro inputs:** uncontrolled rotation, water ingress, flooding, blade/turbine mechanical failure and difficult emergency shutdown.
- **Thermal:** winding insulation damage, hot bearings, converter overheating and magnet temperature limits.

Required design reviews include rotor containment, shaft and coupling ratings, bearing loads, guarding, overspeed protection, emergency isolation, electrical protection coordination, thermal monitoring and battery-specific protection. Strong magnets and high-speed rotors should not be handled or tested casually.

No construction or live testing is authorised by this report.

## 11. Feasibility Assessment

| Area | Baseline assessment | Evidence still required |
|---|---|---|
| Electromagnetic generation | Established physical principle | Selected topology and machine parameters |
| Radial-flux generator | Mature candidate | Speed, power and packaging requirements |
| Axial-flux generator | Plausible candidate | Air-gap, structural and thermal analysis |
| Axial-radial hybrid | Advanced research candidate | Simulation and manufacturing feasibility |
| Engine input | Feasible if independent shaft power is available | Engine/motor rating and duty data |
| Wind input | Site- and rotor-dependent | Wind resource, swept area and control envelope |
| Hydro input | Site-dependent | Net head, usable flow and seasonal variation |
| Human input | Auxiliary/low-power role | Ergonomic and measured sustainable input |
| Shared DC bus | Plausible modular integration | Voltage window, source controllers and protection |
| Battery storage | Not yet selectable | Cell identity, condition, chemistry and BMS requirements |
| Overall capacity/efficiency | Not determined | Complete input/output measurements |

**Baseline conclusion:** The concept is technically plausible as a multi-input energy conversion system, provided each source supplies real external mechanical energy and each conversion stage is correctly sized. The available evidence does not yet justify a specific generator topology, output rating, efficiency target or battery configuration.

## 12. Required Hardware Inventory

Before a detailed architecture can be frozen, collect the following information.

### Motors and generators
- Quantity, motor type and photographs of labels
- Rated voltage, current, power, RPM and duty rating
- Shaft diameter, mounting and physical dimensions
- Whether each motor is brushed DC, brushless DC, stepper, induction or another type

### Magnets
- Quantity, dimensions, shape and material/grade if known
- Manufacturer data and temperature rating
- Condition and any known damage

### Gears and mechanical parts
- Gear type, tooth count and ratios
- Shaft, bearing, coupling and frame dimensions
- Material and visible condition

### Batteries and electrical components
- Cell chemistry, exact model, nominal voltage and capacity
- Cell condition and provenance, where known
- Existing BMS, rectifiers, regulators, meters, fuses and inverter ratings
- Wire and connector ratings, where marked

### Energy resource data
- Engine/motor: rated and continuous shaft output
- Wind: measured speed distribution and intended rotor area
- Hydro: net head and usable flow rate
- Human input: intended mechanism and realistic duty duration

## 13. Open Engineering Questions

1. What electrical output is required: DC, AC, or both?
2. What are the target continuous power and peak power? Neither is defined yet.
3. Is the engine a fuel-powered prime mover or an externally powered electric motor?
4. What are the exact types and ratings of the available motors?
5. What magnet material, grade, dimensions and temperature limits are available?
6. What battery chemistry and cell models are present?
7. What wind resource and hydro head/flow are realistically available?
8. What size, weight, noise, cost and operating-duration constraints apply?
9. Is the first objective a research demonstrator, a useful off-grid supply, or a larger power system?
10. What testing instruments and safe test environment will be available?

## 14. Recommended Research and Development Gates

| Gate | Work | Exit evidence |
|---|---|---|
| G0 — Baseline | This report and source register | Reviewed baseline and unresolved questions |
| G1 — Inventory | Identify all available hardware | Photos, labels, dimensions and ratings |
| G2 — Requirements | Define loads, output and operating profile | Approved requirements specification |
| G3 — Architecture | Compare modular DC bus vs mechanical coupling | Decision matrix and approved architecture |
| G4 — Engineering | Electromagnetic, mechanical, thermal and electrical calculations | Reviewed calculations and risk assessment |
| G5 — Detailed design | Select components and protection concepts | Design review approval |
| G6 — Controlled test plan | Define instrumentation, isolation and acceptance criteria | Approved test protocol |
| G7 — Prototype and verification | Only after explicit authorisation | Logs, measurements, repeatability and review |

**Current gate:** G0 — Baseline research. No implementation, fabrication, wiring, battery assembly or live testing has been performed or authorised.

## 15. References

1. OpenStax, University Physics Volume 2 — Lenz's Law: https://openstax.org/books/university-physics-volume-2/pages/13-2-lenzs-law
2. OpenStax, University Physics Volume 2 — Electric Generators and Back EMF: https://openstax.org/books/university-physics-volume-2/pages/13-6-electric-generators-and-back-emf
3. U.S. Department of Energy, DOE Fundamentals Handbook: Electrical Science, Volume 1: https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL1.pdf
4. U.S. Department of Energy, DOE Fundamentals Handbook: Electrical Science, Volume 3: https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL3.pdf
5. Komorowski & Wardach (2026), Axial-Radial Flux Permanent Magnet Synchronous Machines: A Comprehensive Review: https://www.mdpi.com/1996-1073/19/12/2893
6. Samanta et al. (2025), A comparative review of radial and axial Flux PMSMs: https://www.sciencedirect.com/science/article/pii/S277318632500129X
7. Mostaman et al. (2023), A Review: Various Designs of Radial Flux Permanent Magnet Generator Technologies: https://iopscience.iop.org/article/10.1088/1755-1315/1261/1/012006
8. U.S. DOE, Small Wind Guidebook: https://www.energy.gov/cmei/systems/windexchange/small-wind-guidebook
9. Drouilhet, Muljadi & Holz, NREL, Optimizing Small Wind Turbine Performance in Battery Charging Applications: https://www.nrel.gov/docs/legosti/old/7808.pdf
10. NREL, WindLite turbine electrical system and field test report: https://www.nrel.gov/docs/fy01osti/30299.pdf
11. NCAT, Micro-Hydro Power: A Beginners Guide to Design and Installation: https://www.ncat.org/publication/micro-hydro-power-a-beginners-guide-to-design-and-installation/
12. Yukon Energy, Mines and Resources, Micro-Hydropower Systems: A Buyer's Guide: https://emrlibrary.gov.yk.ca/ebooks/micro-hydropower-systems-a-buyers-guide.pdf
13. JICA, Guideline and Manual for Hydropower Development, Volume 2: https://openjicareport.jica.go.jp/pdf/12024899.pdf
14. Canada Energy Regulator (2021), Is it possible to power your home with a bicycle?: https://www.cer-rec.gc.ca/en/data-analysis/energy-markets/market-snapshots/2021/market-snapshot-possible-power-your-home-with-bicycle.html
15. onsemi, Battery Protection Module in Battery Management System, AND90435/D: https://www.onsemi.com/download/application-notes/pdf/and90435-d.pdf

---

## Document Control

- This report is a research baseline, not a certified engineering design.
- Source availability and publication details were checked during the research session on 29 December 2026.
- Numerical examples in cited sources are not project specifications.
- Hardware claims remain unverified until inventory evidence is supplied.
- Changes to the system architecture require review and explicit approval.
- Implementation remains locked unless separately authorised.
