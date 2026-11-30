# hidrofresh_pancho_pantera

An Arduino sketch that watches a water line with a flow sensor and switches two
relays on while water is running: one for the Hidrofresh and one for a water
heater (`calentador`). It also shows the flow and the litres used on a 20x4 LCD.

The Hidrofresh is a small electric pump that boosts the water pressure. Without
it there is not enough pressure for the water heater and the washing machine to
work.

In short: open a tap and the pump and the heater turn on; close it and they
turn off.

## What it does

Once per second the sketch:

1. Counts the pulses from a hall-effect flow sensor and converts them to litres
   per minute.
2. Averages the last three readings, so a single noisy second does not switch
   the relays.
3. Turns both relays **on** if the average is above 0.4 L/min, and **off**
   otherwise.
4. Updates three counters and shows them on the LCD and on the serial port.

| Counter | Meaning | Reset |
|---|---|---|
| Flow (`Flujo`) | Average flow, L/min | Continuous |
| Current (`Actual`) | Litres in the current use | Each time the flow starts again |
| Accumulated (`Acum`) | Litres since the device was installed | Never; kept in EEPROM |

The accumulated total is written to EEPROM each time the flow stops, so it
survives a power cut. Writing only at that moment, and not every second, keeps
the EEPROM from wearing out.

On a new board the EEPROM is blank and does not hold a valid number. The sketch
detects this at start-up and begins the total at zero.

## Hardware

| Part | Connection |
|---|---|
| Arduino with interrupt 0 on pin 2 (Uno, Nano or similar) | |
| Hall-effect water flow sensor | Signal to digital pin 2, plus Vcc and Gnd |
| Relay for the Hidrofresh pump | Digital pin 3 |
| Relay for the water heater | Digital pin 4 |
| 20x4 character LCD with an I2C backpack | SDA and SCL |

The relays are driven **active-low**: the sketch writes `LOW` to switch them on
and `HIGH` to switch them off, which is how most relay modules work.

During start-up the relay pins are first set as inputs with pull-ups, and only
later as outputs. This keeps the relays from clicking on for an instant when the
board is powered.

## Libraries

- [hd44780](https://github.com/duinoWitchery/hd44780) by Bill Perry. It finds
  the I2C address of the display by itself. Install it from the Arduino Library
  Manager.
- `Wire` and `EEPROM`, which come with the Arduino IDE.

## Build and upload

1. Open `Hidrofresh-pancho-pantera-v2.1/Hidrofresh-pancho-pantera-v2.1.ino` in
   the Arduino IDE.
2. Install the `hd44780` library.
3. Select your board and port, then upload.

## Settings

These are constants near the top of the sketch:

| Name | Value | Meaning |
|---|---|---|
| `calibrationFactor` | 6.8 | Sensor pulses per second for each L/min of flow. Depends on the sensor model |
| `caudal_minimo` | 0.4 | Minimum flow, in L/min, that switches the relays on |
| `FLOWS_SIZE` | 3 | Number of one-second readings in the average |

To calibrate, run a known volume of water (for example, fill a 10-litre bucket)
and compare it with the `Current` value. If the sketch reads high, raise
`calibrationFactor`; if it reads low, lower it.

## Serial output

At 9600 baud, one line per second:

```
Flow rate: 5.20L/min	Current: 12.34L	Accum: 1234.56L Hidro ON
```

The LCD shows the same three values, with labels in Spanish.

## Known limitations

- **Switching delay.** Because of the three-second average, the relays react one
  to three seconds after the tap is opened or closed.
- **Maximum flow.** The pulse counter is one byte, so it reads wrong above 255
  pulses per second, which is about 37 L/min with the current calibration.
- **Leftover characters on the LCD.** A line is not cleared before it is
  rewritten, so a stray character can remain when a number gets shorter.

## Credits

The flow measurement is based on the "Liquid flow rate sensor" example by Arvind
Sanjeev (DIYhacking.com).

## License

[MIT](LICENSE)
