# ESP32 LED controller

A small perfboard controller that drives a 0.5 m WS2812B strip (72 LEDs) in an aluminium channel. An ESP32-C3 SuperMini runs [WLED](https://kno.wled.ge/), which Home Assistant picks up through its WLED integration, and an INMP441 I²S mic on the same board makes the effects react to sound. Each bar runs off its own 5 V USB charger: the strip takes its power straight from the USB-C breakout, whereas the C3 and the level shifter are fed through a Schottky diode. The same board is built ten times, one per light bar.

![LED controller schematic](schematic.svg)

The schematic is drawn in circuitikz ([source](schematic.tex)).

<video src="led-bar.mp4" poster="led-bar.jpg" controls muted playsinline loop width="300"></video>

[Video: first power-up of the prototype board](led-bar.mp4)

## Design notes

- **R1 330 Ω in series with the data line, C1 1000 µF across the strip supply.** The first version of this circuit (in a floor lamp) had neither, and its first LED died after about an hour. Since every LED passes data on to the next, the rest of the strip froze on its last frame.
- **74AHCT125 to shift data from 3.3 V to 5 V.** A WS2812B wants at least 3.5 V for a logic high, so 3.3 V straight from the C3 usually works but is marginal. It has to be AHCT or HCT; a plain HC part powered from 5 V doesn't see 3.3 V as a reliable high either.
- **R2 10 kΩ pull-down on GPIO1** so the strip doesn't flash while the C3 boots.
- **D1 only feeds the logic.** Strip current never passes through the C3 or the diode, and a laptop can be plugged into the C3 without back-feeding the strip.
- **WLED's current limit is set to 1500 mA.** At full white 72 LEDs could draw about 4 A, and the C3 adds up to 350 mA on a 2.1 A charger.
- **Count the LEDs; don't trust the listing.** The floor lamp was sold as 75 LEDs and had 50. Setting a few segments of 10 in different colours and counting the blocks sorts it out quickly.
