# 01 - Electrical Fundamentals

## Summary
Electricity can be understood like water flowing through a hose.

- **Voltage (Volt):** The water pressure. In a PLC control panel, the standard is **24V DC**.
- **Current (Ampere):** How much water is flowing.
- **Resistance (Ohm):** The blockage in the hose.

## Ohm's Law
`V = I x R`

- To find Voltage: V = I x R
- To find Current: I = V / R
- To find Resistance: R = V / I

## Series vs Parallel
**Series:** Components are wired in one single path. The voltage is divided between them.
Example: Two lamps in series on a 9V battery only get about 4.5V each, so they are dim.

**Parallel:** Each component has its own path directly to the power supply. Each one gets the full voltage.
Example: Two lamps in parallel on a 9V battery both get 9V, so they are bright.

In a control panel, loads are always wired in **parallel** so every sensor and PLC gets the full 24V DC.

## Inside a Control Panel
- **24V DC Power Supply:** +24V is the red wire, 0V is the blue/black wire. This powers the PLC and sensors.
- **MCB:** Circuit protection. If there is a short circuit, the MCB trips first to protect the PLC.
- **Terminal Block:** Where cables enter and exit the panel. This is the first place to check during troubleshooting using a multimeter.

## Practical Check
Set a multimeter to DC Voltage, red probe to +24V, black probe to 0V.
The reading should be **24.0V**. If it reads 0V, the power supply is off.

## Hands-On Project: Tinkercad Simulation

### Project 1: Series vs Parallel
![Series vs Parallel](images/01-series-vs-parallel.png)
Top circuit is series, the lamps are dim because the voltage is divided. Bottom circuit is parallel, the lamps are bright because each lamp gets the full 9V.
