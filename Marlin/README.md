# Music-Box Paper-Strip Plotter

## Machine

XY plotter with hole punch for 70 mm paper strips for mechanical music boxes.

- Controller: Creality Melzi v1.1.4 (ATmega1284P).
- The stock CR-10 LCD and SD slot provide standalone job selection.
- X spans the strip width and selects the note/pitch track. Y runs along the
  strip and sets each note's position in the sequence.
- Servo 0 (EXT-A2 / PA2, Marlin pin 29) actuates the punch/cut tool.
- Servo 1 (EXP1 pin 1, Marlin pin 27) selects between the two plotting pens.
   This pin is shared with the LCD beeper; keep LCD sound disabled.
- The Y feed speed determines playback timing along the strip.
- The interface includes an LCD/SD reader, two paper-feed buttons, a freeze
  switch, and a paper-out sensor.

## Pin Mapping

Pin numbers are Marlin's ATmega1284P digital pins.

| Function | MCU pin | Connector | Notes |
| --- | ---: | --- | --- |
| X step | 15 | X driver socket | |
| X direction | 21 | X driver socket | |
| Y step | 22 | Y driver socket | |
| Y direction | 23 | Y driver socket | |
| X/Y enable | 14 | X/Y driver sockets | Shared enable signal |
| X minimum limit | 18 | X-STOP | Only axis limit switch |
| Y positive paper-feed button | 19 | Y-STOP | Repurposed; Y homing disabled |
| Y negative paper-feed button | 20 | Z-STOP | Repurposed; Z homing disabled |
| Freeze / unfreeze switch | 24 | Hotend thermistor input | Temperature sensing disabled |
| Paper-out sensor | 25 | Bed thermistor input | Temperature sensing disabled |
| Servo 0, punch/cut | 29 | EXT-A2 | PA2; Marlin digital pin 29 |
| Servo 1, pen selector | 27 | EXP1 pin 1 | Shared with LCD beeper; keep sound disabled |
| LCD encoder click | 16 | EXP1 pin 2 | |
| LCD encoder A | 11 | EXP1 pin 3 | |
| LCD encoder B | 10 | EXP1 pin 5 | |
| LCD serial clock | 30 | EXP1 pin 6 | |
| LCD chip select | 28 | EXP1 pin 7 | |
| LCD data | 17 | EXP1 pin 8 | |
| LCD SD chip select | 31 | LCD SD slot | Occupied while using SD |

## Controls and G-code

- Select and start SD jobs with the LCD encoder.
- Jog buttons issue repeated 5 mm Y moves at `F1200` to feed or reverse the
   strip. They are disabled during SD jobs.
- Servo commands: `M280 P0 S<angle>` sets the punch/cut tool and
   `M280 P1 S<angle>` selects a pen. The G-code must issue the required angle
   before each operation; Marlin does not select tools automatically from Y
   direction. Synchronize queued motion with `M400`; allow 300 ms for each
   servo to move.
- Freeze input (pin 24, active-low) holds step pulses and resumes motion on
   release. It does not pause SD command processing or servo commands.
- Paper-out (pin 25, active-low) runs `M25` to pause an SD job. Resume from the
   LCD after restoring the paper. Adjust `FIL_RUNOUT_STATE` for sensor polarity.
- G-code coordinates are X = note track and Y = position along the strip. Do
   not issue Z or E moves.

## Setup and Calibration

- X homes against the X endstop. Y has no endstop, so home X with `G28 X` and
   set the paper's starting position with `G92 Y0` for each strip. Do not issue
   an unqualified `G28`; Y/Z endstop sockets are assigned to the buttons.
- `INVERT_Y_DIR` is currently `true`. With the paper secured, command a short,
   slow Y+ move and verify it feeds toward the punch. Change the setting if it
   moves the strip the wrong way.
- `X_BED_SIZE` is 80 mm and X min/max software endstops remain enabled. Y min
   and max software endstops are disabled independently. `Y_BED_SIZE` is
   10,000 mm (10 m) nominal geometry, not an enforced Y travel limit. Y travel
   is unbounded by firmware software endstops, so use the machine's physical
   limits. Y has no endstop; its position starts from the manually set `Y0`.

`DEFAULT_AXIS_STEPS_PER_UNIT` in `Marlin/Configuration.h` sets X, Y, Z, E0
steps/mm. Current values are `{ 80, 80, 400, 500 }`; calibrate X and Y before
production use.

1. Secure the paper and clear the tools. Home X (`G28 X`) and set the paper
   origin (`G92 Y0`).
2. At a slow feedrate, command a short move, e.g. `G91`, `G1 X10 F300`, `G90`.
   Measure actual travel.
3. Calculate `new = current * commanded / measured`. Set with `M92 X...` or
   `M92 Y...`, then repeat the measurement.
4. Save with `M500`. Use `M503` to report and `M501` to reload EEPROM settings.
   To initialize EEPROM from firmware defaults, run `M502` then `M500` once;
   this resets all saved Marlin settings.

## Wiring and Safety

- Jog buttons and freeze switch connect their signal pin to ground; all are
   active-low.
- Connect the paper out sensor to pin 25.
- Pins 24/25 are thermistor inputs repurposed as digital inputs; both
  temperature sensors are disabled.
- Power both servos from a separate regulated 5 V supply with shared ground.
- Servo 1 shares EXP1 pin 1 with the LCD beeper. Keep LCD sound disabled; if
   EEPROM has sound enabled, mute it in the LCD menu and save with `M500`.

## Build

From the repository root:

```powershell
platformio run -e melzi
```