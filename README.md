# AMF Actuator Position Control

Academic group project (5 students) at ENIB: position control of a shape-memory alloy (SMA / AMF) actuator. The goal is to precisely control the displacement of a mass attached to an SMA spring by driving its heating current and measuring its position in real time with a distance sensor.

## My contribution

I was responsible for the electronic board design:

- Component selection: the STM32 signal cannot drive the SMA spring directly, so a MOSFET switches the heating current.
- Current measurement: a shunt resistor in series, with an instrumentation amplifier because the shunt voltage is too small to be read correctly by the STM32 ADC.
- KiCad PCB design: track widths adapted to the current (wide tracks for power paths, thinner tracks for small signals).
- Hand soldering of the components, checking polarity, correct component, isolation and continuity with a multimeter at each step.

## Technologies

STM32, KiCad, MOSFET, shunt current sensing, instrumentation amplifier, VL53L0X distance sensor.

## Documents

- `docs/schema_circuit.pdf` — circuit schematic.

## Author

Anouar EL BOUZAIDI — ENIB engineering student, embedded systems and mechatronics.
