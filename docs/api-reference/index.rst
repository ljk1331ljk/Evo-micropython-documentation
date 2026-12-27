.. currentmodule:: evo

Evo API reference
=================

The ``EVOX1P``, ``EVOX1E`` and ``EVOX1EV2`` firmware builds
are ESP32-S3 MicroPython builds with these Evo-specific layers:

* the ``evo`` package, with Pybricks-style names;
* the native C module ``_evo`` underneath it, from ``ports/esp32/usermod``; and
* frozen Python drivers plus the board-specific frozen ``pins`` module.

.. code-block:: python

   from evo import *

The names follow Pybricks with two differences: ``EvoMotorPair`` takes the place
of ``DriveBase``, and ``run()`` is power mode while ``run_speed()`` is the
speed-controlled version.

.. toctree::
   :maxdepth: 1

   EvoMotor
   EvoMotorPair
   EvoHub
   multitasking
   programs
   libraries
   virtual_controller
   EvoSensors
   parameters
   motor_controller

On the EvoX1EV2 the motors run on an RP2354B motor controller and need
its firmware 1.3 or newer. See :doc:`motor_controller` to check and install it.

The ``evo`` package: system functions and constants
---------------------------------------------------

System functions
~~~~~~~~~~~~~~~~

.. function:: evo_init(start_ble=True, console=True, max_chunk=160, debug=False)

   Initialise Evo runtime services. When ``start_ble`` is true the firmware
   imports the frozen BLE/download manager and starts it using the configured
   BLE name. ``console`` enables BLE console forwarding, ``max_chunk`` controls
   BLE transfer chunking where supported, and ``debug`` enables debug output.

.. function:: log(*args, sep=" ", end="\\n", stream="stdout")

   Print a message to the serial console and forward the same text to the BLE
   console if it is running.

.. function:: get_name()
              get_ble_name()
              get_wifi_name()
              get_controller_type()
              get_config()

   Read the saved Evo configuration. ``get_config()`` returns a dictionary
   containing ``name``, ``ble_name``, ``wifi_name`` and ``controller_type``.

.. function:: set_name(name, reset=True)
              set_ble_name(name, reset=True)
              set_wifi_name(name, reset=True)
              set_controller_type(controller_type, reset=False)

   Update saved configuration and return ``True`` on success. Names may contain
   letters, numbers, ``_`` and ``-``. The name setters reset the board by
   default after writing the configuration.

Constants
~~~~~~~~~

Motor ports:

.. data:: M1
          M2
          M3
          M4
          M5
          M6

``M5`` and ``M6`` exist on the EvoX1EV2 only.

Motor type constants:

.. data:: GENERICWITHENCODER
          GENERICWITHOUTENCODER
          EV3LargeMotor
          EV3MediumMotor
          GeekServoDCMotor
          ITERMK495
          ITERMK330
          ITERMK195
          EVOMotor300
          EVOMotor250
          EVOMotor200
          EVOMotor100

Stop behaviour constants:

.. data:: COAST
          BRAKE
          HOLD

Acceleration profile constants:

.. data:: ACCEL_NONE
          ACCEL_TRAPEZOID
          ACCEL_SCURVE

Motor classes
~~~~~~~~~~~~~

See :doc:`EvoMotor` and :doc:`EvoMotorPair`. On the EvoX1EV2, ``EvoLineTrace``
and ``EvoMecanum`` are separate :doc:`libraries <libraries>`.

.. class:: EvoMecanum(frontLeft, frontRight, rearLeft, rearRight)

   Native synchronized four-motor mecanum drive object. All arguments are
   :class:`EvoMotor` instances.

   .. method:: setStartSpeed(speed)
               setEndSpeed(speed)
               setAcceleration(acceleration)
               getAcceleration()
               setDeceleration(deceleration)
               getDeceleration()
               setAccelerationProfile(profile)
               getAccelerationProfile()
               setStopBehavior(behaviour)
               setStopBehaviour(behaviour)
               setSyncPID(kp, ki, kd)
               getSyncPID()

      Configure ramping, stop behaviour and wheel synchronization.

   .. method:: move(x_dps, y_dps, turn_dps)
               moveSpeed(x_dps, y_dps, turn_dps)
               movePower(x_power, y_power, turn_power)

      Start continuous mecanum motion. ``x`` is strafe, ``y`` is forward/back,
      and ``turn`` is rotation. ``move()`` is a speed-control alias for
      ``moveSpeed()``.

   .. method:: moveDegrees(x_dps, y_dps, turn_dps, degrees, stopBehavior=None)
               runDegrees(x_dps, y_dps, turn_dps, degrees, stopBehavior=None)

      Run a mecanum move until the encoder distance target is reached.

   .. method:: moveTime(x_dps, y_dps, turn_dps, time_ms, slowdown_ms=200, stopBehavior=None)
               runTime(x_dps, y_dps, turn_dps, time_ms, slowdown_ms=200, stopBehavior=None)

      Run a mecanum move for a fixed time.

   .. method:: hold()
               brake()
               coast()
               stop(stopBehavior=BRAKE)
               resetAngle()
               isBusy()
               deinit()

      Stop, reset or query the mecanum drive.

The PWM driver below is for the EVOX1P and EVOX1E only.

.. function:: EVOPWMDriver()

   Return the singleton native PWM driver object used by the motor module.

.. class:: EVOPWMDriver
   :no-index:

   Native low-level PCA9685 PWM singleton.

   .. method:: freq([freq])

      Get or set the PWM frequency.

   .. method:: pwm(channel, on, off)

      Set one PCA9685 channel with raw ``on`` and ``off`` counts.

Frozen Python modules
---------------------

The following modules are frozen into all three firmware images.

I2CDevice
~~~~~~~~~

.. module:: I2CDevice

.. class:: I2CDevice(name)

   Shared TCA9548A I2C multiplexer helper. ``name`` is normally ``"I2CA"`` or
   ``"I2CB"``.

   .. method:: switch_channel(channel)
               scan()
               scan_channel(channel)
               writeto(channel, address, data)
               readfrom(channel, address, nbytes)
               readfrom_mem(channel, address, memaddr, nbytes)
               writeto_mem(channel, address, memaddr, data)

.. data:: I2CA
          I2CB

   Shared I2C bus helper instances.

Motors and servos
~~~~~~~~~~~~~~~~~

.. module:: EvoServo

.. class:: EvoServo(port, servo_type=DEFAULT, gpio_freq=50)

   Servo helper for global servo ports or GPIO-backed servo outputs.

   .. method:: setPulse(min_pulse, max_pulse)
               getMinPulse()
               getMaxPulse()
               getPulse()
               setRange(min_range, max_range)
               getMinRange()
               getMaxRange()
               getRange()
               getPort()
               getType()
               getPosition()
               isGPIO()
               write(pos)
               setPWM(on, off)
               deinit()

.. data:: SERVO1
          SERVO2
          SERVO3
          SERVO4
          SERVO5
          SERVO6
          SERVO7
          SERVO8

.. data:: SG90
          GEEK_SERVO_360_GREY
          GEEK_SERVO_360_ORANGE
          GEEK_SERVO_CONTINUOUS
          DEFAULT

.. module:: EvoPWMDriver

.. class:: EvoPWMDriver(channel, i2c=I2CA, address=0x40, freq=100)

   Python PCA9685 PWM driver.

   .. method:: begin()
               reset()
               sleep()
               wake()
               isSleeping()
               getAddress()
               setPWMFreq(freq)
               getPWMFreq()
               setChannelPulseRange(pwm_channel, min_us, max_us)
               getChannelPulseRange(pwm_channel)
               setChannelAngleRange(pwm_channel, min_angle, max_angle)
               getChannelAngleRange(pwm_channel)
               setPWM(pwm_channel, on, off)
               getPWM(pwm_channel)
               setDuty(pwm_channel, duty)
               getDuty(pwm_channel)
               setPulse(pwm_channel, pulse_us)
               getPulse(pwm_channel)
               setAngle(pwm_channel, angle)
               stop(pwm_channel)
               off(pwm_channel)
               allOff()
               allOn()

.. data:: CH0
          CH1
          CH2
          CH3
          CH4
          CH5
          CH6
          CH7
          CH8
          CH9
          CH10
          CH11
          CH12
          CH13
          CH14
          CH15

Sensors
~~~~~~~

.. module:: EV3TouchSensor

.. class:: EV3TouchSensor(port)

   EV3 touch sensor helper.

   .. method:: getButton()
               isPressed()
               isReleased()
               waitForPress(debouncems=50)
               waitForRelease(debouncems=50)
               waitForBump(debouncems=50)

.. module:: Ev3TouchSensor

``Ev3TouchSensor`` is also frozen and exposes the same ``EV3TouchSensor`` class
for compatibility with code that imports the older module spelling.

.. module:: EvoTriButton

.. class:: EvoTriButton(pin)

   Three-button input helper.

   .. method:: getButton(button=0)
               getButtonPressed()
               waitForPress(button, debouncems=200)
               waitForRelease(debouncems=200)
               waitForBump(button, debouncems=200)

.. module:: EvoBattery

.. class:: EvoBattery()

   Battery monitor helper.

   .. method:: getBatteryVoltage()

.. function:: getBatteryVoltage()

   Convenience function that reads the shared battery monitor.

.. module:: EvoColorSensor

