# L013_IR_Reciever – IR Receiver Module and Remote

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Receive signals from the infrared (IR) remote control and print the name of the button that was pressed to the Serial Monitor.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | IR receiver module |
| 1 | IR remote control (21 buttons) |
| 3 | Jumper wires |
| 1 | Breadboard (optional) |

## What I learned

### Infrared (IR) light
- A TV remote sends commands as flashes of **infrared light**. Human eyes cannot see it.
- A phone camera can often see it. Point the remote at a phone camera, press a button, and a small light shows on the screen.
- The remote's button presses are turned into a pattern of fast flashes. Each button has its own pattern.

### IR receiver module
- The module has a small sensor that picks up the IR flashes and turns them into a digital signal for the Arduino.
- It has three pins:

| Module pin | Meaning |
|------------|---------|
| S (signal) | Data to the Arduino |
| Middle pin | Power (5V) |
| − | Ground |

- Check the labels on my module, because the order can differ between brands.

### The remote
- A new remote has a small **plastic tab** in the battery slot. Pull it out so the battery can make contact.
- Each button sends a different **code**, a long number written in hexadecimal (like `0xBA45FF00`).
- If I hold a button down, the remote sends a short **repeat** signal instead of the full code again.

### Library
- This sketch needs the **IRremote** library.
- To install it in the Arduino IDE: **Sketch → Include Library → Manage Libraries…**, search for **IRremote**, and click **Install**.
- The sketch uses newer commands (`irrecv.decode()` and `decodedIRData`), so it needs a recent version of the library (version 3 or newer). An old version will cause compile errors.

## Wiring

| IR module pin | Arduino pin |
|---------------|-------------|
| S (signal) | Digital pin 11 |
| Middle pin (power) | 5V |
| − (ground) | GND |

<!-- Add a photo of my own circuit here, for example: -->
<!-- ![My IR receiver circuit](images/ir_receiver_circuit.jpg) -->

## Code

Sketch: [L013_IR_Reciever.ino](L013_IR_Reciever.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the sketch is named `L013_IR_Reciever.ino`.

How the sketch works:
- `#include "IRremote.h"` loads the library.
- `receiver` is set to 11, the pin where the signal wire is connected.
- `IRrecv irrecv(receiver);` creates the receiver object.
- `last_decodedRawData` stores the last code, so a repeat signal can be understood.
- `setup()` starts Serial at 9600 baud, prints a title, and starts the receiver with `irrecv.enableIRIn()`.
- `loop()` checks `irrecv.decode()`. If a signal arrived, it:
  1. Calls `translateIR()`.
  2. Calls `irrecv.resume()` so the receiver is ready for the next signal.
- `translateIR()` does the work:
  - If the signal is a **repeat** (`flags` is not 0), it uses the saved last code and prints `REPEAT!`.
  - Otherwise it prints the new code in hexadecimal, such as `IR code:0xBA45FF00`.
  - A `switch` statement compares the code with the known button codes and prints the button name.
  - Any code that is not in the list prints ` other button`.
  - It saves the code, then waits half a second with `delay(500)` so a single press does not print many times.

### Button codes in this sketch

| Button | Code | Button | Code |
|--------|------|--------|------|
| POWER | 0xBA45FF00 | 5 | 0xE31CFF00 |
| FUNC/STOP | 0xB847FF00 | 6 | 0xA55AFF00 |
| VOL+ | 0xB946FF00 | 7 | 0xBD42FF00 |
| FAST BACK | 0xBB44FF00 | 8 | 0xAD52FF00 |
| PAUSE | 0xBF40FF00 | 9 | 0xB54AFF00 |
| FAST FORWARD | 0xBC43FF00 | 0 | 0xE916FF00 |
| DOWN | 0xF807FF00 | 1 | 0xF30CFF00 |
| VOL- | 0xEA15FF00 | 2 | 0xE718FF00 |
| UP | 0xF609FF00 | 3 | 0xA15EFF00 |
| EQ | 0xE619FF00 | 4 | 0xF708FF00 |
| ST/REPT | 0xF20DFF00 | | |

Example output in the Serial Monitor:

```
IR Receiver Button Decode
IR code:0xBA45FF00
POWER
IR code:0xF30CFF00
1
REPEAT!
1
```

## How to run

1. Install the **IRremote** library (see above).
2. Wire the module as in the table above.
3. Open `L013_IR_Reciever.ino` in the Arduino IDE.
4. Select **Tools → Board → Arduino Uno** and the correct port.
5. Click **Upload**.
6. Open **Tools → Serial Monitor** and set it to **9600 baud**.
7. Point the remote at the receiver and press buttons. The button names should appear.

## Things I noticed and challenges

- Holding a button prints `REPEAT!` and then the same button name again.
- A button that is not in the list prints ` other button`. The remote may also pick up signals from other remotes.
- `delay(500)` freezes the program for half a second after each signal. The Arduino cannot do anything else during that time.
- A comment in the sketch has a spelling mistake ("vairable").

Challenges:
1. Turn the built-in LED (pin 13) on when I press **1** and off when I press **2**.
2. Move the servo from L09_servo with **VOL+** and **VOL-**.
3. Use the number buttons to choose between three different LEDs.
4. Remove the `delay(500)` and see what changes.
5. Add the code of a button I want to use as a new `case`.

<!-- Fill in with your own notes: -->
- What I saw when I pressed the buttons:
- What went wrong or surprised me:

## Next

Lesson 14 – coming soon.
