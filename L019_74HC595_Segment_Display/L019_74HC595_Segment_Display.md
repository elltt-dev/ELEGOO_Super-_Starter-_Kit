# L019_74HC595_Segment_Display – 74HC595 Shift Register and 7-Segment Display

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Use a 74HC595 shift register to control a 7-segment display with only 3 Arduino pins, and make the display count down from 9 to 0.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | 74HC595 shift register (16-pin chip) |
| 1 | 1-digit 7-segment display (common cathode) |
| 8 | 220 Ω resistors (one for each segment) |
| 1 | Breadboard |
| many | Jumper wires |

## What I learned

### 7-segment display
- The display is made of **7 LEDs** shaped like the digits, called segments **a, b, c, d, e, f and g**. There is also a small **decimal point (dp)**, which makes 8 LEDs in total.
- Lighting different segments makes different digits. For example, segments b and c make a "1".
- This display is **common cathode**: all the LED negative sides are joined together and connected to **GND**. A segment lights when its pin is `HIGH` (1).
- Each segment needs its own **220 Ω resistor**, as in Lesson 3.

### 74HC595 shift register
- Controlling 8 segments directly would take 8 Arduino pins. The 74HC595 does it with **3 pins**.
- It is a **serial-in, parallel-out** chip. The Arduino sends 8 bits one at a time on one wire (serial), and the chip puts them on its 8 output pins at the same time (parallel).
- The three control wires are:

| Name | Chip pin | Arduino pin | Job |
|------|----------|-------------|-----|
| DS (data) | 14 | 2 | The bits are sent here, one at a time |
| SH_CP (clock) | 11 | 4 | Each pulse shifts the next bit in |
| ST_CP (latch) | 12 | 3 | When it goes HIGH, the 8 bits appear on the outputs |

- The latch is why the display does not flicker while the bits are being shifted in. The outputs only change at the end.

### The patterns
- Each digit is stored as one byte. Each bit is one segment: `1` = on, `0` = off.
- The order of the bits, from left to right, is `a b c d e f g dp`.

| Digit | Pattern | Segments lit |
|-------|---------|--------------|
| 0 | `B11111100` | a b c d e f |
| 1 | `B01100000` | b c |
| 2 | `B11011010` | a b d e g |
| 3 | `B11110010` | a b c d g |
| 4 | `B01100110` | b c f g |
| 5 | `B10110110` | a c d f g |
| 6 | `B10111110` | a c d e f g |
| 7 | `B11100000` | a b c |
| 8 | `B11111110` | a b c d e f g |
| 9 | `B11100110` | a b c f g |

- The `B` in front of the number means the number is written in **binary**.
- The decimal point (the last bit) is always 0, so it never lights up.

## Wiring

**74HC595 chip pins** (pin 1 is next to the notch or dot on the chip, and the pins are numbered around the chip in a U shape):

| 74HC595 pin | Name | Connects to |
|-------------|------|-------------|
| 15 | Q0 | Segment a (through a 220 Ω resistor) |
| 1 | Q1 | Segment b (through a 220 Ω resistor) |
| 2 | Q2 | Segment c (through a 220 Ω resistor) |
| 3 | Q3 | Segment d (through a 220 Ω resistor) |
| 4 | Q4 | Segment e (through a 220 Ω resistor) |
| 5 | Q5 | Segment f (through a 220 Ω resistor) |
| 6 | Q6 | Segment g (through a 220 Ω resistor) |
| 7 | Q7 | Decimal point (optional) |
| 8 | GND | GND |
| 9 | Q7' | Not used |
| 10 | SRCLR (reset) | 5V |
| 11 | SH_CP (clock) | Arduino pin 4 |
| 12 | ST_CP (latch) | Arduino pin 3 |
| 13 | OE (output enable) | GND |
| 14 | DS (data) | Arduino pin 2 |
| 16 | VCC | 5V |

**7-segment display:** the common pin (or pins) goes to **GND**. Check the datasheet or the labels to find which display pin is which segment.

Pin 10 must be tied to 5V and pin 13 to GND, or the chip will not output anything.

My circuit from two angles (the 74HC595 chip is in the middle of the breadboard, and the display is on the left):

![My 74HC595 circuit, view 1](images/circuit_overview_1.jpg)

![My 74HC595 circuit, view 2](images/circuit_overview_2.jpg)

## Code

Sketch: [L019_74HC595_Segment_Display.ino](L019_74HC595_Segment_Display.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the sketch is named `L019_74HC595_Segment_Display.ino`.

How the sketch works:
- `seven_seg_digits[10]` is an array that holds the pattern for each digit 0 to 9.
- `latchPin`, `clockPin` and `dataPin` name the three control pins (3, 4 and 2).
- `setup()` sets all three pins as outputs.
- `sevenSegWrite(digit)` shows one digit:
  1. `digitalWrite(latchPin, LOW)` gets the chip ready to receive.
  2. `shiftOut(dataPin, clockPin, LSBFIRST, seven_seg_digits[digit])` sends the 8 bits of the pattern. `LSBFIRST` means the least significant (rightmost) bit is sent first.
  3. `digitalWrite(latchPin, HIGH)` makes the pattern appear on the outputs.
- `loop()` counts down:
  - The `for` loop goes from 10 down to 1, waits 1 second, and shows `digit - 1`. So the display shows **9, 8, 7 … 0**.
  - After 0, the sketch waits 3 more seconds, and then the loop starts again.

## How to run

1. Build the circuit as in the wiring table. Check every wire twice, because there are many.
2. Open `L019_74HC595_Segment_Display.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Click **Upload**.
5. The display should count down from 9 to 0, one number per second, then pause on 0 and start again.

Close-up of the display while it is counting:

![The 7-segment display counting](images/circuit_closeup.jpg)

## If it does not work

- **Nothing lights up:** check 5V and GND on the chip, pin 10 (5V) and pin 13 (GND).
- **Wrong segments light up:** one of the segment wires is on the wrong pin. Compare each wire with the table.
- **Dim segments:** check that each segment has its resistor and the display's common pin is on GND.
- **Garbled digits:** check the three control wires (pins 2, 3 and 4).

## Things I noticed and challenges

- The comment says the sketch waits 4 seconds after reaching 0. This is correct: the 3-second `delay(3000)` plus the 1-second `delay(1000)` at the start of the next loop makes 4 seconds.
- The `for` loop uses `digit` from 10 to 1 and shows `digit - 1`. This is because a `byte` cannot go below 0. If it did, it would jump to 255.
- When the Arduino first starts, nothing has been sent to the chip yet, so the display may show random segments for the first second.

Challenges:
1. Make the display count **up** from 0 to 9.
2. Light the **decimal point** by changing the last bit of the patterns to 1.
3. Add patterns for the letters **A to F** so it can count in hexadecimal.
4. Show a number from a potentiometer or the joystick (L012), scaled to 0–9.
5. Use a push button (L05) to count up each time it is pressed.
6. Change `LSBFIRST` to `MSBFIRST` and see what happens. Then change the patterns so it works again.

<!-- Fill in with your own notes: -->
- What I saw on the display:
- What went wrong or surprised me:

## Next

Lesson 20 – coming soon.
