# L011_Temp_Humid_Sensor – Temperature and Humidity Sensor (DHT11)

Part of my ELEGOO Super Starter Kit notes.

**Goal:** Read the temperature and humidity from a DHT11 sensor and print the values to the Serial Monitor.

## Parts used

| Qty | Part |
|-----|------|
| 1 | ELEGOO UNO R3 |
| 1 | DHT11 temperature and humidity sensor |
| 3 | Jumper wires |
| 1 | Breadboard (optional) |

## What I learned

### DHT11 sensor
- One small sensor measures **both** temperature and humidity.
- Inside it are a humidity sensor and a thermistor (a resistor whose value changes with temperature).
- A small chip inside turns the measurements into a digital signal and sends it over **one data wire**.
- It is cheap and easy to use, but not very precise:

| Measurement | Range | Accuracy |
|-------------|-------|----------|
| Temperature | 0 to 50 °C | about ± 2 °C |
| Humidity | 20 to 90 % | about ± 5 % |

- It is also slow. It can only take about **one reading per second**, so the sketch waits between readings.

### Library
- This sketch needs the **`dht_nonblocking`** library, which is included with the ELEGOO kit files.
- To install it in the Arduino IDE: **Sketch → Include Library → Add .ZIP Library…** and choose the library zip from the ELEGOO files.
- If the library is missing, the sketch will not compile and will say it cannot find `dht_nonblocking.h`.

### Serial Monitor
- The sketch sends text to the computer with `Serial.print()`.
- Open **Tools → Serial Monitor** and set the speed to **9600 baud** to see the readings.

## Wiring

The DHT11 module has three pins. Check the labels printed on the module.

| DHT11 pin | Arduino pin |
|-----------|-------------|
| S (signal) | Digital pin 2 |
| Middle pin (power) | 5V |
| − (ground) | GND |

<!-- Add a photo of my own circuit here, for example: -->
<!-- ![My DHT11 circuit](images/dht11_circuit.jpg) -->

## Code

Sketch: [L011_Temp_Humid_Sensor.ino](L011_Temp_Humid_Sensor.ino)

Arduino requires the `.ino` file to have the same name as its folder, so the sketch is named `L011_Temp_Humid_Sensor.ino`.

How the sketch works:
- `#include <dht_nonblocking.h>` loads the sensor library.
- `DHT_SENSOR_TYPE` says the sensor is a DHT11, and `DHT_SENSOR_PIN` says it is on pin 2.
- `DHT_nonblocking dht_sensor(...)` creates the sensor object.
- `setup()` starts the Serial connection at 9600 baud.
- `measure_environment()` is a helper function:
  - It uses `millis()` to check how much time has passed since the last reading.
  - After about 3 seconds it asks the sensor for a new measurement.
  - It returns `true` when a new reading is ready and `false` otherwise.
- `loop()` runs over and over. When `measure_environment()` returns `true`, it prints the result.

Example output in the Serial Monitor:

```
T = 28.0 deg. C, H = 65.0%
```

### Why "non-blocking"?
The usual way to wait is `delay()`, which freezes the whole program. This sketch uses `millis()` instead, so `loop()` keeps running while it waits. This means the Arduino could do other jobs at the same time, such as reading a button.

### New ideas in this code
- **`static`** inside a function means the variable keeps its value between calls.
- **`float *temperature`** is a **pointer**. It lets the function change the variables in `loop()` by giving it their addresses with `&temperature` and `&humidity`.
- **`3000ul`** is the number 3000 as an `unsigned long`, the same type that `millis()` returns.

## How to run

1. Install the `dht_nonblocking` library (see above).
2. Wire the sensor as in the table above.
3. Open `L011_Temp_Humid_Sensor.ino` in the Arduino IDE.
4. Select **Tools → Board → Arduino Uno** and the correct port.
5. Click **Upload**.
6. Open **Tools → Serial Monitor** and set it to **9600 baud**.
7. A new line should appear about every 3 seconds.

## Things I noticed and challenges

- The comment in the code says "Measure once every four seconds", but the code waits **3000 ms**, which is three seconds. The comment does not match the code.
- Breathe gently on the sensor. The humidity reading should jump up. Touching it with a warm finger should raise the temperature.

Challenges:
1. Change the waiting time and see what happens. Try 1500 ms and 5000 ms.
2. Convert the temperature to Fahrenheit with `temperature * 9 / 5 + 32`, and print both.
3. Turn on an LED when the temperature goes above a number I choose.
4. Print the readings in a nicer format, for example `Temperature: 28.0 C`.

<!-- Fill in with your own notes: -->
- The values I saw:
- What went wrong or surprised me:

## Next

Lesson 12 – coming soon.
