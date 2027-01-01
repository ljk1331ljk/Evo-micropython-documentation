# EVO MicroPython: function reference for block programs

Describes commit `606062876` of `ljk1331ljk/EVO-micropython`, branch
`claude/project-thread-wcs2c8` ([PR 12](https://github.com/ljk1331ljk/EVO-micropython/pull/12), not merged yet).
No release has these functions. Nothing here has been tested on a real board.

Boards: **V2** = EvoX1EV2 (`EVOX1EV2`), **X1E** = EVO X1E (`EVOX1E`, "X1E V1"), **X1P** = EVO X1P (`EVOX1P`).

The test build on master (`2c4437a75`) does not yet have: the new board name, the V2 program menu,
pixel numbers, `light.animate`, the V2 button order, screen drawing, or V2 pair `stop`/`brake`/`hold`
without `set_robot`, `setStopBehaviour` and `resetAngle`.

## 0. EvoStudio's questions

1. **Names.** `from evo import *`. New functions are Pybricks-style snake_case (`run_angle`, `set_robot`),
   classes are CamelCase (`EvoMotorPair`). These are the names to build on. They can still change if jk
   asks after hardware tests. `Port.M1` and `M1` are both valid and equal.
2. **Old calls.** `runPower`, `runSpeed`, `runTime`, `runAngle`, `getAngle`, `resetAngle` and similar stay
   on all boards. Some do not exist on V2 (section 14).
3. **Screen and light.** `hub.screen` covers text, pixel, line, box and circle. Triangles, font size and
   flipping need `EvoOLED`. `hub.light` drives the onboard pixels only. A NeoPixel strip on another pin
   stays plain MicroPython.
4. **Mecanum** stays on X1P and X1E. It is not available on V2.
5. **Still in the library:** `pins`, HuskyLens, the PWM driver, the game controller and the triple button.
   ESP-NOW is MicroPython's own `espnow` module.

## 1. Basics (all boards)

```python
from evo import *

hub = EvoHub()
timer = StopWatch()
wait(500)                 # ms
ms = timer.time()         # also pause(), resume(), reset()
```

| Name | Values |
|---|---|
| `Port` | `M1`..`M4` (`M5`, `M6` on V2), `S1`..`S4` sensor port pins, `I2C1`..`I2C8`, `SERVO1`..`SERVO4`. On X1P use the `pins` names for GPIO: `Port.S1`..`S4` are wrong there |
| `Direction` | `CLOCKWISE`, `COUNTERCLOCKWISE` |
| `Stop` | `COAST`, `BRAKE`, `HOLD` (also plain `COAST`, `BRAKE`, `HOLD`) |
| `Button` | `LEFT`, `CENTER`, `RIGHT` |
| `Color` | `RED ORANGE YELLOW GREEN CYAN BLUE VIOLET MAGENTA WHITE GRAY BLACK BROWN NONE`, `Color(h, s, v)`, `Color.RED * 0.2` dims |
| Motor types | `EVOMotor300 EVOMotor250 EVOMotor200 EVOMotor100 EV3LargeMotor EV3MediumMotor GeekServoDCMotor ITERMK495 ITERMK330 ITERMK195 GENERICWITHENCODER GENERICWITHOUTENCODER` |

## 2. EvoMotor

`EvoMotor(port, positive_direction=Direction.CLOCKWISE, gears=None, type=None, flip=False)`

`type` defaults to `EVOMotor300` on V2 and `GENERICWITHENCODER` on X1E/X1P. The old form
`EvoMotor(port, type, flip)` works; `True` means reversed, the same as `Direction.COUNTERCLOCKWISE`.

**V2 motor types:** only `EVOMotor300` and `EVOMotor200` have speed control. With other types, only
`run`, `dc`, `stop`, `coast`, `brake`, `angle`, `reset_angle` and `speed` work, unless
`set_profile(offset, per_rpm, per_accel)` is called first. Speed moves and `hold` raise an error.

Angles are degrees, speeds deg/s, times ms. `then` is a `Stop` value.

| Method (default) | What it does | Returns |
|---|---|---|
| `run(power)` | Power mode, -4095..4095, no speed control | |
| `dc(duty)` | Power in percent, -100..100 | |
| `run_speed(speed)` | Keeps turning until the next command | |
| `run_time(speed, time, then=Stop.HOLD, wait=True)` | Runs for `time` ms | |
| `run_angle(speed, rotation_angle, then=Stop.HOLD, wait=True)` | Turns by an angle | |
| `run_target(speed, target_angle, then=Stop.HOLD, wait=True)` | Turns to an angle | |
| `run_until_stalled(speed, then=Stop.COAST, duty_limit=100)` | Runs until blocked | angle |
| `track_target(target_angle)` | Follows a changing angle | |
| `stop()` / `coast()`, `brake()`, `hold()` | Stops | |
| `angle()` / `reset_angle(angle=0)` | Reads or sets the angle | int |
| `speed(window=50)` | Measured speed | deg/s |
| `stalled()`, `done()` | State of the current command | bool |
| `limits(speed=None, acceleration=None)` | Top speed (and acceleration on V2) | current limits when empty |
| `setStopBehaviour(then)` | Default stop for `run(0)` and the old calls | |

```python
left = EvoMotor(Port.M1, Direction.COUNTERCLOCKWISE, type=EVOMotor300)
left.run_angle(400, 360)
left.run_time(400, 1500, then=Stop.BRAKE)
left.run(2000)
left.brake()
```

## 3. EvoMotorPair

`EvoMotorPair(left_motor, right_motor, wheel_diameter=None, axle_track=None, trim=0, imu=None)`

mm, mm/s, degrees; forward and clockwise are positive. `trim` is V2 only.

Without the robot's size (all boards):

| Method | What it does |
|---|---|
| `movePower(left_power, right_power)` | Power, -4095..4095 |
| `moveSpeed(left_speed, right_speed)` (`move`) | deg/s |
| `moveDegrees(left_speed, right_speed, degrees, stopBehavior=Stop.BRAKE)` (`runDegrees`) | Waits; degrees = average of the two motors |
| `moveTime(left_speed, right_speed, time_ms, slowdown_ms=200, stopBehavior=Stop.BRAKE)` | Waits |
| `stop(then=Stop.COAST)`, `coast()`, `brake()`, `hold()` | Stops |
| `setStopBehaviour(then)` (`setStopBehavior`) | Default for `moveDegrees`, `moveTime` |
| `resetAngle()` | Both motor angles to 0 |

After `set_robot(wheel_diameter, axle_track, trim=0)` (or giving the size to the constructor):

| Method | What it does |
|---|---|
| `straight(distance, then=Stop.HOLD, wait=True, reset_gyro=False)` | mm |
| `turn(angle, then=Stop.HOLD, wait=True, absolute=False, reset_gyro=False)` | Turns in place |
| `arc(radius, angle=None, distance=None, then=Stop.HOLD, wait=True, reset_gyro=False)` | Give one of `angle`, `distance`; positive radius curves right |
| `arc_distance(radius, distance, then=Stop.HOLD, wait=True, reset_gyro=False)` | |
| `drive(speed, turn_rate, reset_gyro=False)` | Keeps driving; mm/s, deg/s |
| `gyro_error()` | None, or what was wrong with the gyro in the latest move. Gyro errors do not stop moves (EvoX1EV2) |
| `distance()`, `angle()`, `state()` | `state()` is (distance, speed, angle, turn_rate) |
| `reset(distance=0, angle=0)` | |
| `done()`, `stalled()` | |
| `use_gyro(imu)`, `use_gyro(False)` | Keep the robot still when turning it on. Moves then keep one target heading, so errors do not add up; `reset_gyro=True` makes the present heading 0 |

**`settings` differs by board.**

- V2: `settings(straight_speed=None, straight_acceleration=None, turn_rate=None, turn_acceleration=None)`
  in mm/s, mm/s², deg/s, deg/s². Defaults: 330 mm/s, (400, 300) mm/s².
- X1E, X1P: `settings(straight_power=None, turn_power=None)`, 1..4095. Defaults 2000, 1500.
  `wait=False` raises an error, and `trim` must be 0.

```python
robot = EvoMotorPair(EvoMotor(Port.M1, Direction.COUNTERCLOCKWISE), EvoMotor(Port.M2), 64, 124)
robot.straight(300)
robot.turn(90)
robot.arc(150, angle=90)
robot.moveDegrees(360, 360, 720)
robot.brake()
```

X1E and X1P only, unchanged: `setStartSpeed`, `setEndSpeed`, `setAcceleration`, `getAcceleration`,
`setDeceleration`, `getDeceleration`, `setAccelerationProfile(ACCEL_NONE|ACCEL_TRAPEZOID|ACCEL_SCURVE)`,
`getAccelerationProfile`, `setSyncPID(kp, ki, kd)`, `getSyncPID`, `useIMU(on)`, `setIMUPID`, `getIMUPID`,
`setIMUPD`, `getIMUPD`, `setIMUKp`, `setIMUKi`, `setIMUKd`, `setIMUTurnPID`, `getIMUTurnPID`,
`setIMUTurnKp`, `setIMUTurnKi`, `setIMUTurnKd`, `isBusy`, `deinit`.

## 4. EvoMecanum (X1E, X1P)

`EvoMecanum(front_left, front_right, rear_left, rear_right)` with four `EvoMotor` objects. `x` is strafe,
`y` forward, `turn` rotation.

`move(x, y, turn)` = `moveSpeed` (deg/s), `movePower(x, y, turn)`,
`moveDegrees(x, y, turn, degrees, stopBehavior)` (`runDegrees`),
`moveTime(x, y, turn, time_ms, slowdown_ms=200, stopBehavior)` (`runTime`), `stop(then)`, `brake()`,
`coast()`, `hold()`, `resetAngle()`, `isBusy()`, `deinit()`, and the pair's start/end speed,
acceleration, profile, stop behaviour and `setSyncPID` setters and getters.

```python
drive = EvoMecanum(EvoMotor(M1, type=EVOMotor300), EvoMotor(M2, type=EVOMotor300),
                   EvoMotor(M3, type=EVOMotor300), EvoMotor(M4, type=EVOMotor300))
drive.moveTime(0, 300, 0, 1000)
drive.brake()
```

## 5. EvoLineTrace (X1E, X1P)

`EvoLineTrace(pair, left_color_sensor, right_color_sensor)`. Speeds are motor power. `side` and
`junction` are `LEFT`, `RIGHT` or `BOTH` (side: `LEFT` or `RIGHT`). `stop` is True or False.

`setPIDParameters(kp, ki, kd)`, `getPIDParameters()`,
`calibrateColorSensor(left_min, left_max, right_min, right_max)`, `readCalibratedReadings()`,
`doubleLineFollowDegrees(speed, degrees, stop)`,
`doubleLineFollowJunction(speed, junction, threshold, stop)`,
`singleLineFollowDegrees(side, speed, threshold, degrees, stop)`,
`singleLineFollowJunction(side, speed, threshold, junction, junction_threshold, stop)`

```python
robot = EvoMotorPair(EvoMotor(M1, type=EVOMotor300), EvoMotor(M2, type=EVOMotor300))
tracer = EvoLineTrace(robot, EvoColorSensor(Port.I2C1), EvoColorSensor(Port.I2C2))
tracer.doubleLineFollowDegrees(1500, 720, True)
```

## 6. EvoHub

| Call | Boards | Notes |
|---|---|---|
| `hub.light.on(color, number=None)`, `off(number=None)` | V2, X1E | V2 has four: 1 bottom left, 2 top left, 3 top right, 4 bottom right (silkscreen upright) |
| `hub.light.blink(color, durations)`, `animate(colors, interval)` | V2, X1E | ms; background, repeats; uses `Timer(1)` |
| `hub.speaker.beep(frequency=500, duration=100)` | all | Waits |
| `hub.buttons.pressed()` | all | Set of `Button`. V2, X1P: three; X1E: `CENTER` only |
| `hub.battery.voltage()` | all | mV |
| `hub.screen.clear()`, `print(*values, sep=" ")`, `draw_text(x, y, text)` | all with OLED | 128x64 |
| `hub.screen.draw_pixel(x, y)`, `draw_line(x1, y1, x2, y2)`, `draw_box(x1, y1, x2, y2, fill=False)`, `draw_circle(x, y, r, fill=False)` | all with OLED | |
| `hub.name()`, `hub.firmware_version()` | all | strings |

```python
hub = EvoHub()
hub.light.on(Color.GREEN)
hub.speaker.beep(1000, 200)
while Button.CENTER not in hub.buttons.pressed():
    wait(10)
hub.screen.print("Battery", hub.battery.voltage(), "mV")
hub.screen.draw_box(0, 20, 127, 40)
```

V2 and X1P start with a program menu on the OLED: left/right choose a program in `/programs`, centre runs it.

Plain pins (buttons wired to a port): `is_pressed(pin)`, `is_released(pin)`, `is_bumped(pin)`, active low.

## 7. Sensors (all boards)

`port` is `Port.I2C1`..`Port.I2C8`.

| Class | Methods |
|---|---|
| `EvoColorSensor(port)` | `color()` → Color, `hsv()` → Color, `rgb()` → (r, g, b) 0..255, `light()` 0..255, `reflection_range(black, white)`, `reflection()` 0..100, `detectable_colors(colors=None)`; also `getRawRed/Green/Blue/Clear()` |
| `EvoTOF(port)` | `distance()` mm |
| `EvoLineSensor(port)` | `read(index)` with index **0..7**, `read_all()` → 8 values |
| `EvoIMU(port)` | `heading()` degrees, clockwise, does not wrap; `reset_heading(angle=0)`; `ready()`; `tilt()` → (pitch, roll); `angular_velocity()`; `acceleration()`; `stationary()` |

```python
color = EvoColorSensor(Port.I2C1)
distance = EvoTOF(Port.I2C2)
line = EvoLineSensor(Port.I2C3)
imu = EvoIMU(Port.I2C4)
if color.color() == Color.RED and distance.distance() < 100:
    print(line.read(0), imu.heading())
```

The driver classes still work: `EvoColorSensor` (`getRed/Green/Blue/RGB/HSV`, `getRaw*`), `EvoTOF`
(`getDistance`), `EvoIMU` (`resetHeading`, `getRelativeHeading`, `getEulerX/Y/Z`), `EvoLineLeader`
(`readPosition(0..7)`, `readAll`), each imported from the module of the same name.

### Triple button module (all boards)

`from EvoTriButton import EvoTriButton`; `EvoTriButton(Port.S1)` (X1P: a `pins` GPIO).
`getButton(button)` (1 black, 2 red, 3 blue → 0/1), `getButtonPressed()` (1..3 or -1),
`waitForPress(button)`, `waitForRelease()`, `waitForBump(button)`.

### EV3 touch sensor (X1E only)

`from Ev3TouchSensor import EV3TouchSensor`; `EV3TouchSensor(Port.S1)`:
`getButton()`, `isPressed()`, `isReleased()`, `waitForPress()`, `waitForRelease()`, `waitForBump()`.
It fails on V2 and X1P.

### HuskyLens (all boards)

`from EvoHuskyLens import *`; `EvoHuskyLens(Port.I2C1)`: `setAlgorithm(ALGORITHM_...)`,
`requestBlocks()`, `requestByID(id)`, `requestBlocksByID(id)`, `requestArrows()`, `getBlocks()`,
`getArrows()`, `getFirstBlock()` (dict: `xCenter`, `yCenter`, `width`, `height`, `ID`), `countLearnedIDs()`.

## 8. Servos

`EvoServo(port)`: `angle(a)` moves, `angle()` returns the last angle set. Or `from EvoServo import *` and
`EvoServo(port, type)` with `SG90, GEEK_SERVO_360_GREY, GEEK_SERVO_360_ORANGE, GEEK_SERVO_CONTINUOUS, DEFAULT`:
`write(value)`, `setPulse(min_us, max_us)`, `setRange(min, max)`, `getPulse()`, `getRange()`, `deinit()`.

Ports: V2 `SERVO1`..`SERVO4`, `GPIO1`..`GPIO4`; X1E `SERVO1`..`SERVO8`, `GPIO1`..`GPIO8`;
X1P `SERVO1`..`SERVO4`, `GPIO1A`, `GPIO1B`, `GPIO2A`, `GPIO2B` (all from `pins`).

```python
arm = EvoServo(Port.SERVO1)
arm.angle(90)
```

External PCA9685: `from EvoPWMDriver import *`; `EvoPWMDriver(Port.I2C1)`: `begin()`,
`setChannelPulseRange(ch, min_us, max_us)`, `getChannelPulseRange(ch)`,
`setChannelAngleRange(ch, min, max)`, `getChannelAngleRange(ch)`, `setPulse(ch, us)`, `getPulse(ch)`,
`setAngle(ch, angle)`. Channels are 0..15.

## 9. Game controller (all boards)

`from EvoGameController import *`; `EvoGameController()`: `begin()`, `update()`, `calibrate()`,
`isConnected()`, `getLX() getLY() getRX() getRY() getLT() getRT()`,
`isPressed(BTN_A|BTN_B|BTN_X|BTN_Y|BTN_L1|BTN_R1|BTN_L2|BTN_R2|BTN_SELECT|BTN_START|BTN_UP|BTN_RIGHT|BTN_DOWN|BTN_LEFT)`.

## 10. OLED driver (all boards)

`from EvoOLED import *`, `from pins import *`; `EvoOLED(I2CA, Port.I2C8)` (two arguments are needed):
`begin()`, `clearDisplay()`, `show()`, `setFlipOrientation(flip)`, `setFontSize(size)`,
`writeLineToDisplay(value, line, clear, draw)`, `writeToDisplay(value, x, y, clear, draw)`,
`drawPixel`, `drawLine(x0, y0, x1, y1, ...)`, `drawRect(x, y, w, h, fill, clear, draw)`,
`drawCircle(x, y, r, fill, clear, draw)`, `drawTriangle(x0, y0, x1, y1, x2, y2, clear, draw)`.

## 11. System (all boards)

`log(...)`, `get_name()`, `set_name(name, reset=True)`, `get_firmware_version()`, `get_controller_type()`,
`get_bluetooth_enabled()`, `set_bluetooth_enabled(on, reset)`, `get_config()`,
`from EvoBattery import EvoBattery` then `EvoBattery().getBatteryVoltage()` (volts).

## 12. V2 motor controller firmware

```python
from evo import firmware
firmware.check()
firmware.update(wheels_off_ground=True)
```

Not a block for programs. Tools use `firmware.tool("check")` and
`firmware.tool("update", wheels_off_ground=True)`.

## 13. Changed meanings

- `straight(power, degrees, stop)` and `turn(power, angle, stop)` of the old `EvoMotorPair` are gone.
  They are now `straight(mm)` and `turn(degrees)` and need `set_robot`.
- Run times: `runTime(speed, seconds)` is in **seconds**; `run_time(speed, ms)` and
  `moveTime(..., time_ms)` are in **ms**.

## 14. Old names that fail on V2

Motor: `clearStall`, `setStallTimeout`, `getStallTimeout`, `setCountsPerRotation`, `flipEncoderDirection`,
`updateSpeed`, `getSpeedCPS`, `getPower`, `setSpeedPID`, `setSpeedLimits`, `resetSpeedControl`,
`enableAllMotors`, `disableAllMotors`, `enableAll`, `disableAll`.

Pair: every name in the "X1E and X1P only" list in section 3. Also `EvoMecanum` and `EvoLineTrace`.

## 15. Verdict on EvoStudio's current blocks

| Block group | Verdict |
|---|---|
| Imports | Keep `from evo import *`. `from pins import *` only for GPIO names |
| Battery `getBatteryVoltage` | Change to `hub.battery.voltage()` (mV) |
| Tone by PWM | Change to `hub.speaker.beep(freq, ms)` |
| `evo_btn_check` | Board buttons: `hub.buttons.pressed()`. Wired pins: `is_pressed`, `is_bumped`; the helper can go |
| `EvoMotor(port, type, bool)` | Change to `EvoMotor(port, Direction.X, type=T)`; `True` = `COUNTERCLOCKWISE`. Add `EVOMotor200`, M5/M6 for V2; on V2 limit speed blocks to 300 and 200 |
| `run(speed)` | Keep (it is power, -4095..4095) |
| `runTime` | Change to `run_time(speed, ms)` |
| `runAngle` | Change to `run_angle(speed, deg)` |
| `brake`, `coast`, `hold` | Keep |
| `setStopBehaviour` | Keep, or use `then=` |
| `getAngle`, `resetPosition` | Change to `angle()`, `reset_angle(0)` |
| `flipEncoderDirection` | Remove |
| Pair constructor, `movePower`, `moveDegrees`, `moveTime`, `brake/coast/hold`, `setStopBehavior`, `resetAngle` | Keep |
| Pair start/end speed, acceleration, profile, sync PID | Hide on V2 (not there). X1E/X1P: keep. V2 uses `settings()` |
| Mecanum | Keep on X1E/X1P, hidden on V2 |
| `EvoServo` | Keep (`angle()` for angle only). Limit ports per board |
| `EvoPWMDriver` | Keep |
| Color, TOF, IMU, line leader | Change to `EvoColorSensor`, `EvoTOF`, `EvoIMU`, `EvoLineSensor`; keep raw and Euler blocks on the drivers. Line positions are 0..7: check the generated code subtracts 1 from 1..8 |
| `EvoTriButton` | Keep |
| `EV3TouchSensor` | Keep on X1E, hide elsewhere |
| HuskyLens | Keep |
| OLED | Change to `hub.screen` for text and shapes; keep triangle, font size and flip on `EvoOLED` |
| Game controller | Keep |

**Boards generate the same Python, but these differ:** pair `settings`, motor types with speed control,
M5/M6, servo and GPIO ports, pixels, buttons, mecanum, line trace, ramp setters.

**Functions with no block yet:** `dc`, `run_speed`, `run_target`, `run_until_stalled`, `track_target`, motor
`stop`/`speed`/`stalled`/`done`/`limits`/`reset_angle(a)`; pair `set_robot`, `settings`, `straight`, `turn`,
`arc`, `drive`, `distance`, `angle`, `state`, `reset`, `done`, `stalled`, `use_gyro`, `moveSpeed`;
all of `EvoHub`; `StopWatch`, `wait`; sensor wrappers; `EvoLineTrace`; system calls.

**Plain MicroPython, not Evo library calls** (the library does not decide these): NeoPixel on any pin,
`Pin`, `ADC`, `PWM`, interrupts, `espnow`, `time`, print, raw line, comment, map, constrain.
Avoid `Timer(1)` (light), `Timer(2)` (gyro) and `Timer(3)` (X1E/X1P motors).
On V2 only `GPIO1`..`GPIO4` exist; X1P has no `GPIO1`..`GPIO8`.
