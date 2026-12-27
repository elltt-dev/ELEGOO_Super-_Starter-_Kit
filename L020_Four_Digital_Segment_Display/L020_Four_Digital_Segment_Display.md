# L020_Four_Digital_Segment_Display – 4-Digit 7-Segment Display

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Use the 74HC595 shift register from Lesson 19 to drive a **4-digit 7-segment display**, and make it step through the numbers 1 to 9 and the letters A to F.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | 74HC595 shift register (16-pin chip) |
| 1 | 4-digit 7-segment display (common cathode, 12 pins) |
| 8 | 220 Ω resistors (one for each segment) |
| 1 | Breadboard |
| many | Jumper wires |

## What I learned

### The 4-digit display
- It is **four 7-segment digits in one block**. It has **12 pins**: 8 for the segments (**a, b, c, d, e, f, g and dp**) and 4 for the digits (**D1, D2, D3, D4**).
- The segment pins are **shared by all four digits**. So the same pattern goes to every digit. The digit pins decide which digits are allowed to light.
- This display is **common cathode**. A digit lights when its D pin is connected to **GND**, and a segment lights when its pin is `HIGH`.
- This sketch only sends **one pattern** and has **no pins for choosing a digit**. So the digit pins have to be wired to GND by hand. With all of D1 to D4 on GND, all four digits show the same character. With only one D pin on GND, only that one digit lights.
- To show **different** numbers on each digit (like a clock), the Arduino has to switch the digits on one at a time, very fast, so they look like they are all lit. That is called **multiplexing**, and this sketch does not do it.

### 74HC595 shift register
- Same chip as Lesson 19. It takes the 8 bits of a pattern on **one wire** and puts them on **8 output pins** at the same time.
- This time I used different Arduino pins:

| Name | Chip pin | Arduino pin | Job |
|------|----------|-------------|-----|
| DS (data) | 14 | 8 | The bits are sent here, one at a time |
| SH_CP (clock) | 11 | 10 | Each pulse shifts the next bit in |
| ST_CP (latch) | 12 | 9 | When it goes HIGH, the 8 bits appear on the outputs |

### The patterns
- Each character is stored as one byte in **hexadecimal** (the `0x` in front). Each bit is one segment: `1` = on, `0` = off.
- The bit order is different from Lesson 19. Here **bit 0 = segment a**, bit 1 = b, … bit 6 = g, and **bit 7 = dp**.

| Number sent | Shows | Hex | Segments lit |
|-------------|-------|-----|--------------|
| 0 | 0 | `0x3f` | a b c d e f |
| 1 | 1 | `0x06` | b c |
| 2 | 2 | `0x5b` | a b d e g |
| 3 | 3 | `0x4f` | a b c d g |
| 4 | 4 | `0x66` | b c f g |
| 5 | 5 | `0x6d` | a c d f g |
| 6 | 6 | `0x7d` | a c d e f g |
| 7 | 7 | `0x07` | a b c |
| 8 | 8 | `0x7f` | a b c d e f g |
| 9 | 9 | `0x6f` | a b c d f g |
| 10 | A | `0x77` | a b c e f g |
| 11 | b | `0x7c` | c d e f g |
| 12 | C | `0x39` | a d e f |
| 13 | d | `0x5e` | b c d e g |
| 14 | E | `0x79` | a d e f g |
| 15 | F | `0x71` | a e f g |
| 16 | (blank) | `0x00` | none |

- Letters A to F are the digits of **hexadecimal** (base 16), which is why they are in the table after 9. A lowercase **b** and **d** are used because a capital B would look the same as 8, and a capital D the same as 0.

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
| 11 | SH_CP (clock) | Arduino pin 10 |
| 12 | ST_CP (latch) | Arduino pin 9 |
| 13 | OE (output enable) | GND |
| 14 | DS (data) | Arduino pin 8 |
| 16 | VCC | 5V |

**4-digit display:** the 8 segment pins are connected to the chip outputs above, and the digit pins **D1 to D4 go to GND** (see "The 4-digit display" above). Check the datasheet or the labels to find which display pin is which segment and which is which digit.

Pin 10 must be tied to 5V and pin 13 to GND, or the chip will not output anything.

My circuit (the 4-digit display is in the middle of the breadboard, and the 74HC595 chip is on the left):

![My 4-digit display circuit](images/circuit_overview.jpg)

## Code

Sketch: [L020_Four_Digital_Segment_Display.ino](L020_Four_Digital_Segment_Display.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the sketch is named `L020_Four_Digital_Segment_Display.ino`.

How the sketch works:
- `latch`, `clock` and `data` name the three control pins (9, 10 and 8).
- `table[]` is an array that holds the pattern for each character. Index 0 is "0", index 10 is "A", and index 16 is blank.
- `setup()` sets all three pins as outputs.
- `Display(num)` shows one character:
  1. `digitalWrite(latch, LOW)` gets the chip ready to receive.
  2. `shiftOut(data, clock, MSBFIRST, table[num])` sends the 8 bits of the pattern. `MSBFIRST` means the most significant (leftmost) bit is sent first, so after 8 bits the first bit ends up on Q7 and the last on Q0. That is why bit 0 is segment a.
  3. `digitalWrite(latch, HIGH)` makes the pattern appear on the outputs.
- `loop()` calls `Display(1)` to `Display(15)` one after the other, with `delay(500)` (half a second) after each.

## How to run

1. Build the circuit as in the wiring table. Check every wire twice, because there are many.
2. Open `L020_Four_Digital_Segment_Display.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Click **Upload**.
5. The display should show **1 2 3 4 5 6 7 8 9 A b C d E F**, two characters per second, then start again from 1.

## If it does not work

- **Nothing lights up:** check 5V and GND on the chip, pin 10 (5V) and pin 13 (GND). Also check that at least one digit pin (D1 to D4) is on GND.
- **Only some digits light up:** the digit pins that are not on GND stay off. That is normal if only some are connected.
- **Wrong segments light up:** one of the segment wires is on the wrong pin. Compare each wire with the table.
- **Dim segments:** check that each segment has its resistor.
- **Garbled characters:** check the three control wires (pins 8, 9 and 10).

## Things I noticed and challenges

- The loop starts at `Display(1)`, so the display **never shows 0**. Index 0 of the table is the "0" pattern, but the sketch never calls it.
- The sketch calls `Display(15)` as its last step, and index 16 (blank) is never used either.
- Lesson 19 used `LSBFIRST` and wrote the patterns in binary with `a` as the leftmost bit. This sketch uses `MSBFIRST` and hex with `a` as bit 0. Both end up with Q0 = a, just written in a different way.
- The variable is called `clock`, which is also the name of a function in C. It works here because the sketch never uses that function, but a different name (like `clockPin` in Lesson 19) would be safer.

Challenges:
1. Add `Display(0)` so the display starts from 0.
2. Rewrite `loop()` with a `for` loop from 0 to 15, so it needs far fewer lines.
3. Make it count **down** from F to 0.
4. Light the **decimal point** by adding `0x80` to a pattern (for example `0x3f | 0x80`).
5. Find out how to show a **different** digit on each of the four positions using the D1 to D4 pins and multiplexing.
6. Use a push button (L05) to step to the next character each time it is pressed.

<!-- Fill in with your own notes: -->
- What I saw on the display:
- What went wrong or surprised me:
