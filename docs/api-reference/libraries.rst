Mecanum and line tracing libraries (EvoX1EV2)
=============================================

On the EvoX1E and EvoX1P, ``EvoMecanum`` and ``EvoLineTrace`` are part of the
firmware. On the EvoX1EV2 they are separate Python files that a program imports
when it needs them. Get them from
`ports/esp32/libraries <https://github.com/ljk1331ljk/EVO-micropython/tree/master/ports/esp32/libraries>`_
and upload the file to the board beside the program. They need EVO MicroPython
2.0.0 or newer.

.. note::

   These two libraries have not been reported as tried on a robot. Do the first
   mecanum run with the wheels off the ground.

Import them after ``from evo import *``:

.. code-block:: python

   from evo import *
   from evo_mecanum import EvoMecanum
   from evo_line import EvoLineTrace

Both work with ``run_task()`` and ``multitask()``: inside them, ``await`` the
moves.

Mecanum drive
-------------

.. code-block:: python

   from evo import *
   from evo_mecanum import EvoMecanum

   front_left = EvoMotor(Port.M1, Direction.COUNTERCLOCKWISE, type=EVOMotor200)
   front_right = EvoMotor(Port.M2, type=EVOMotor200)
   rear_left = EvoMotor(Port.M3, Direction.COUNTERCLOCKWISE, type=EVOMotor200)
   rear_right = EvoMotor(Port.M4, type=EVOMotor200)
   drive = EvoMecanum(front_left, front_right, rear_left, rear_right)

   drive.moveDegrees(0, 400, 0, 720)    # forward
   drive.moveDegrees(400, 0, 0, 720)    # sideways to the right
   drive.moveDegrees(0, 0, 300, 720)    # turn clockwise

``x`` is sideways (right is positive), ``y`` is forward and ``turn`` is
clockwise. The four motors need the same type and gears, ``EVOMotor300`` or
``EVOMotor200`` unless each one has its own profile.

It has the methods of the built-in ``EvoMecanum``, with these differences:

* ``move()``, ``moveSpeed()``, ``moveDegrees()`` and ``moveTime()`` take
  **deg/s**, not power. ``movePower()`` takes power, -4095 to 4095. Check the
  speeds of a program you bring over from an EvoX1E or EvoX1P.
* ``setAcceleration()`` and ``setDeceleration()`` are in deg/s\ :sup:`2` (700 and
  550 to start with). The ramps are always S-curves.
* ``setStartSpeed()``, ``setEndSpeed()`` and ``setSyncPID()`` are accepted and
  do nothing.
* The two front wheels are held in step, and the two rear wheels. Front and rear
  get the same timing but are not corrected against each other.

Line tracing
------------

Two color sensors, one on each side of the line.

.. code-block:: python

   from evo import *
   from evo_line import EvoLineTrace

   left = EvoMotor(Port.M2, Direction.COUNTERCLOCKWISE, type=EVOMotor200)
   right = EvoMotor(Port.M1, type=EVOMotor200)
   robot = EvoMotorPair(left, right, wheel_diameter=64, axle_track=124)

   line = EvoLineTrace(robot, EvoColorSensor(Port.I2C1), EvoColorSensor(Port.I2C2))
   # raw readings: left black, left white, right black, right white
   line.calibrateColorSensor(100, 800, 100, 800)
   line.setPIDParameters(2, 0, 0.02)
   line.doubleLineFollowDegrees(1500, 1440, True)

``speed`` is motor power, -4095 to 4095, and the PID terms are the same as on
the EvoX1E and EvoX1P. The correction runs 100 times a second, so PID values
from an EvoX1E may need a little tuning.

.. py:method:: EvoLineTrace.setPIDParameters(kp, ki, kd)
               EvoLineTrace.getPIDParameters()

.. py:method:: EvoLineTrace.calibrateColorSensor(left_min, left_max, right_min, right_max)

   Raw readings on black and white, which are then read as 0 and 500. ``-1, -1``
   leaves a sensor's readings as they are.

.. py:method:: EvoLineTrace.readCalibratedReadings()

.. py:method:: EvoLineTrace.doubleLineFollowDegrees(speed, degrees, stop)
               EvoLineTrace.singleLineFollowDegrees(side, speed, threshold, degrees, stop)

   Follow for a number of degrees, with the line between the two sensors or with
   one sensor on an edge. ``side`` is ``EvoLineTrace.LEFT`` or
   ``EvoLineTrace.RIGHT``.

.. py:method:: EvoLineTrace.doubleLineFollowJunction(speed, junction_type, junction_threshold, stop)
               EvoLineTrace.singleLineFollowJunction(side, speed, threshold, junction_type, junction_threshold, stop)

   Follow until a junction. ``junction_type`` is ``EvoLineTrace.LEFT``,
   ``RIGHT`` or ``BOTH``.
