## Summary
This is the most valuable skill. When a machine stops, other people panic, a good engineer stays calm.

## The Steps
1. **Go Online:** Connect the laptop to the PLC and monitor the running program. In Ladder Logic, a green line means the signal is connected.
2. **Find Where It Stops:** Follow the green line from left to right. Where does it stop being green? That is where the problem is.
3. **Check the Physical Device:** Do not change the program first. Check the sensor in the field. Is the cable broken? Is the sensor dirty? Has its position shifted?
4. **Fix the Root Cause:** Do not just bypass it to make it run. Fix the actual cause.

## My Experience
During my Tinkercad project, my LED did not turn on even though all cables looked connected.
The root cause was the Slide Switch wiring. I used the left and right pins, but the middle pin must be used.
After moving the wire to the middle pin, the LED turned on.

## Lesson Learned
90% of problems in a factory are not program errors, but **dirty sensors, loose cables, or empty pneumatic air**.
