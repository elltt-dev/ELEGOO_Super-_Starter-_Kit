# L014_LCD_Display – LCD Display (16x2)

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Show text on a 16x2 LCD screen: print "Hello, World!" on the first row and the number of seconds since the Arduino started on the second row.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | LCD1602 display module (16 columns x 2 rows) |
| 1 | 10 kΩ potentiometer (for contrast) |
| 1 | Breadboard |
| many | Jumper wires |

## What I learned

### LCD1602 display
- The screen can show **16 characters** on each of **2 rows**.
- It uses the common **HD44780** driver chip, which many LCD screens share.
- It has **16 pins**. Pin 1 is on one end of the module, so I check the numbers printed on the board.

| LCD pin | Name | What it does |
|---------|------|--------------|
| 1 | VSS | Ground |
| 2 | VDD | Power, 5V |
| 3 | VO | Contrast (from the potentiometer) |
| 4 | RS | Register select: tells the LCD if I am sending a command or text |
| 5 | R/W | Read/write: tied to ground, so I only write |
| 6 | E | Enable: tells the LCD to read the data |
| 7–10 | D0–D3 | Not used in this lesson |
| 11 | D4 | Data |
| 12 | D5 | Data |
| 13 | D6 | Data |
| 14 | D7 | Data |
| 15 | A | Backlight, + side (5V) |
| 16 | K | Backlight, − side (GND) |

### 4-bit mode
- The LCD can take data on 8 wires (D0–D7), but this lesson uses only **4 wires (D4–D7)**.
- It sends each byte in two halves. That saves 4 Arduino pins and works just as well for text.

### Contrast
- The **potentiometer** sets the contrast of the screen.
- If I see nothing, or only a row of dark blocks, I turn the potentiometer slowly until the letters appear.

### Library
- The sketch uses `LiquidCrystal`, which is **already built into** the Arduino IDE. Nothing needs to be installed.

## Wiring

| LCD pin | Connects to |
|---------|-------------|
| 1 (VSS) | GND |
| 2 (VDD) | 5V |
| 3 (VO) | Potentiometer middle pin (wiper) |
| 4 (RS) | Digital pin 7 |
| 5 (R/W) | GND |
| 6 (E) | Digital pin 8 |
| 11 (D4) | Digital pin 9 |
| 12 (D5) | Digital pin 10 |
| 13 (D6) | Digital pin 11 |
| 14 (D7) | Digital pin 12 |
| 15 (A) | 5V (backlight) |
| 16 (K) | GND (backlight) |

Potentiometer: one outer pin to 5V and the other outer pin to GND.

![My LCD circuit](images/lcd_circuit.jpg)

## Code

Sketch: [L014_LCD_Display.ino](L014_LCD_Display.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the original `HelloWorld.ino` is renamed `L014_LCD_Display.ino`.

How the sketch works:
- `#include <LiquidCrystal.h>` loads the library.
- `LiquidCrystal lcd(7, 8, 9, 10, 11, 12);` creates the screen object and tells it which pins are RS, E, D4, D5, D6 and D7, in that order.
- `setup()`:
  - `lcd.begin(16, 2)` says the screen has 16 columns and 2 rows.
  - `lcd.print("Hello, World!")` writes the message at the start of the first row.
- `loop()` runs over and over:
  - `lcd.setCursor(0, 1)` moves the cursor to column 0 of row 1. Counting starts at 0, so row 1 is the **second** row.
  - `lcd.print(millis() / 1000)` prints the number of seconds since the Arduino started. `millis()` returns milliseconds, so dividing by 1000 gives seconds.

What I should see: "Hello, World!" on the top row, and a number counting up every second on the bottom row.

My LCD running the sketch (the bottom row had just started counting):

![LCD showing Hello, World!](images/lcd_display.jpg)

## How to run

1. Wire the LCD, the potentiometer and the power as in the table above.
2. Open `L014_LCD_Display.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Click **Upload**.
5. Turn the potentiometer until the text is easy to read.

## If it does not work

- **Backlight on but no text, or only a row of blocks:** turn the potentiometer. Then check pins 3, 4, 6 and 11–14.
- **Nothing lights at all:** check 5V and GND on pins 1, 2, 15 and 16.
- **Strange characters:** check the four data wires (D4–D7) for swaps.

## Things I noticed and challenges

- The comment at the top of the sketch says it "shows the time", but it actually shows **seconds since the Arduino started or was reset**, not the real time.
- The LCD only needs **6 Arduino pins**, thanks to 4-bit mode.
- The wires are the hardest part of this lesson, so I should check each pin number carefully.

Challenges:
1. Print my own name instead of "Hello, World!".
2. Use `lcd.clear()` to wipe the screen, then show a different message.
3. Show the temperature from the DHT11 (L011) on the LCD.
4. Show the joystick X and Y values (L012) on the LCD.
5. Show the IR remote button names (L013) on the LCD.
6. Make a long message scroll with `lcd.scrollDisplayLeft()`.

<!-- Fill in with your own notes: -->
- What I saw on the screen:
- What went wrong or surprised me:

## Next

Lesson 15 – coming soon.
