# PicoProtoShield

A 100 x 100 mm teaching board for an introductory computer science and electronics class. A Raspberry Pi Pico 2 plugs into the middle, and the board surrounds it with things to read and things to control: buttons, knobs, lights, a display, motion, temperature, infrared, sound and a microphone, plus a servo.

It replaces the Arduino Nano based [NanoProtoShield](https://github.com/ZachEnglish/NanoProtoShieldHW) and keeps the same footprint. The surface-mount parts were chosen from JLCPCB stock so that they can be assembled at the factory.

![Top of the board](PicoProtoShield-top.png)

> **Status: Rev 1.7, not built.** No board has been ordered or tested yet. See [Check before ordering](#check-before-ordering).

## How it teaches

Every part reaches the Pico through a jumper on one of two headers, J1 and J2.

- **Cap fitted:** the part is connected to its default pin, so the examples work straight away.
- **Cap removed:** the part is disconnected, and students can wire that Pico pin to anything they like.

Header rows line up with the Pico's own pins. Rows marked NC are not connected.

## What is on the board

| Feature | Part | Notes |
| --- | --- | --- |
| Controller | Raspberry Pi Pico 2 | In sockets, so it can be replaced |
| Buttons | 4, up, down, left and right | Debounced in hardware, pressed = HIGH |
| Rotary encoder | EC11E with push switch | Push switch pressed = LOW |
| Knobs | 3 potentiometers | Knob 2 shares its pin with the microphone, and knob 3 with the light sensor |
| Light sensor | ALS-PT19 | More light gives a higher reading |
| Red LEDs | 8, on a shift register | 1 = on |
| Two-digit display | Common anode, on two shift registers | 0 = segment on |
| RGBW LEDs | 8 x SKC6812RGBW | One data pin |
| Motion sensor | LSM6DSV (LSM6DSVQTR) | Accelerometer and gyroscope, I2C address 0x6A |
| Temperature | DS18B20 | One data pin |
| Infrared | TSOP38238 receiver, IR333C-A LED | Both face the top edge of the board. The LED bends over the edge so it can be aimed |
| Sound | MAX98357A amplifier and speaker | Digital audio (I2S), so it can play music |
| Microphone | GMI4015 with an LMV321 amplifier | Analog, for claps, whistles and tones |
| Servo header | 3 pins, J12 | For one small 9 g servo |
| Serial socket | 4 pins, J13 | TX, RX, 3.3 V and ground |
| Battery level | CW2015 | I2C address 0x62 |
| I2C sockets | 2 at 3.3 V, 2 at 5 V | Plus a socket for a small OLED screen |
| Battery | Optional single lithium cell | Charges from USB |

## Pin map

[![Pin cheat sheet](docs/PicoProtoShield-pins.png)](docs/PicoProtoShield-pins.pdf)

[Print the one-page PDF](docs/PicoProtoShield-pins.pdf) (US Letter).

| Pico pin | Default use | | Pico pin | Default use |
| --- | --- | --- | --- | --- |
| GP0 | Serial send (TX) | | GP13 | Encoder push |
| GP1 | Serial receive (RX) | | GP14 | Infrared receive |
| GP2 | Encoder A | | GP15 | Infrared send |
| GP3 | Encoder B | | GP16 | Servo |
| GP4 | I2C SDA | | GP17 | Shift register latch |
| GP5 | I2C SCL | | GP18 | Shift register clock |
| GP6 | Button up | | GP19 | Shift register data |
| GP7 | Button down | | GP20 | Temperature |
| GP8 | Button left | | GP21 | Motion interrupt |
| GP9 | Button right | | GP22 | RGBW LEDs |
| GP10 | Sound bit clock | | GP26 | Knob 1 |
| GP11 | Sound left/right clock | | GP27 | Knob 2 or microphone |
| GP12 | Sound data | | GP28 | Knob 3 or light sensor |

Every GP pin on the headers has a job now. To use one for something else, take its cap off.

### Interrupts

Every GP pin on the Pico 2 can trigger an interrupt, so any of them works with `attachInterrupt()`. The cheat sheet marks the ones the library uses:

| Pins | Use |
| --- | --- |
| GP2, GP3 | The library attaches its own interrupts when the encoder is turned on. Leave these alone |
| GP6, GP7, GP8, GP9, GP13 | The library can call your function when a button or the encoder push changes. Use that or your own interrupt, not both |
| GP21 | Carries the motion sensor's interrupt signal. The library does not use it yet |

### Pin check

Every connection above was checked on 2026-12-23 against the board's netlist, the Pico 2 datasheet and the pin function table in Raspberry Pi's Pico SDK. No pin is used for something it cannot do. Points worth knowing if you change anything:

- **No clashes:** I2C uses the I2C0 block. Sound and the RGBW LEDs can use PIO, which works on any pin, and the sound clocks are on neighbouring pins as the Arduino I2S library needs. The shift register pins also suit the SPI0 block.
- **Serial:** GP0 and GP1 are the default pins of `Serial1` (UART0).
- **Shared PWM:** GP0 and GP16 are the same PWM output, so take care if you use GP0 for `analogWrite()` while a servo is running. GP16 and GP17 share a PWM timer, which is fine because the latch is a plain output. So do GP14 and GP15, which is fine while GP14 is an input.
- **3.3 V only:** no 5 V signal reaches a Pico pin. The knobs, microphone and light sensor run from 3.3 V, and Q1 and Q2 convert the 5 V I2C sockets.
- **RP2350-E9 chip bug:** on RP2350 stepping A2, an input can leak up to about 120 uA, so anything that pulls it low must be 8.2k or less. R45 (encoder push) is 4.7k for this reason. Do not raise it. R50 is 4.7k as well, which keeps the infrared LED off if GP15 is ever set as an input. R75 does the same for the servo signal.
- **At power-up:** the infrared LED stays off. The red LEDs and digits may show a random pattern until the first data is sent.
- **Not brought out:** RUN, ADC_VREF and 3V3_EN are left unconnected, which is how the Pico expects them when unused.

### Other jumpers

| Jumper | What it does |
| --- | --- |
| JP1 | Connects GP28 to knob 3 (POT3 side) or the light sensor (LIGHT side) |
| JP3 | Connects GP27 to knob 2 (POT2 side) or the microphone (MIC side) |
| GP10 (on J1) | Remove to silence the speaker |
| J9 | Fit a cap to blank the red LEDs, the left digit or the right digit |

### Microphone

Put the JP3 cap on the MIC side and read GP27 with `analogRead()`. In silence it rests near the middle of the range, about 1.65 V. Sound swings it up and down, and louder sound swings it further.

- **Claps:** look for a sudden large swing.
- **Whistles and tones:** take samples at a steady rate, such as 8,000 per second, and find the strongest frequency.
- The microphone hears the board's own speaker.
- Knob 2 and the microphone share GP27, so only one works at a time. The microphone and the light sensor can be used together.

### Servo

J12 is for **one small 9 g servo** (SG90 size). The pins are marked S (signal), + (5 V) and - (ground). Most small servos use orange or yellow for signal, red for + and brown or black for -. Check yours first.

The servo shares the 5 V supply with everything else. If the Pico restarts when the servo moves, turn the RGBW LEDs down. Do not hold the servo against a stop, and do not connect a larger one.

### Serial

J13 is a 3.3 V serial port, `Serial1` in code. TX goes to the other device's RX, RX goes to its TX, and the grounds must be joined. Never connect a 5 V serial signal.

To join two of these boards, connect TX to RX, RX to TX and GND to GND. Leave 3V3 unconnected, because each board makes its own.

## Static protection

People carry static charge, and a spark into a bare pin can kill a chip. Rev 1.7 adds protection where hands and wires reach the board:

| Where | Protection |
| --- | --- |
| All 26 GP pins on J1 and J2 | U16 to U22, SRV05-4 clamps. Most sit under the Pico |
| I2C sockets J3 to J6 | U14, the same clamp |
| OLED socket J8 | U15, the same clamp |
| J9 pins | R77 to R79, 1k in series |
| Battery plug J11 | R80 and C47 slow down a spike before it reaches Q6 |
| Battery switch SW6 | Its metal frame is connected to ground |

The buttons, encoder, servo signal and serial signals already had resistors in their paths.

This lowers the risk but does not remove it, and it has not been tested. The Pico's own USB socket is not covered. In class, unplug USB before moving wires, and touch a GND pin first.

## Software

The Arduino library and examples are in [PicoProtoShieldLibrary](https://github.com/ZachEnglish/PicoProtoShieldLibrary).

## Power

- **USB:** plug into the Pico. This is the normal way to run the board.
- **External supply (J7):** the factory leaves these two holes empty. To use them, solder in a 1x02 socket or two wires. 5.5 V maximum. Watch the + and - marks.
- **Battery (J11):** optional, see below.

Keep everything on the 3.3 V supply under 300 mA in total.

### Using a battery

Use one 3.7 V lithium cell of **500 mAh or more** with a 2-pin JST-PH plug.

**Check + and - against the marks on the board first.** Battery makers do not agree on which wire goes where. The circuit is designed to block a reversed battery, but that has not been tested on a real board.

- The battery charges at about 0.23 A whenever USB is connected, with the switch on or off. Red means charging and green means full.
- With USB connected and no battery fitted, the green light stays on and the red one flickers. This is expected.
- The switch only affects the battery. USB always runs the board, and takes over from the battery when it is connected.
- A newly connected battery may need USB once before it will run the board.
- The Pico may restart when USB is unplugged.
- Code can read the battery voltage and an estimate of the charge left from the CW2015 at I2C address 0x62. The chip powers up asleep: write 0x00 to register 0x0A to wake it. The estimate assumes a common 4.2 V cell, and is not reliable without a battery fitted.
- Charging with the RGBW LEDs at full brightness, or with a servo working hard, could draw more than 500 mA from USB.

## Files

| File | Contents |
| --- | --- |
| `PicoProtoShield.kicad_pro` | The KiCad project. Open this one, in KiCad 10 |
| `PicoProtoShield-schematic.pdf` | The schematic, for reading without KiCad |
| `*.kicad_sch`, `PicoProtoShield.kicad_pcb` | Schematic sheets and board layout |
| `PicoProtoShield.kicad_sym`, `PicoProtoShield.pretty/` | Symbols and footprints made for this board. `RaspberryPi_Pico_Socketed` is KiCad's own Pico footprint with room allowed for low parts under the Pico |
| `PicoProtoShield.3dshapes/` | Simple 3D shapes for parts that KiCad has no model of. They are for pictures only: heights and small details are approximate |
| `PicoProtoShield-top.png`, `PicoProtoShield-bottom.png` | Pictures of the board |
| `PicoProtoShield.dsn`, `PicoProtoShield.ses` | Autorouter input and result from Rev 1.1, for reference. The board was finished by hand afterwards, so do not import the `.ses` again |
| `docs/` | The pin cheat sheet as PDF, PNG and SVG |
| `fab/` | Files for ordering |
| `jig/` | A 3D printed jig for bending the infrared LED's legs |

## Ordering from JLCPCB

1. Upload `fab/PicoProtoShield-gerbers.zip`. The board has 2 layers and measures 100 x 100 mm.
2. Turn on assembly for the top side and choose **Economic** assembly, which covers 2 to 50 boards. Every part in the files was listed for it when last checked (December 2026 to January 2027), so check stock and prices again when you order. If the quote insists on Standard, look for the one part marked Standard only and swap it.
3. Upload `fab/bom.csv` and `fab/placement.csv`. They cover the surface-mount parts and the through-hole parts that JLCPCB solders by hand: headers, sockets, knobs, encoder, speaker, infrared receiver, battery connector and battery switch. J9 appears as J9A and J9B because it is filled with two 1x03 headers side by side.
4. Check the position and rotation of every part in the preview. `A1A` and `A1B` are the two 20-pin sockets for the Pico 2. The lever of the battery switch `SW6` must point out over the left edge.

### Part to fit yourself

One part is left out of the assembly files on purpose. It is listed in [`fab/hand-fit.csv`](fab/hand-fit.csv).

- **Infrared LED (D17):** its legs bend over the board edge, so it must not be soldered flat against the board. The short leg goes in the hole marked K. A small [3D printed jig](jig/README.md) bends the legs to the right place. It has not been test printed yet.

You also need a Raspberry Pi Pico 2 with header pins, jumper caps, a knob for the encoder's 6 mm flatted shaft and, if you want them, an OLED module and a battery. These plug in.

The test points (TP1 to TP31) are bare pads and are left out of both files on purpose.

### Check before ordering

- The OLED sockets are in the same place relative to each other as on the old NanoProtoShield, with the same pin order, so the same module fits. Check the labels on any other module: J8 reads GND, VCC, SCL, SDA, and some modules swap VCC and GND.
- The motion sensor is sold as LSM6DSVQTR, a code that ST's LSM6DSV datasheet does not list. The board treats it as an LSM6DSV, which has the same package and pins. On the first board, check that register 0x0F reads 0x70. The older LSM6DS3TR-C (C967633, register 0x0F reads 0x6A) fits the same spot, but JLCPCB only fits it with Standard assembly. If LSM6DSVQTR (C17496470) sells out, LSM6DSVETR (C41785564) is the first replacement to try: it costs more, uses the same pads, and allows Economic assembly.

## First-board checks

The top of the board has 31 test points for a meter or scope. They are bare pads with a printed name, so they add no parts to the order. The readings below are calculated from the design. **None has been measured on a real board yet.** Write down what you get on the first one.

Measure to GND unless a step says otherwise. There are five GND points. Three of them have a 1 mm hole: solder in a wire loop or a header pin and a clip will hold on to it. The GND pins on J1 and J2 also take a clip.

> **Two places are not GND.** Never put a scope's ground clip on SPK+ or SPK- (both are driven) or on BAT- (that bypasses the battery protection).

### 1. No power, no Pico, no battery

| Check | Expect |
| --- | --- |
| Resistance from VBUS, 5V, 3V3, 5V LED and VBAT to GND | Not a short. The reading may climb as capacitors charge |

### 2. USB only

Take all the jumper caps off J1 and J2, fit the Pico and plug in USB. Unplug at once if anything gets hot.

| Point | Expect |
| --- | --- |
| VBUS | 4.75 to 5.25 V |
| 5V | 0.2 to 0.5 V below VBUS |
| 3V3 | 3.2 to 3.4 V |
| 5V LED | 0.2 to 0.5 V below 5V. It must stay under 4.9 V, or 3.3 V data may be too low for the RGBW LEDs |
| IR V | Just under 3V3 |
| SDA, SCL | Same as 3V3 |
| SDA 5V, SCL 5V | Same as 5V |
| VBAT, no battery fitted | Up to about 4.2 V, and it may jump around |

### 3. Each part in turn

Fit the caps for one part, run its example, and check before moving on. The pulses need a scope or logic analyser. A meter only shows an average.

| Part | Point | Expect |
| --- | --- | --- |
| Motion sensor | SDA, SCL | 0 to 3.3 V pulses while reading. The sensor answers at 0x6A, and register 0x0F should read 0x70 |
| 5 V I2C sockets | SDA 5V, SCL 5V | The same pulses, but 0 to 5V |
| RGBW LEDs | RGB IN | Bursts of 3.3 V pulses, about 800,000 bits per second |
| RGBW LEDs | RGB 8 | The same kind of bursts going into the last LED. If RGB IN has them and this does not, one of the first seven LEDs or its soldering is at fault |
| Battery level | SDA, SCL | An I2C scan finds 0x62 when a battery is fitted. Its voltage should match a meter on VBAT to about 0.05 V |
| Microphone | MIC, by TP31 | About 1.65 V in silence. A scope shows it swing when you clap or whistle |
| Servo header | S on J12 | A 3.3 V pulse, 1 to 2 ms long, 50 times a second. Check this before plugging in a servo |
| Servo | 5V | Stays above 4.4 V while the servo moves |
| Serial socket | RX | 3.3 V at rest |
| Serial socket | TX joined to RX with a wire | Whatever the code sends on Serial1 comes back |
| Red LEDs, digits | CHAIN1, CHAIN2 | 0 to 3.3 V pulses while data shifts out. CHAIN1 leaves the red LED register, CHAIN2 leaves the left digit register |
| Sound | LRCLK | A square wave at the sample rate, such as 44.1 kHz |
| Sound | BCLK | A square wave at 32 or 64 times LRCLK |
| Sound | DIN | Changing data while a sound plays, flat for silence |
| Sound | SPK+, SPK- | Fast switching between 0 and 5V while playing. A meter reads roughly half of 5V on each |
| Infrared receiver | IR RX | 3.3 V at rest, drops to 0 V in bursts when a remote is aimed at it |
| Infrared LED (fitted) | IR TX | 0 V at rest, 3.3 V bursts at about 38 kHz when sending |
| Infrared LED (fitted) | IR K | High at rest, and pulled close to 0 V each time IR TX goes high |

### 4. Battery

Do this last. For the first try, a bench supply set to 3.7 V with a 100 mA limit is safer than a real cell. Turn SW6 off and check + and - before connecting. The ON and OFF labels were worked out from a drawing, so first check SW6 with a meter: with no USB and no battery, its middle pin should read a short to GND at ON and not at OFF.

| Step | Point | Expect |
| --- | --- | --- |
| Battery connected, switch off, no USB | BAT+ measured to BAT- | The battery's own voltage |
| | VBAT | The same, within 0.1 V. If it reads 0 V, plug USB in once to wake the protection chip (only with a real cell, because a bench supply must not be charged) |
| | BAT- | Within 0.05 V of GND |
| | SW | Near 0 V |
| Switch on, no USB. Raise a bench supply's limit to 1 A first | SW | Same as VBAT |
| | 5V | 4.5 to 4.9 V |
| | 3V3 | 3.2 to 3.4 V |
| | VBUS | Near 0 V |
| USB plugged in as well, real cell only | SW | Drops well below VBAT, because USB has taken over |
| | VBAT | Rises slowly to about 4.2 V as the cell charges, then the green light comes on |

To test the reversed-battery guard, use only the bench supply at 3.7 V with a 50 mA limit, with USB unplugged. Connect it backwards: the supply should show almost no current, and VBAT should stay near 0 V. Do not try this with a real cell.

### Where the test points connect

| Printed name | In the schematic | Signal |
| --- | --- | --- |
| VBUS | TP1 | USB 5 V from the Pico |
| 5V | TP2 | Main 5 V supply |
| 3V3 | TP3 | 3.3 V from the Pico |
| 5V LED | TP4 | RGBW LED supply, after diode D19 |
| BAT+ | TP5 | Battery plug, + pin |
| BAT- | TP6 | Battery plug, - pin |
| VBAT | TP7 | Battery after the reversed-plug guard, and the charger output |
| SW | TP8 | Battery after the switch, input to the 5 V converter |
| RGB IN | TP9 | Data into the first RGBW LED |
| RGB 8 | TP10 | Data into the eighth RGBW LED |
| BCLK | TP11 | Sound bit clock |
| LRCLK | TP12 | Sound left/right clock |
| DIN | TP13 | Sound data |
| SPK+ | TP14 | Amplifier output + |
| SPK- | TP15 | Amplifier output - |
| SDA | TP16 | I2C data, 3.3 V side |
| SCL | TP17 | I2C clock, 3.3 V side |
| SDA 5V | TP18 | I2C data, 5 V side |
| SCL 5V | TP19 | I2C clock, 5 V side |
| IR V | TP20 | Infrared receiver supply |
| IR RX | TP21 | Infrared receiver output |
| IR TX | TP22 | Infrared LED drive from the Pico |
| IR K | TP23 | Infrared LED cathode |
| CHAIN1 | TP24 | Red LED register to left digit register |
| CHAIN2 | TP25 | Left digit register to right digit register |
| MIC | TP31 | Amplified microphone signal. The microphone itself also has MIC printed beside it |
| GND | TP26 to TP30 | Ground. TP28, TP29 and TP30 have holes |

TP names are not printed on the board. To find a test point, look for its printed name.

## License

Copyright 2026 Zach English.

The hardware design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, change, make and sell it, as long as you keep the notices.
