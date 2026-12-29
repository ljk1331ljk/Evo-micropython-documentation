Pybricks-style Sensors and Servo
================================

These classes are part of the ``evo`` package. Each one wraps a driver from
this reference, and the driver's own methods can still be called on it.

The older names ``ColorSensor``, ``UltrasonicSensor``, ``LineSensor``,
``IMU`` and ``Servo`` still work, so existing programs do not need to change. After
``from evo import *``, ``EvoColorSensor``, ``EvoIMU``,
``EvoTOF`` and ``EvoServo`` are these classes, not the drivers of the same name; the drivers' methods work on them all the same.

``EvoServo``
------------

.. py:class:: evo.EvoServo(port)

   ``port`` is ``Port.SERVO1`` and so on.

   .. py:method:: angle(angle=None)

      Move to ``angle``, or return the last one when called without it.

``EvoColorSensor``
------------------

.. py:class:: evo.EvoColorSensor(port)

   .. py:method:: color()

      The detectable color closest to what the sensor sees.

   .. py:method:: hsv()
                  rgb()

   .. py:method:: detectable_colors(colors=None)

   .. py:method:: light()

      Brightness of the surface, 0 to 255.

   .. py:method:: reflection_range(black, white)

      Set the ``light()`` readings reported as 0 and 100.

   .. py:method:: reflection()

``EvoTOF``
----------

.. py:class:: evo.EvoTOF(port)

   The Evo time-of-flight distance sensor.

   .. py:method:: distance()

      Distance in mm.

``EvoLineSensor``
-----------------

.. py:class:: evo.EvoLineSensor(port)

   .. py:method:: read(index)
                  read_all()

``EvoIMU``
----------

.. py:class:: evo.EvoIMU(port)

   BNO055 orientation sensor. The heading is positive clockwise and does not
   wrap at 360. Read it at least once per half turn.

   .. py:method:: heading()
                  reset_heading(angle=0)

   .. py:method:: ready()

      ``True`` once the gyro is calibrated. Keep the robot still for a few
      seconds.

   .. py:method:: angular_velocity()

      ``(x, y, z)`` in deg/s.

   .. py:method:: acceleration()

      ``(x, y, z)`` in mm/s², including gravity.

   .. py:method:: tilt()

      ``(pitch, roll)`` in degrees.

   .. py:method:: stationary()
