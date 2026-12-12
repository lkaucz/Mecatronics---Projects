# Mechatronics Projects

Arduino mechatronics projects: a **temperature-controlled heating chamber** (*estufa*)
that drives an incandescent lamp through an AC dimmer and closes the loop with a PID controller, plus the
smaller sketches used to build and test each part. Code comments are in Portuguese.

## Repository structure

```
pid-heating-chamber/      final circuit: DHT11 + 16x2 I2C LCD + AC dimmer + PID control
tinkercad-simulation/     Tinkercad version used to prototype the interface (analog temperature sensor)
ac-dimmer/                stand-alone AC dimmer test (zero-cross detection + Timer1 interrupts)
dht11-test/               DHT11 temperature/humidity reading + potentiometer test
libraries/                zipped copies of the Adafruit DHT and Unified Sensor libraries used at the time
```

Each sketch lives in a folder with the same name, as the Arduino IDE expects: open the `.ino` file directly.

## Heating chamber (`pid-heating-chamber`)

1. On start-up the LCD shows **"Inserir a Temp:"** and the potentiometer selects the target temperature
   (about 25–55 °C).
2. Pressing the push button starts heating. The LCD then shows the measured temperature, humidity and target.
3. Control strategy:
   - below the target → lamp at full power;
   - 3 °C or more above the target → lamp off;
   - from the target up to 3 °C above it → PID (`kp = 1.5`, `ki = 2`, `kd = 1`) sets the dimmer power.
4. Setpoint, input and PID output are printed to the serial port at 115200 baud, so the response can be
   watched in the Arduino **Serial Plotter**.
5. Pressing the button again turns the lamp off and returns to the setpoint screen.

### Wiring

| Component | Arduino pin |
|---|---|
| Zero-cross detector (dimmer module) | D2 (interrupt 0) |
| Dimmer gate / PWM | D3 |
| DHT11 data | A1 |
| Potentiometer (setpoint) | A2 |
| Push button | D8 |
| 16x2 LCD with I2C backpack (address `0x27`) | SDA / SCL |

### Libraries

Install from the Arduino IDE Library Manager:

- **DHT sensor library** (Adafruit) and **Adafruit Unified Sensor** — also in `libraries/`
- **PID** by Brett Beauregard (`PID_v1.h`)
- **LiquidCrystal I2C** (`LiquidCrystal_I2C.h`)

`avr/io.h` and `avr/interrupt.h` come with the AVR core, so the dimmer code targets AVR boards (e.g. Arduino Uno).

> ⚠️ The dimmer switches mains AC voltage. Use an isolated dimmer module (optocoupled zero-cross and TRIAC
> driver) and never touch the circuit while it is plugged in.

## Other sketches

- **`ac-dimmer`** – detects the AC zero crossing on D2, starts Timer1 and fires the TRIAC on D3 after a delay set
  by `OCR1A`; the delay sets the lamp brightness (`FRACO`/`FORTE` define the usable range).
- **`tinkercad-simulation`** – same setpoint/LCD interface as the final circuit, reading an analog temperature
  sensor on A3 instead of the DHT11 (no dimmer or PID yet). The LCD address is `34` (`0x22`).
- **`dht11-test`** – reads the DHT11 on A1 and a potentiometer on A3 and prints both to the serial monitor
  (9600 baud).
