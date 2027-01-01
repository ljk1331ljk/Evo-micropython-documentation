MicroPython ``EvoMotorPair``
============================

.. py:class:: evo.EvoMotorPair(left_motor, right_motor, wheel_diameter=None, axle_track=None, trim=0, imu=None)

   Two motors that drive a robot. This is the Evo version of the Pybricks
   ``DriveBase``. Distances are in mm, angles in degrees. Forward and clockwise
   are positive.

   Give ``wheel_diameter`` and ``axle_track`` (the distance between the wheels)
   here or with :py:meth:`EvoMotorPair.set_robot`.

.. code-block:: python

   from evo import *

   left = EvoMotor(Port.M2, Direction.COUNTERCLOCKWISE)
   right = EvoMotor(Port.M1)
   robot = EvoMotorPair(left, right, wheel_diameter=64, axle_track=124)

   robot.straight(500)
   robot.turn(90)
   robot.arc(150, angle=90)

Check your own motor ports and directions with a short test first.

.. rubric:: Setup

.. py:method:: EvoMotorPair.set_robot(wheel_diameter, axle_track, trim=0)

   Set the robot size. ``trim`` is EvoX1EV2 only: raise it if the robot drifts
   right going forward.

.. py:method:: EvoMotorPair.settings(straight_speed=None, straight_acceleration=None, turn_rate=None, turn_acceleration=None)

   **EvoX1EV2.** Speeds in mm/s and deg/s. Without turn values, turns
   follow at 60 % of the wheel speed. With no arguments it returns the current
   values.

.. py:method:: EvoMotorPair.settings(straight_power=None, turn_power=None)
   :no-index:

   **EVOX1P and EVOX1E.** Motor power of straight moves and turns, 1 to 4095.
   These boards have no speed profile.

.. rubric:: Moving

.. py:method:: EvoMotorPair.straight(distance, then=Stop.HOLD, wait=True, reset_gyro=False)

.. py:method:: EvoMotorPair.turn(angle, then=Stop.HOLD, wait=True, absolute=False, reset_gyro=False)

   Turn in place by ``angle``, or to a heading when ``absolute`` is true.

.. py:method:: EvoMotorPair.arc(radius, angle=None, distance=None, then=Stop.HOLD, wait=True, reset_gyro=False)

   Drive along a circle, to the right for a positive ``radius``. Give either
   ``angle`` or ``distance``.

.. py:method:: EvoMotorPair.arc_distance(radius, distance, then=Stop.HOLD, wait=True, reset_gyro=False)

.. py:method:: EvoMotorPair.drive(speed, turn_rate, reset_gyro=False)

   Keep driving until the next command, in mm/s and deg/s.

.. py:method:: EvoMotorPair.move(left_speed, right_speed)
               EvoMotorPair.moveSpeed(left_speed, right_speed)

   Run each motor at a speed in deg/s until the next command.

.. py:method:: EvoMotorPair.movePower(left_power, right_power)

   Power mode, -4095 to 4095 for each motor.

.. py:method:: EvoMotorPair.moveDegrees(left_speed, right_speed, degrees, stopBehavior=Stop.BRAKE)
               EvoMotorPair.runDegrees(left_speed, right_speed, degrees, stopBehavior=Stop.BRAKE)

   Turn the motors by ``degrees``, the average of the two, at speeds in deg/s.
   The signs of the speeds give the directions. A stalled wheel raises an error
   on the EvoX1EV2.

.. py:method:: EvoMotorPair.moveTime(left_speed, right_speed, time_ms, slowdown_ms=200, stopBehavior=Stop.BRAKE)

   Run the motors for ``time_ms``, slowing down during the last ``slowdown_ms``.

These two do not need the wheel diameter or axle track.

On the EvoX1EV2, ``stop(then)``, ``coast()``, ``brake()``, ``hold()``,
``setStopBehaviour(then)`` and ``resetAngle()`` also work without them.

.. py:method:: EvoMotorPair.stop()
               EvoMotorPair.coast()
               EvoMotorPair.brake()
               EvoMotorPair.hold()

``wait=False`` works on the EvoX1EV2 only.

.. rubric:: PID gains

A PID keeps the two wheels in step. It holds a straight line and shapes turns
and arcs. It does not set the speed or where a move stops.

.. py:method:: EvoMotorPair.getSyncPID()

   Return the gains as ``(kp, ki, kd)``.

.. py:method:: EvoMotorPair.setSyncPID(kp, ki, kd)

   Overwrite all three gains. It also works while the robot moves. The gains
   last until the program ends.

