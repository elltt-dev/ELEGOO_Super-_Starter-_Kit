[README (9).md](https://github.com/user-attachments/files/36323399/README.9.md)
# ELEGOO Super Starter Kit

My first robotics repo. I work through the ELEGOO Super Starter Kit with an Arduino Uno, one folder per lesson, building up toward robotics projects.

## Lessons

| Lesson | Topic | Folder |
|--------|-------|--------|
| 02 | Blink the built-in LED | [L02_blink](L02_blink/) |
| 03 | LED brightness with different resistors | [L03_LED](L03_LED/) |
| 04 | RGB LED and color mixing with PWM | [L04_RGB](L04_RGB/) |
| 05 | Digital input with push buttons | [L05_digital_input](L05_digital_input/) |
| 08 | Tilt ball switch | [L08_Tilt_ball_switch](L08_Tilt_ball_switch/) |
| 09 | Servo motor | [L09_servo](L09_servo/) |
| 11 | Temperature and humidity sensor (DHT11) | [L011_Temp_Humid_Sensor](L011_Temp_Humid_Sensor/) |
| 12 | Analog joystick module | [L012_Analog_Joystick](L012_Analog_Joystick/) |
| 13 | IR receiver module and remote | [L013_IR_Reciever](L013_IR_Reciever/) |
| 14 | LCD display (16x2) | [L014_LCD_Display](L014_LCD_Display/) |
| 19 | 74HC595 shift register and 7-segment display | [L019_74HC595_Segment_Display](L019_74HC595_Segment_Display/) |

## Repo layout

```
ELEGOO_Super-_Starter-_Kit/
├── README.md
├── L02_blink/
│   ├── L02_blink.ino
│   └── L02_blink.md
├── L03_LED/
│   ├── L03_LED.md
│   └── circuit_10k_ohms
├── L04_RGB/
│   ├── L04_RGB.md
│   ├── L04_RGB.ino
│   └── images/
├── L05_digital_input/
│   ├── L05_digital_input.md
│   └── L05_digital_input.ino
├── L08_Tilt_ball_switch/
│   ├── L08_Tilt_ball_switch.md
│   ├── L08_Tilt_ball_switch.ino
│   └── images/
├── L09_servo/
│   ├── L09_servo.md
│   ├── L09_servo.ino
│   └── images/
├── L011_Temp_Humid_Sensor/
│   ├── L011_Temp_Humid_Sensor.md
│   ├── L011_Temp_Humid_Sensor.ino
│   └── images/
├── L012_Analog_Joystick/
│   ├── L012_Analog_Joystick.md
│   ├── L012_Analog_Joystick.ino
│   └── images/
├── L013_IR_Reciever/
│   ├── L013_IR_Reciever.md
│   ├── L013_IR_Reciever.ino
│   └── images/
├── L014_LCD_Display/
│   ├── L014_LCD_Display.md
│   ├── L014_LCD_Display.ino
│   └── images/
├── L019_74HC595_Segment_Display/
│   ├── L019_74HC595_Segment_Display.md
│   ├── L019_74HC595_Segment_Display.ino
│   └── images/
└── images/
```

Arduino requires a sketch's `.ino` file to have the same name as its folder, so `L02_blink/` holds `L02_blink.ino`.

---

## L02_blink

Blinks the Uno's built-in LED once per second.

![Uno running Blink](images/01_blink_board.png)

Demo video: [L02_blink/blink-demo.mov](L02_blink/blink-demo.mov)

### Wiring

No external wiring. The only connection is the USB cable between the Uno and the computer, which provides power and carries the upload. The LED is the one on the board labelled **L**, wired internally to digital pin 13 (`LED_BUILTIN`).

### How to run

1. Open `L02_blink/L02_blink.ino` in the Arduino IDE.
2. Select **Tools → Board → Arduino Uno** and the correct port (mine was COM3).
3. Click **Upload**.

### What I learned

<!-- Fill in with your own notes. Prompts: -->
- What `setup()` and `loop()` each do:
- What `pinMode`, `digitalWrite` and `delay` do:
- What went wrong or surprised me while uploading:

---

## L03_LED

Changes the brightness of an LED by using resistors of different values (220 Ω, 1 kΩ and 10 kΩ). No code is needed. The Uno only supplies 5V over USB.

**Key idea:** bigger resistor = less current = dimmer LED.

Full notes, circuit and photos: [L03_LED/L03_LED.md](L03_LED/L03_LED.md)

---

## L04_RGB

Mixes red, green and blue light with PWM (`analogWrite`) to make different colors and fade between them.

Full notes, wiring, code and photos: [L04_RGB/L04_RGB.md](L04_RGB/L04_RGB.md)

---

## L05_digital_input

Reads two push buttons with `INPUT_PULLUP`: one turns an LED on, the other turns it off.

Full notes, wiring and code: [L05_digital_input/L05_digital_input.md](L05_digital_input/L05_digital_input.md)

---

## L08_Tilt_ball_switch

Reads a tilt ball switch on pin 2 and turns the built-in LED (pin 13) on while it is tilted.

Full notes, wiring, code and photos: [L08_Tilt_ball_switch/L08_Tilt_ball_switch.md](L08_Tilt_ball_switch/L08_Tilt_ball_switch.md)

---

## L09_servo

Sweeps a servo motor from 0° to 180° and back using the `Servo` library. The signal wire is on pin 9.

Full notes, wiring, code and photo: [L09_servo/L09_servo.md](L09_servo/L09_servo.md)

---

## L011_Temp_Humid_Sensor

Reads temperature and humidity from a DHT11 sensor on pin 2 and prints them to the Serial Monitor every few seconds. Needs the `dht_nonblocking` library.

Full notes, wiring, code and photo: [L011_Temp_Humid_Sensor/L011_Temp_Humid_Sensor.md](L011_Temp_Humid_Sensor/L011_Temp_Humid_Sensor.md)

---

## L012_Analog_Joystick

Reads a joystick's X and Y axes (`analogRead`, 0 to 1023) and its push button, and prints them to the Serial Monitor.

Full notes, wiring, code and photo: [L012_Analog_Joystick/L012_Analog_Joystick.md](L012_Analog_Joystick/L012_Analog_Joystick.md)

---

## L013_IR_Reciever

Receives codes from the IR remote on pin 11 and prints the name of the pressed button to the Serial Monitor. Needs the `IRremote` library.

Full notes, wiring, code and photo: [L013_IR_Reciever/L013_IR_Reciever.md](L013_IR_Reciever/L013_IR_Reciever.md)

---

## L014_LCD_Display

Shows "Hello, World!" and a seconds counter on a 16x2 LCD using the built-in `LiquidCrystal` library.

Full notes, wiring, code and photos: [L014_LCD_Display/L014_LCD_Display.md](L014_LCD_Display/L014_LCD_Display.md)

---

## L019_74HC595_Segment_Display

Uses a 74HC595 shift register to drive a 7-segment display with 3 Arduino pins, counting down from 9 to 0.

Full notes, wiring, code and photos: [L019_74HC595_Segment_Display/L019_74HC595_Segment_Display.md](L019_74HC595_Segment_Display/L019_74HC595_Segment_Display.md)
