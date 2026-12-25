Parameters and Tools
====================

.. py:class:: evo.Port

   ``M1`` to ``M6`` (also ``A`` to ``F``) for motors, ``S1`` to ``S4`` for
   sensor pins, ``I2C1`` to ``I2C8`` for I2C ports and ``SERVO1`` to
   ``SERVO4`` for servos. ``M5`` and ``M6`` exist on the EvoX1EV2 only.

.. py:class:: evo.Direction

   ``CLOCKWISE`` and ``COUNTERCLOCKWISE``.

.. py:class:: evo.Stop

   ``COAST``, ``BRAKE`` and ``HOLD``.

.. py:class:: evo.Color(h, s=100, v=100)

   ``RED``, ``ORANGE``, ``YELLOW``, ``GREEN``, ``CYAN``, ``BLUE``, ``VIOLET``,
   ``MAGENTA``, ``WHITE``, ``GRAY``, ``BLACK``, ``BROWN`` and ``NONE``.

.. py:class:: evo.Button

   ``LEFT``, ``CENTER`` and ``RIGHT``.

.. py:class:: evo.Axis

   ``X``, ``Y`` and ``Z``.

.. py:function:: evo.wait(ms)

   Wait for ``ms`` milliseconds. Inside :py:func:`run_task`, ``await`` it: see
   :doc:`multitasking`.

.. py:class:: evo.StopWatch()

   .. py:method:: time()

      Milliseconds since the start or the last reset.

   .. py:method:: pause()
                  resume()
                  reset()