.. class:: EvoColorSensor(channel, i2c=I2CA, address=0x29)

   TCS34725-style RGB color sensor helper.

   .. method:: setActive(enable=True)
               isActive()
               active(value=None)
               getSensorId()
               setIntegrationTime(ms)
               getIntegrationTime()
               setGain(gain)
               getGain()
               getRawRed()
               getRawGreen()
               getRawBlue()
               getRawClear()
               getRawRGB()
               getRed()
               getGreen()
               getBlue()
               getRGB()
               getHSV()
               getThreshold()
               setThreshold(cycles=None, min_value=None, max_value=None)
               interrupt(value=None)

.. module:: EvoTOF

.. class:: EvoTOF(channel, i2c=I2CA, address=0x29, io_timeout_ms=300, auto_init=True)

   VL53L0X time-of-flight distance sensor helper.

   .. method:: setTimeout(timeout_ms)
               timeoutOccurred()
               isInitialized()
               getModelId()
               getRevisionId()
               setAddress(new_address)
               setSignalRateLimit(limit_mcps)
               getSignalRateLimit()
               init()
               readRangeSingleMillimeters()
               readRangeContinuousMillimeters()
               read_mm()
               getDistance()
               distance()
               startContinuous(period_ms=0)
               stopContinuous()
               readContinuousMM()
               debug()
               getMeasurementTimingBudget()
               setMeasurementTimingBudget(budget_us)
               getVcselPulsePeriod(type)
               setVcselPulsePeriod(type, period_pclks)

.. module:: EvoIMU

.. class:: EvoIMU(channel, i2c=I2CA, address=0x28)

   BNO055 IMU helper.

   .. method:: resetHeading()
               getRelativeHeading()
               getEuler()
               getEulerX()
               getEulerY()
               getEulerZ()

.. module:: EvoLineLeader

.. class:: EvoLineLeader(channel, i2c=I2CA, address=0x10)

   LineLeader sensor helper.

   .. method:: readPosition(position)
               setOversamplingRatio(ratio)
               getOversamplingRatio()
               readAll()

.. module:: EvoHuskyLens

.. class:: EvoHuskyLens(channel, i2c=I2CA, address=0x32, timeout_ms=200, keep_last_on_fail=True, auto_reconnect=True)

   HuskyLens AI vision sensor helper.

   .. method:: connected()
               lastError()
               lastSuccessTime()
               clearResults()
               begin()
               knock()
               setTimeout(timeout_ms)
               setAlgorithm(algorithm)
               forget()
               isPro()
               request()
               requestBlocks()
               requestArrows()
               requestLearned()
               requestBlocksLearned()
               requestArrowsLearned()
               requestByID(id_)
               requestBlocksByID(id_)
               requestArrowsByID(id_)
               available()
               read()
               readAll()
               results()
               count()
               countLearnedIDs()
               frameNumber()
               isLearned()
               getBlocks()
               getArrows()
               getFirstBlock()
               getFirstArrow()
               getBlocksByID(id_)
               getArrowsByID(id_)

.. data:: ALGORITHM_FACE_RECOGNITION
          ALGORITHM_OBJECT_TRACKING
          ALGORITHM_OBJECT_RECOGNITION
          ALGORITHM_LINE_TRACKING
          ALGORITHM_COLOR_RECOGNITION
          ALGORITHM_TAG_RECOGNITION
          ALGORITHM_OBJECT_CLASSIFY

Display
~~~~~~~

.. module:: EvoOLED

.. class:: EvoOLED(i2c, channel, addr=0x3c)

   SSD1309 OLED display helper.

   .. method:: write_cmd(cmd)
               write_page(buf)
               begin()
               show()
               clearDisplay()
               drawDisplay()
               poweron()
               poweroff()
               sleep(value)
               setContrast(value)
               invertDisplay(invert=True)
               setFlipOrientation(flip=False, draw=True)
               flipDisplayOrientation(flip=None)
               setFontSize(size)
               writeToDisplay(value, x, y, clear=False, draw=False)
               writeLineToDisplay(value, line, clear=False, draw=False)
               drawPixel(x, y, clear=False, draw=False)
               drawLine(x0, y0, x1, y1, clear=False, draw=False)
               drawRect(x, y, w, h, fill=False, clear=False, draw=False)
               drawCircle(x, y, r, fill=False, clear=False, draw=False)
               drawTriangle(x0, y0, x1, y1, x2, y2, clear=False, draw=False)

Controller and download manager
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. module:: EvoGameController

.. class:: EvoGameController(ble=None, debug=False)

   BLE HID game controller helper.

   .. method:: set_debug(enabled)
               isConnected()
               latest_raw()
               isPressed(mask)
               getLX()
               getLY()
               getRX()
               getRY()
               getLT()
               getRT()
               state()
               begin(timeout_ms=5000)
               begin_by_name(name_pattern, match=1, timeout_ms=5000)
               begin_by_address(addr_type, addr, timeout_ms=5000)
               disconnect()
               update()
               calibrate()

