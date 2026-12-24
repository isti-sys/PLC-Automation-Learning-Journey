## Summary
Do not mix these two up.

**Sensor = Input (The Eyes of the PLC)**
It reads conditions in the field and reports to the PLC.
- Proximity Sensor: Detects metal objects
- Photoelectric Sensor: Detects objects using light
- Push Button: Input from the operator
- Limit Switch: Detects end position

**Actuator = Output (The Hands of the PLC)**
It moves when the PLC gives a command.
- Motor: Rotates the conveyor
- Solenoid Valve: Opens/closes air for a pneumatic cylinder
- Indicator Lamp / Buzzer: Gives a signal to the operator
- Relay / Contactor: A large switch to turn on a motor. Relay for small loads, Contactor for large motors.

## The Flow
**Sensor reads -> PLC thinks -> Actuator moves**
