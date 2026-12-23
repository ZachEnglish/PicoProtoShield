# PicoProtoShield

A 100 x 100 mm teaching board for an introductory computer science and electronics class. A Raspberry Pi Pico 2 plugs into the middle, and the board surrounds it with things to read and things to control: buttons, knobs, lights, a display, motion, temperature, infrared and sound.

It replaces the Arduino Nano based [NanoProtoShield](https://github.com/ZachEnglish/NanoProtoShieldHW) and keeps the same footprint. The surface-mount parts were chosen from JLCPCB stock so that they can be assembled at the factory.

![Top of the board](PicoProtoShield-top.png)

> **Status: Rev 1.2, not built.** No board has been ordered or tested yet. See [Check before ordering](#check-before-ordering).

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
| Knobs | 3 potentiometers | Knob 3 shares its pin with the light sensor |
| Light sensor | ALS-PT19 | More light gives a higher reading |
| Red LEDs | 8, on a shift register | 1 = on |
| Two-digit display | Common anode, on two shift registers | 0 = segment on |
| RGBW LEDs | 8 x SKC6812RGBW | One data pin |
| Motion sensor | LSM6DSV (LSM6DSVQTR) | Accelerometer and gyroscope, I2C address 0x6A |
| Temperature | DS18B20 | One data pin |
| Infrared | TSOP38238 receiver, IR333C-A LED | Both face the top edge of the board. The LED bends over the edge so it can be aimed |
| Sound | MAX98357A amplifier and speaker | Digital audio (I2S), so it can play music |
| I2C sockets | 2 at 3.3 V, 2 at 5 V | Plus a socket for a small OLED screen |
| Battery | Optional single lithium cell | Charges from USB |

## Pin map

| Pico pin | Default use | | Pico pin | Default use |
| --- | --- | --- | --- | --- |
| GP0 | free | | GP13 | Encoder push |
| GP1 | free | | GP14 | Infrared receive |
| GP2 | Encoder A | | GP15 | Infrared send |
| GP3 | Encoder B | | GP16 | free |
| GP4 | I2C SDA | | GP17 | Shift register latch |
| GP5 | I2C SCL | | GP18 | Shift register clock |
| GP6 | Button up | | GP19 | Shift register data |
| GP7 | Button down | | GP20 | Temperature |
| GP8 | Button left | | GP21 | Motion interrupt |
| GP9 | Button right | | GP22 | RGBW LEDs |
| GP10 | Sound bit clock | | GP26 | Knob 1 |
| GP11 | Sound left/right clock | | GP27 | Knob 2 |
| GP12 | Sound data | | GP28 | Knob 3 or light sensor |

### Other jumpers

| Jumper | What it does |
| --- | --- |
| JP1 | Connects GP28 to knob 3 (POT3 side) or the light sensor (LIGHT side) |
| JP2 | Remove to silence the speaker |
| J9 | Fit a cap to blank the red LEDs, the left digit or the right digit |

## Software

The Arduino library and examples are in [PicoProtoShieldLibrary](https://github.com/ZachEnglish/PicoProtoShieldLibrary).

## Power

- **USB:** plug into the Pico. This is the normal way to run the board.
- **External supply (J7):** 5.5 V maximum. Watch the + and - marks.
- **Battery (J11):** optional, see below.

Keep everything on the 3.3 V supply under 300 mA in total.

### Using a battery

Use one 3.7 V lithium cell of **500 mAh or more** with a 2-pin JST-PH plug.

**Check + and - against the marks on the board first.** Battery makers do not agree on which wire goes where. The circuit is designed to block a reversed battery, but that has not been tested on a real board.

- The battery charges at about 0.28 A whenever USB is connected, with the switch on or off. Red means charging and green means full.
- With USB connected and no battery fitted, the green light stays on and the red one flickers. This is expected.
- The switch only affects the battery. USB always runs the board, and takes over from the battery when it is connected.
- A newly connected battery may need USB once before it will run the board.
- The Pico may restart when USB is unplugged.
- Code cannot read the battery level.
- Charging with the RGBW LEDs at full brightness could draw more than 500 mA from USB.

## Files

| File | Contents |
| --- | --- |
| `PicoProtoShield.kicad_pro` | The KiCad project. Open this one, in KiCad 10 |
| `PicoProtoShield-schematic.pdf` | The schematic, for reading without KiCad |
| `*.kicad_sch`, `PicoProtoShield.kicad_pcb` | Schematic sheets and board layout |
| `PicoProtoShield.kicad_sym`, `PicoProtoShield.pretty/` | Symbols and footprints made for this board |
| `PicoProtoShield-top.png`, `PicoProtoShield-bottom.png` | Pictures of the board |
| `PicoProtoShield.dsn`, `PicoProtoShield.ses` | Autorouter input and result from Rev 1.1, for reference. The board was finished by hand afterwards, so do not import the `.ses` again |
| `fab/` | Files for ordering |

## Ordering from JLCPCB

1. Upload `fab/PicoProtoShield-gerbers.zip`. The board has 2 layers and measures 100 x 100 mm.
2. Turn on assembly for the top side and choose **Economic** assembly, which covers 2 to 50 boards. Every part in the files was listed for it on 2026-12-23. If the quote insists on Standard, check the motion sensor (U1) first.
3. Upload `fab/bom.csv` and `fab/placement.csv`. They cover the surface-mount parts and the through-hole parts that JLCPCB solders by hand: headers, sockets, knobs, encoder, speaker, infrared receiver and battery connector.
4. Check the position and rotation of every part in the preview. `A1A` and `A1B` are the two 20-pin sockets for the Pico 2.

### Parts to fit yourself

Two parts are left out of the assembly files on purpose. They are listed in [`fab/hand-fit.csv`](fab/hand-fit.csv).

- **Infrared LED (D17):** its legs bend over the board edge, so it must not be soldered flat against the board. The short leg goes in the hole marked K.
- **Battery switch (SW6):** fit it with the lever pointing out over the left edge. The ON and OFF labels are worked out from the drawing, so check them with a meter first.

You also need a Raspberry Pi Pico 2 with header pins, jumper caps, a knob for the encoder's 6 mm flatted shaft and, if you want them, an OLED module and a battery. These plug in.

### Check before ordering

- The OLED sockets are in the same place relative to each other as on the old NanoProtoShield, with the same pin order, so the same module fits. Check the labels on any other module: J8 reads GND, VCC, SCL, SDA, and some modules swap VCC and GND.
- The motion sensor is sold as LSM6DSVQTR, a code that ST's LSM6DSV datasheet does not list. The board treats it as an LSM6DSV, which has the same package and pins. On the first board, check that register 0x0F reads 0x70. The older LSM6DS3TR-C (C967633, register 0x0F reads 0x6A) fits the same spot, but JLCPCB only fits it with Standard assembly. If LSM6DSVQTR (C17496470) sells out, LSM6DSVETR (C41785564) is the first replacement to try: it costs more, uses the same pads, and allows Economic assembly.

## License

Copyright 2026 Zach English.

The hardware design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, change, make and sell it, as long as you keep the notices.
