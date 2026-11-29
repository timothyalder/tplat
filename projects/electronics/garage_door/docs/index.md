# Garage Door Controller

An ESP32-C3 node that lets Home Assistant open and close a B&D SDO-3V1 roller-door opener and report where the door
is. The opener's remotes use Tri-Tran rolling codes, so sniffing a 433 MHz press and replaying it was a dead end — a
Flipper Zero listening at 433.92 MHz decoded no packets from a press. Instead, a relay is wired in parallel with the
existing wall button across the opener's GND and OSC terminals, so the node simply presses the button. Two reed
switches on the guide track act as closed and open endstops, and ESPHome's feedback cover estimates position from the
run time in between.

![Garage door controller schematic](schematic.svg)

The schematic is drawn in circuitikz
([source](https://github.com/timothyalder/tplat/blob/main/projects/electronics/garage_door/docs/schematic.tex)). The
node is powered from a 5 V USB charger; the opener's own accessory output is 34.4 V, which is too high to use without
a different converter.

![Controller board and relay module in their case, mounted on the opener](garage-door-controller.jpg)

![Reed switch and magnet being lined up on the guide track](garage-door-reed.jpg)

## Design decisions

- **The relay can't fire on boot.** GPIO7 floats until the firmware starts, and a floating input on a high-level relay
  module can click it. R1 (10 kΩ) holds IN low through a reboot, power cut or OTA update, and the firmware sets
  `restore_mode: ALWAYS_OFF`.
- **A press is a 500 ms pulse.** The relay switch turns itself off after 500 ms, so a dropped connection can never
  leave the button held down.
- **Stop only presses mid-travel.** OSC cycles open → stop → close, so a "stop" sent while the door is resting would
  start it moving. The firmware only presses for a stop when neither reed is closed.
- **Reed inputs are protected.** About 10 m of cable beside a motor is an antenna, so each reed gets a 4.7 kΩ pull-up
  (0.7 mA through the contact, enough to keep it clean), a 1 kΩ series resistor and 100 nF to GND at the pin, plus a
  100 ms debounce in firmware.
- **Relay contacts are isolated.** COM and NO are a dry contact, so the opener's GND is never tied to the ESP32's GND.
- **No safety beams, so Home Assistant is conservative.** The motor's force sensing is the only obstruction
  protection. The automations are designed so that every close from Home Assistant sends a notification, nothing
  closes the door automatically when nobody is home, and the dashboard asks for confirmation before it presses.
  Fitting B&D photo-electric beams on the PE terminals is the fix that would make automatic closing safe.
