# L09_servo – Servo Motor

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Control a servo motor with the Arduino so that its arm sweeps back and forth from 0° to 180° and back.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | Servo motor (SG90) |
| 3 | Jumper wires (or the servo's own 3-pin connector plugged into a breadboard) |
| 1 | Breadboard (optional) |

## What I learned

### Servo motor
- A servo is a small motor with built-in electronics that moves its arm to a **specific angle** and holds it there.
- A normal servo turns about **180°**, from 0° to 180°. It does not spin around and around.
- It has three wires:

| Wire (usual colors) | Purpose |
|---------------------|---------|
| Brown (or black) | GND |
| Red | 5V power |
| Orange (or yellow, white) | Signal from the Arduino |

- Wire colors can differ between brands, so check the one in my kit before connecting.

### How the Arduino controls it
- The signal wire carries a repeating pulse. The **length of the pulse** tells the servo which angle to go to.
- The Arduino `Servo` library handles this, so in my code I only say which angle I want.
- `myservo.write(angle)` sends the servo to that angle (0 to 180).

### Power
- A small SG90 servo can run from the Uno's 5V pin over USB.
- Bigger servos, or several servos at once, need their own external power supply. Otherwise they can make the Arduino reset or behave strangely.

## Wiring

| Servo wire | Arduino pin |
|------------|-------------|
| Brown (GND) | GND |
| Red (power) | 5V |
| Orange (signal) | Digital pin 9 |

![My servo circuit](images/servo_circuit.jpg)

## Code

Sketch: [L09_servo.ino](L09_servo.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the sketch is named `L09_servo.ino`.

How the sketch works:
- `#include <Servo.h>` loads the Servo library that comes with the Arduino IDE.
- `Servo myservo;` creates a servo object that I use to control the motor.
- `int pos = 0;` stores the current angle.
- `setup()` starts the Serial connection at 9600 baud and attaches the servo to pin 9 with `myservo.attach(9)`.
- `loop()` has two `for` loops:
  1. The first goes from 0 to 180 in steps of 1°. Each step calls `myservo.write(pos)` and then `delay(15)` to give the servo time to reach the angle.
  2. The second does the same thing in reverse, from 180 back to 0.
- Because `loop()` repeats, the arm sweeps back and forth forever.

## How to run

1. Wire the servo as in the table above.
2. Open `L09_servo.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Click **Upload**.
5. The servo arm should sweep slowly from one side to the other and back.

## Things I noticed and challenges

- `Serial.begin(9600);` is in `setup()`, but nothing is printed, so it is not needed in this sketch.
- Each sweep takes about 2.7 seconds, because 180 steps × 15 ms = 2,700 ms.
- On the Uno, using the Servo library turns off `analogWrite()` (PWM) on pins 9 and 10. Remember this when I use those pins for something else.

Challenges:
1. Change `delay(15)` to a smaller or larger number and see how the speed changes.
2. Limit the sweep to the range 45° to 135°.
3. Make the servo jump to 0°, 90° and 180° with a 1-second pause at each position.
4. Print `pos` to the Serial Monitor while the servo moves.
5. Control the servo with a push button, like L05_digital_input.

<!-- Fill in with your own notes: -->
- What I saw when the servo moved:
- What went wrong or surprised me:

## Next

Lesson 10 – coming soon.
