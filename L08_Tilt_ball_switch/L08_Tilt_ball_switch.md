# L08_Tilt_ball_switch – Tilt Ball Switch

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Detect when the switch is tilted by reading it as a digital input, and turn the Uno's built-in LED on while it is tilted.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | Tilt ball switch |
| 2 | Jumper wires |

No external LED is needed. The sketch uses the LED on the board labelled **L**, which is wired to pin 13.

## What I learned

### Tilt ball switch
- It is a small cylinder with a metal ball inside.
- When the switch is tilted past a certain angle, the ball rolls onto the contacts and **connects** the two legs. When it is tilted back, the ball rolls away and the connection **opens**.
- It works like a push button that is "pressed" by tilting instead of pushing.
- It has only two legs and **no polarity**, so it works either way round.

### Reading it with the Arduino
- This is a digital input, like the push buttons in L05_digital_input.
- One leg goes to pin 2 and the other leg goes to GND. No resistor is needed, because the Arduino's internal **pull-up resistor** is turned on in `setup()`.
- With the pull-up on:
  - Switch **open** (not tilted) → pin 2 reads `HIGH`
  - Switch **closed** (tilted) → pin 2 reads `LOW`
- In this sketch the pull-up is switched on with the older method: `pinMode(2, INPUT);` followed by `digitalWrite(2, HIGH);`. The newer way, used in L05, is `pinMode(2, INPUT_PULLUP);`. Both do the same thing.

## Wiring

| Switch leg | Arduino pin |
|------------|-------------|
| Leg 1 (olive wire) | Digital pin 2 |
| Leg 2 (black wire) | GND |

## Photos

| Switch in my hand | Switch wired up |
|-------------------|-----------------|
| ![Tilt switch in hand](images/tilt_switch_in_hand.jpg) | ![Tilt switch wired](images/tilt_switch_wired.jpg) |

In the photo on the left, the orange **L** LED on the board is lit because the switch is tilted.

## Code

Sketch: [L08_Tilt_ball_switch.ino](L08_Tilt_ball_switch.ino)

How the sketch works:
- `ledPin` is set to 13, the built-in LED.
- `setup()` makes pin 13 an `OUTPUT`, makes pin 2 an `INPUT`, and then writes `HIGH` to pin 2 to turn on its pull-up resistor.
- `loop()` runs over and over. It reads pin 2 with `digitalRead(2)`:
  - If the value is `HIGH` (not tilted), the LED is turned **off**.
  - Otherwise it is `LOW` (tilted), and the LED is turned **on**.

## How to run

1. Wire the switch as in the table above.
2. Open `L08_Tilt_ball_switch.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Click **Upload**.
5. Tilt the switch. The LED on the board turns on while it is tilted and off when it is upright.

## Things I noticed and challenges

- The LED follows the switch directly. It is on only while the switch is tilted, and it does not remember anything.
- The switch is mechanical, so it can flicker for a moment while the ball rolls. This is called **bounce**.

Challenges:
1. Reverse the behavior so that the LED is on when the switch is upright.
2. Use `INPUT_PULLUP` instead of the older two-line method.
3. Add an external LED on another pin with a 220 Ω resistor.
4. Print the value of `digitalVal` to the Serial Monitor to watch it change.

<!-- Fill in with your own notes: -->
- What I saw when I tilted it:
- What went wrong or surprised me:

## Next

Lesson 09 – coming soon.
