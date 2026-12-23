# How the code works

This repo holds the code for the full "Line Follower Robot Coding Tutorial" YouTube series. Each `Part-XX Files` folder is one episode, and the series builds up the same 8-sensor PID line follower one feature at a time — so the later parts are supersets of the earlier ones. (This repo and the separate `Part-07-Files` / `Part-08-Files` / `Part-09-Files` / `Part-10-Files` repos contain the identical code for those parts — they're mirrored there too.)

## Hardware (all parts)
8 IR sensors are read through a 74HC4067 multiplexer (one analog pin + 4 digital "select" pins instead of 8 separate analog pins), feeding an Arduino that drives two motors through an L298/TB6612-style driver and shows status on an SSD1306 OLED.

| Role | Pin |
|---|---|
| Motor direction (right fwd/back, left fwd/back) | 6 / 4, 3 / 2 |
| Motor speed (PWM) | 9 (right), 5 (left) |
| Multiplexer select (S0–S3) | 8, 10, 11, 12 |
| Multiplexer shared analog pin | A7 |
| Menu buttons (Up / Select / Down) | 7 / A2 / A3 |

## How the series builds up
- **Part-01** — just the circuit diagram, no code yet (wiring the sensors, motor driver and OLED together).
- **Part-02** (`8IR_sensor_reading`) — reads the 8 sensors through the multiplexer and prints raw values, to confirm wiring.
- **Part-03** (`8IR_MUX_Motor`) — adds the motor driver functions (`motor()`), so you can test moving the robot.
- **Part-04** (`8IR_MUX_PID_Algorithm`) — introduces the PID line-following algorithm itself.
- **Part-05** (`8IR_MUX_PID_Turns`) — adds dedicated sharp-turn handling (`turnLeft`/`turnRight`) for intersections the plain PID loop can't steer through smoothly.
- **Part-06 onward** (`8IR_MUX_PID_Part-06` … `Part-10`) — the code is split into separate files (`read_sensor.ino`, `PID_Controller.ino`, `motor.ino`, `Turns.ino`) and, from Part-08/09/10, gains an OLED **menu system**, on-robot **sensor calibration** stored in EEPROM, and (`Part-10`/`Part-11`) a dedicated `function_button.ino` for debounced button handling.
- **Part-11** (`8IR_sensor_reading` test sketches / `tcrt-test`) — focused specifically on testing the TCRT5000 IR sensors used in the 8‑Channel IR Sensor Array build.

The explanation below walks through the most complete version, **Part-10**, since every earlier part is a subset of it.

## Reading the sensors — `read_black_line()` (in `read_sensor.ino`)
For each of the 8 sensors: `selectChannel(i)` sets the 4 MUX select pins to the binary form of `i`, which routes that one sensor through to the shared analog pin; `analogRead(SIG_PIN)` gets its raw value; comparing it to a per-sensor `Reference_ADC[i]` (set during calibration) turns it into `sensorDigital[i]` = 1 (line) or 0 (no line) — the `inverseON` flag flips this if your line is a lighter color than the background. `sensorWight` is a weighted sum (`WeightValue` = 10..80 across the 8 sensors, left to right) used to find where the line is, and `sumOnSensor` counts how many sensors currently see it.

## The PID loop — `PID_Controller()`
- `line_position = sensorWight / sumOnSensor` — a weighted average giving one number for how far left/right the line currently is.
- `error = center_position (45) - line_position`.
- `derivative = error - previous_error`.
- Each motor's speed is `base_speed ± (error*kp + derivative*kd)` — `kp` corrects proportionally to how far off-center the robot is, `kd` dampens how fast that's changing so it doesn't overshoot.

## Sharp turns — `Turns.ino`
`turnRight(L, R)` / `turnLeft(L, R)` spin one motor forward and the other backward in a tight loop, re-reading the sensors continuously, until a specific sensor (index 3 or 4, just off-center) detects the line again — this is how the robot handles 90°-ish junctions that a smooth PID correction alone can't make. `distance()`/`distance_calibration()` drive the motors for a timed duration, used to cover a measured straight distance (e.g. to clear an obstacle) based on a one-time timing calibration (`test_time` ms ≈ `measured_distance` cm).

## Calibration — `SensorCalibration.ino`
Same idea as the Carrier Board repos: the robot spins through 4 alternating sweeps while recording each sensor's highest/lowest seen ADC value, the midpoint becomes `Reference_ADC[i]`, and all three arrays are written to EEPROM (so `LoadCalibration()` can restore them after a power cycle without recalibrating every time).

## The OLED menu — `menu.ino`
Up/Down cycle between 5 items (`Line Follow`, `Calibration`, `Analog Value`, `Digital Value`, `Motor Test`); Select launches the highlighted one. `function_button.ino`'s `button()` helper debounces a press so one physical press only fires the action once, and lights the LED if held long.

## Getting your own robot running
1. Build up through the parts in order if you want to follow the tutorial, or jump straight to Part-10's code for the finished robot.
2. Run **Calibration** from the menu on your own track/lighting before using **Line Follow** — the stored thresholds are specific to your floor.
3. Tune `base_speed`, `kp`, `kd` near the top of the main `.ino` file to adjust how aggressively it corrects.

Needs the `U8glib` library (SSD1306 OLED) installed in the Arduino IDE.
