# Music-Box Paper-Strip Plotter

## Machine

XY plotter with hole punch for 70 mm paper strips for mechanical music boxes.

- Controller: Creality Melzi v1.1.4 (ATmega1284P).
- The stock CR-10 LCD and SD slot provide standalone job selection.
- Servo 0 lifts a pen for writing infos on the paper strip.
- Servo 1 actuates the 2mm punch pin.
- X and Y are the physical motion axes using steppers. E is enabled only for runout support; no E motor or heater is used.
- X motor features endstop input for homing. Set the paper origin with `G92 Y0`.
- Two active-low buttons jog X in forward or backward direction for manual paper loading. They use the Y-STOP and Z-STOP inputs and are disabled during SD jobs.
- The active-low freeze switch holds step pulses while pressed and resumes motion on release; it does not pause SD command processing or queued servo commands.
- The active-low paper-out sensor pauses an SD job with `M25`; resume from the LCD after reloading the paper.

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
| X positive jog button | 19 | Y-STOP | Repurposed; Y homing disabled |
| X negative jog button | 20 | Z-STOP | Repurposed; Z homing disabled |
| Freeze / unfreeze switch | 24 | Hotend thermistor input | Temperature sensing disabled |
| Paper-out sensor | 25 | Bed thermistor input | Temperature sensing disabled |
| Servo 0, pen lift | 27 | EXP1 pin 1 | Beeper signal; buzzer unavailable |
| Servo 1, punch | 29 | AUX1 pin 5 | PA2; not a stock LCD connection |
| LCD encoder click | 16 | EXP1 pin 2 | |
| LCD encoder A | 11 | EXP1 pin 3 | |
| LCD encoder B | 10 | EXP1 pin 5 | |
| LCD serial clock | 30 | EXP1 pin 6 | |
| LCD chip select | 28 | EXP1 pin 7 | |
| LCD data | 17 | EXP1 pin 8 | |
| LCD SD chip select | 31 | LCD SD slot | Occupied while using SD |

## Controls and G-code

- Select and start SD jobs with the LCD encoder.
- Jog buttons issue repeated 5 mm X moves at `F1200`; they are disabled during
   SD jobs. The Y/Z endstop sockets are repurposed, so Y/Z homing is disabled.
- Servo commands: `M280 P0 S<angle>` for the pen and `M280 P1 S<angle>` for
   the punch. Synchronize queued motion with `M400`; allow the configured
   300 ms servo travel time where needed.
- Freeze input (pin 24, active-low) holds step pulses and resumes motion on
   release. It does not pause SD command processing or servo commands.
- Paper-out (pin 25, active-low) runs `M25` to pause an SD job. Resume from the
   LCD after restoring the paper. Adjust `FIL_RUNOUT_STATE` for sensor polarity.
- Start jobs with `G28 X` and `G92 Y0`. Do not issue unqualified `G28`, Z moves,
   or E moves.

## Steps/mm Calibration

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
- Servo 0 uses the EXP1 beeper signal; servo 1 uses pin 29, not a stock servo
  header. Power servos from a separate regulated 5 V supply with shared ground.

## Build

From the repository root:

```powershell
platformio run -e melzi
```