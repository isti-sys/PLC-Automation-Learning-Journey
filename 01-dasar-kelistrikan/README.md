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

## Inside a Control Panel
- **24V DC Power Supply:** +24V is the red wire, 0V is the blue/black wire. This powers the PLC and sensors.
- **MCB:** Circuit protection. If there is a short circuit, the MCB trips first to protect the PLC.
- **Terminal Block:** Where cables enter and exit the panel. This is the first place to check during troubleshooting using a multimeter.

## Practical Check
Set a multimeter to DC Voltage, red probe to +24V, black probe to 0V.
The reading should be **24.0V**. If it reads 0V, the power supply is off.
