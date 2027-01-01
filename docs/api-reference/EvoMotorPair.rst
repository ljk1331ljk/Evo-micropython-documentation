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

.. rubric:: Gyro errors

**EvoX1EV2.** A gyro problem does not stop the robot or the program, and
:py:meth:`gyro_error` says what happened.

.. py:method:: EvoMotorPair.gyro_error()

   ``None``, or what was wrong with the gyro in the latest move. With
   ``wait=False`` it can be read while the robot moves.

.. code-block:: python

   robot.straight(500)
   if robot.gyro_error():
       print(robot.gyro_error())
       # for example: finish using the line sensor

* ``"the gyro does not answer"``: the wheel encoders finish the move. The next
  move tries the gyro again.
* ``"the gyro and the wheels disagree: ..."``: a large error, for example from a
  knock. The gyro is still used and the robot tries to make up for it. If the
  gyro itself is wrong (upside down or stuck), the robot can spin for a few
  seconds before the move ends.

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