.. data:: BTN_A
          BTN_B
          BTN_X
          BTN_Y
          BTN_L1
          BTN_R1
          BTN_L2
          BTN_R2
          BTN_SELECT
          BTN_START
          BTN_UP
          BTN_RIGHT
          BTN_DOWN
          BTN_LEFT
          HAT_NEUTRAL
          HAT_UP
          HAT_RIGHT
          HAT_DOWN
          HAT_LEFT

.. module:: EvoDownloadManager

.. function:: start(name=None, adv_interval_us=None, debug=None, ack_every=None, sensor_streaming=None, sensor_tick_ms=None)
              stop()
              auto_start()
              status()
              cli(cmd=None)

   Start, stop or inspect the BLE download manager.

.. function:: config_get()
              config_set(**kwargs)
              enable_persistent(on=True)
              set_name_persistent(name)
              set_ack_every_persistent(n=1)
              sensor_streaming_persistent(on=True)
              set_sensor_tick_persistent(ms=50)

   Read or update persistent download-manager settings.

.. function:: console_write(text, stream="stdout")
              console_print(*args, sep=" ", end="\\n", stream="stdout")

   Write text to the BLE console stream.

.. class:: EvoDownloadManager(name="Evo", debug=False)

   BLE file-transfer, console and sensor-stream manager.

   .. method:: start_advertising()
               stop_advertising()
               set_name(name)
               console_write(text, stream="stdout")

Board ``pins`` module
---------------------

.. module:: pins

Every board freezes a module named ``pins`` from their board directory. Import
it with::

    import pins

Common constants
~~~~~~~~~~~~~~~~

``EVOX1P`` and ``EVOX1E`` provide (see below for the EvoX1EV2):

.. data:: M1
          M2
          M3
          M4
          MOTOR_PORTS
          TACH11
          TACH12
          TACH21
          TACH22
          TACH31
          TACH32
          TACH41
          TACH42
          MOTOR11
          MOTOR12
          MOTOR21
          MOTOR22
          MOTOR31
          MOTOR32
          MOTOR41
          MOTOR42
          I2C1
          I2C2
          I2C3
          I2C4
          I2C5
          I2C6
          I2C7
          I2C8
          SDA0_PIN
          SCL0_PIN
          SDA1_PIN
          SCL1_PIN
          TCA9548A_ADDR
          SSD1309_ADDR
          SSD1309_CHANNEL
          BATTERY_CHARGER_ADDRESS
          PCA9685PW_ADDRESS
          I2CA
          I2CB

``MOTOR_PORTS`` maps each logical motor port to the board-specific PCA9685
PWM channels and encoder GPIOs used by :class:`evo.EvoMotor`.

``EVOX1P`` pin constants
~~~~~~~~~~~~~~~~~~~~~~~~

``EVOX1P`` also provides:

``GPIO1A``, ``GPIO1B``, ``GPIO2A``, ``GPIO2B``, ``SERVO1``, ``SERVO2``,
``SERVO3``, ``SERVO4``, ``BUZZER_PIN``, ``BUTTON_L_PIN``, ``BUTTON_C_PIN``,
``BUTTON_R_PIN``, ``NSLEEP_PIN``, ``BOOT_LED_PIN`` and ``SHUTDOWN_PIN``.

``EVOX1E`` pin constants
~~~~~~~~~~~~~~~~~~~~~~~~

``EVOX1E`` also provides:

``S11``, ``S12``, ``S21``, ``S22``, ``S31``, ``S32``, ``S41``, ``S42``,
``S1``, ``S2``, ``S3``, ``S4``, ``GPIO1``, ``GPIO2``, ``GPIO3``, ``GPIO4``,
``GPIO5``, ``GPIO6``, ``GPIO7``, ``GPIO8``, ``SERVO1``, ``SERVO2``,
``SERVO3``, ``SERVO4``, ``SERVO5``, ``SERVO6``, ``SERVO7``, ``SERVO8``,
``BUZZER_PIN``, ``BUTTON_PIN`` and ``NEOPIXEL_PIN``.

``EVOX1EV2`` pin constants
~~~~~~~~~~~~~~~~~~~~~~~~~~

Motors ``M1`` to ``M6`` are driven by the RP2354B motor controller, so they have
no motor or encoder pins. The board provides ``GPIO1`` to ``GPIO4`` (sensor port
pins), ``SERVO1`` to ``SERVO4``, ``SERVO_GPIOS``, ``SERVO_ENABLE_PIN``,
``BUTTON_L_PIN``, ``BUTTON_C_PIN``, ``BUTTON_R_PIN``, ``BUZZER_PIN``,
``NEOPIXEL_PIN``, ``NEOPIXEL_COUNT``, ``I2C1`` to ``I2C8``, ``I2CA`` and
``I2CB``.
