MicroPython ``EvoHub``
======================

.. py:class:: evo.EvoHub()

   The controller board itself. A part that a board does not have raises an
   error when used.

.. code-block:: python

   from evo import *

   hub = EvoHub()
   hub.light.on(Color.GREEN)
   hub.speaker.beep(1000, 200)
   while Button.CENTER not in hub.buttons.pressed():
       wait(10)
   hub.screen.print("Battery", hub.battery.voltage(), "mV")

.. py:method:: EvoHub.light.on(color)
               EvoHub.light.off()
               EvoHub.light.blink(color, durations)

   The RGB lights. ``durations`` is a list of on and off times in ms.

.. py:method:: EvoHub.speaker.beep(frequency=500, duration=100)

.. py:method:: EvoHub.buttons.pressed()

   The set of pressed buttons: ``Button.LEFT``, ``Button.CENTER``,
   ``Button.RIGHT``.

.. py:method:: EvoHub.battery.voltage()

   Battery voltage in mV.

.. py:method:: EvoHub.screen.clear()
               EvoHub.screen.print(*values, sep=" ")
               EvoHub.screen.draw_text(x, y, text)

   The OLED display.

.. py:method:: EvoHub.name()
               EvoHub.firmware_version()
