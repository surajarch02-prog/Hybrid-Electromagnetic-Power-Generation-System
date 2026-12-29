# Safety and Verification Policy

**Status:** Preliminary policy; formal risk assessment pending  
**Applies to:** Research, design review and any separately authorised future test activity

## 1. Core rule

No fabrication, wiring, battery assembly, powered operation or live testing is authorised by the current project baseline. A separate explicit approval is required after design and safety review.

## 2. Hazard categories

- **Rotating machinery:** entanglement, imbalance, shaft/coupling failure, bearing failure, vibration and overspeed.
- **Permanent magnets:** pinch/crush injuries, sudden attraction, brittle fragments, coating damage and risks around magnetically sensitive equipment.
- **Electrical systems:** shock, arc, short circuit, overcurrent, hot conductors and stored-energy hazards.
- **Batteries:** incorrect charging, cell mismatch, short-circuit heating, venting, fire and thermal runaway.
- **Wind/hydro inputs:** uncontrolled rotation, water ingress, flooding, turbine failure and difficult emergency isolation.
- **Thermal:** winding, bearing, converter and magnet overheating.

## 3. Minimum review topics before any future test

- Mechanical strength, rotor retention and containment
- Shaft, coupling, bearing and gearbox ratings
- Guards and exclusion zones for rotating parts
- Overspeed control and safe shutdown
- Electrical isolation, grounding/reference strategy and overcurrent protection
- DC bus and capacitor stored-energy discharge
- Battery chemistry verification and manufacturer-approved protection
- Temperature sensing and thermal limits
- Emergency stop and safe isolation procedure
- Instrument ratings, calibration and measurement uncertainty

## 4. Battery hold point

Unknown cells must not be charged, paralleled, placed in series or assembled into a pack. Identify chemistry, exact model, condition, manufacturer voltage/current/temperature limits and compatible BMS/charger requirements first.

## 5. Evidence and test integrity

A test record should include:
- Test objective and approved procedure
- Hardware identifiers and configuration
- Instrument model, range and calibration status
- Input measurements (shaft torque/speed or source resource)
- Electrical voltage, current and real power
- Temperatures and operating duration
- Ambient conditions
- Raw logs, photographs and deviations
- Repeatability and uncertainty assessment

Voltage alone is not proof of delivered power. Claims of efficiency require measured input and output power at clearly defined system boundaries.

## 6. Stop conditions

Stop and isolate a test if there is unexpected vibration, noise, movement, overspeed, smoke, odour, abnormal temperature rise, insulation damage, unstable output, arcing, leakage, water ingress or any protective-device operation.

This policy is not a substitute for applicable electrical, machinery, battery, fire and local regulatory requirements or qualified supervision.
