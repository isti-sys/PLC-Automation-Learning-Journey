## Summary
Ladder Diagram is not complicated programming. It is just an electrical circuit drawing.
One rung = one sentence: **IF this happens, THEN turn that on.**

## AND (Series)
Both must be ON.
Example: Start Button AND Safety Door Closed -> Motor ON
If the door is open, the motor will not run. This is for safety.

## OR (Parallel)
Only one is enough.
Example: Start from Panel OR Start from HMI -> Motor ON

## Latching Circuit
Press Start once and release it, the motor keeps running.
How it works: The motor output is wired in parallel with the Start button.
Press Stop to turn it off.

## Hands-On Project: Tinkercad Simulation

### Project 1: Push Button -> LED
![Push Button LED](images/01-pushbutton-led-on.png)
Press the button, LED turns on. Release it, LED turns off.

### Project 2: AND / Interlock
![AND Off](images/02-and-interlock-off.png)
Slide Switch OFF, Push Button pressed, LED stays OFF. This is a safety interlock.

![AND On](images/03-and-interlock-on.png)
Slide Switch ON, Push Button pressed, LED turns ON.
Lesson learned: A Slide Switch has 3 pins. The middle pin must be used. Wrong terminal = signal is disconnected.

### Project 3: OR / Parallel
![OR Parallel](images/04-or-parallel.png)
Press Push Button only, LED turns ON. Turn on Slide Switch only, LED also turns ON.
