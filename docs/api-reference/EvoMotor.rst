MicroPython ``EvoMotor``
========================

.. py:class:: evo.EvoMotor(port, positive_direction=Direction.CLOCKWISE, gears=None, type=None, flip=False, profile=None)

   One DC motor. Angles are in degrees and speeds in deg/s.

   ``port`` is ``Port.M1`` to ``Port.M4``, or up to ``Port.M6`` on the
   EvolutionX1E V4.0. ``positive_direction`` chooses which way is positive.
   ``gears`` is the gear ratio (motor turns per output turn) or a Pybricks-style
   gear train such as ``[12, 36]``. ``type`` is a motor type constant. The
   default is ``EVOMotor300`` on the V4.0 and ``GENERICWITHENCODER`` on the
   EVOX1P and EVOX1E. ``profile`` is available on the V4.0 only, see
   :py:meth:`EvoMotor.set_profile`.

   The older form ``EvoMotor(port, type, flip)`` still works.

.. code-block:: python

   from evo import *

   motor = EvoMotor(Port.M1)
   motor.run(2000)               # power mode
   wait(1000)
   motor.run_angle(360, 720)     # 360 deg/s, two turns
   motor.stop()

.. note::

   ``run()`` differs from Pybricks. It sets motor **power**. The
   speed-controlled Pybricks ``run()`` is called ``run_speed()`` here.

.. rubric:: Power mode

.. py:method:: EvoMotor.run(power)

   Drive with raw power, -4095 to 4095, without speed control.

.. py:method:: EvoMotor.dc(duty)

   Drive with power in percent, -100 to 100.

.. rubric:: Moving

``then`` is what the motor does at the end: ``Stop.COAST``, ``Stop.BRAKE`` or
``Stop.HOLD``. With ``wait=False`` the method returns at once and the move
carries on while the program does other things.

.. py:method:: EvoMotor.run_speed(speed)

   Keep turning at ``speed`` until the next command.

.. py:method:: EvoMotor.run_time(speed, time, then=Stop.HOLD, wait=True)

   Run for ``time`` milliseconds.

.. py:method:: EvoMotor.run_angle(speed, rotation_angle, then=Stop.HOLD, wait=True)

   Turn by ``rotation_angle``.

.. py:method:: EvoMotor.run_target(speed, target_angle, then=Stop.HOLD, wait=True)

   Turn to ``target_angle``.

.. py:method:: EvoMotor.run_until_stalled(speed, then=Stop.COAST, duty_limit=100)

   Run until the motor is blocked and return the angle there. ``duty_limit`` is
   the highest power in percent.

.. py:method:: EvoMotor.track_target(target_angle)

   Follow a target that you keep changing, without smooth acceleration.

.. py:method:: EvoMotor.stop()
               EvoMotor.coast()
               EvoMotor.brake()
               EvoMotor.hold()

   ``stop()`` and ``coast()`` let the motor spin freely.

.. rubric:: Measuring

.. py:method:: EvoMotor.angle()

   The angle in degrees.

.. py:method:: EvoMotor.reset_angle(angle=0)

   Set the current angle.

.. py:method:: EvoMotor.speed(window=50)

   The speed in deg/s.

.. py:method:: EvoMotor.stalled()

   ``True`` when the motor is blocked.

.. py:method:: EvoMotor.done()

   ``True`` when the last move has finished.

.. rubric:: Settings

.. py:method:: EvoMotor.limits(speed=None, acceleration=None)

   Set the top speed and, on the V4.0, the acceleration in deg/s². The
   acceleration is one number or ``(acceleration, deceleration)``. With no
   arguments it returns ``(speed, acceleration)``.

.. py:method:: EvoMotor.set_profile(offset, per_rpm, per_accel)

   V4.0 only. Describe a motor type that the firmware has no profile for:
   ``power = offset + per_rpm * rpm + per_accel * rpm/s``. ``EVOMotor300`` and
   ``EVOMotor200`` have built-in profiles.

.. rubric:: Older names

``runPower()``, ``runSpeed()``, ``runTime()``, ``runAngle()``,
``setStopBehaviour()``, ``getAngle()``, ``resetAngle()``, ``getPosition()``,
``resetPosition()``, ``getSpeed()`` and ``getStalled()`` keep working. On the
EVOX1P and EVOX1E every other method of the native motor, such as
``setSpeedPID()``, is passed through as well.

.. rubric:: EvolutionX1E V4.0 notes

* The motors need RP2354B firmware 1.3 or newer.
* Motors keep running when a program ends without stopping them. A soft reset
  stops them.
* ``machine.SPI(2)`` is in use once a motor has been created.
* Up to 16 motor objects can exist until the next soft reset.