A new ``EvoMotorPair`` starts with the default gains.

.. list-table:: EvoX1EV2
   :header-rows: 1

   * - Gain
     - What it does
     - Unit
     - Default
   * - ``kp``
     - Corrects the present error. Too low lets the robot wander, too high makes
       it wiggle.
     - 1/s (mm/s of correction for each mm of error)
     - 28
   * - ``ki``
     - Corrects an error that stays, such as one wheel dragging. Too high makes
       the robot swing slowly from side to side.
     - 1/s² (mm/s for each mm of error held for 1 s)
     - 200
   * - ``kd``
     - Damps the correction by reacting to how fast the error changes. Too high
       makes the motors jittery.
     - none (mm/s for each mm/s of change)
     - 2.24

The error is half the difference between the distances of the two wheels, in
mm. With the gyro on, the gyro corrects this error and the same gains apply.
Each gain may be a decimal from 0 to 10000. The PID runs 100 times a second.
``move()`` and ``moveSpeed()`` run each motor on its own and do not use it.

.. list-table:: EVOX1P and EVOX1E
   :header-rows: 1

   * - Gain
     - What it does
     - Unit
     - Default
   * - ``kp``
     - Corrects the present difference between the wheels.
     - motor power for each degree
     - 70
   * - ``ki``
     - Corrects a difference that stays.
     - motor power for each degree, added up over recent control loops
     - 5
   * - ``kd``
     - Reacts to how fast the difference changes.
     - motor power for each degree of change in one control loop
     - 800

The difference is in degrees of motor rotation, and motor power is -4095 to
4095. The gains are whole numbers. With the gyro on, ``straight()`` steers with
the gyro's own gains (``setIMUPID()``) instead of these, and a gyro turn does
not use ``ki``.

The two tables are on different scales, so do not copy gains between the boards.
Change one gain at a time, by a small amount, and test with the same move.

.. code-block:: python

   print(robot.getSyncPID())   # (28.0, 200.0, 2.24) on the EvoX1EV2
   robot.setSyncPID(35, 200, 2.24)
   robot.straight(500)

.. rubric:: Measuring

.. py:method:: EvoMotorPair.distance()

.. py:method:: EvoMotorPair.angle()

.. py:method:: EvoMotorPair.state()

   ``(distance, speed, angle, turn_rate)``.

.. py:method:: EvoMotorPair.reset(distance=0, angle=0)

   Stop and set the distance and angle.

.. py:method:: EvoMotorPair.done()
               EvoMotorPair.stalled()

.. rubric:: Gyro

.. py:method:: EvoMotorPair.use_gyro(gyro)

   ``use_gyro(imu)`` sets an :py:class:`evo.EvoIMU` and turns it on. After that,
   ``use_gyro(False)`` and ``use_gyro(True)`` switch it off and on. Keep the
   robot still while it is turned on, with the gyro flat and its top up.

   .. code-block:: python

      imu = EvoIMU(Port.I2C1)
      while not imu.ready():
          wait(10)
      robot.use_gyro(imu)
      robot.straight(500)

.. rubric:: Absolute heading

With the gyro on, the robot keeps one target heading for all its moves, so
errors do not add up. ``turn()`` and ``arc()`` add their angle to it, and
``straight()`` holds it. After ``turn(90)`` and ``turn(90)`` the robot faces 180
degrees from where it started, even if it was bumped on the way. Turning the
robot by hand does not reset the target: the next move turns it back.

``reset_gyro=True`` on a move makes the heading measured at that moment 0, for
``angle()`` and the target, then moves. It does nothing without the gyro, and
does not reset ``distance()``.

The next move also starts from the measured heading after:

* ``reset()``,
* a move with the gyro off, ``move()``, ``moveSpeed()``, ``movePower()``, or a
  command to one of the motors on its own,
* a turn or arc that was stopped or stalled before its end,
* ``drive()`` with a turn rate.

On the EVOX1P and EVOX1E, ``arc()`` and ``drive()`` are not steered by the gyro,
and ``moveDegrees()`` and ``moveTime()`` also start afresh.

.. rubric:: Upgrading older programs

On the EVOX1P and EVOX1E, ``straight()`` and ``turn()`` now take **mm and
degrees**. Before, they took a motor power and encoder degrees. The wheel
diameter and axle track must be set first. Older methods such as
``moveDegrees()`` and ``moveTime()`` work on every board. The unchanged
native class is also available as ``_evo.EvoMotorPair``.

Speeds and accuracy have not yet been checked on real hardware with this
firmware.
