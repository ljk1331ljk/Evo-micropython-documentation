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

.. py:method:: EvoHub.light.on(color, number=None)
               EvoHub.light.off(number=None)

   The RGB lights. Without ``number`` all of them change. The EvoX1EV2 has four,
   numbered 1 to 4 along the chain: with the silkscreen upright, bottom left, top
   left, top right and bottom right.

.. py:method:: EvoHub.light.blink(color, durations)
               EvoHub.light.animate(colors, interval)

   Run in the background, over and over, until the next call to the light.
   ``durations`` is a list of on and off times in ms, and ``animate()`` shows
   each color for ``interval`` ms. They use ``Timer(1)``.

.. py:function:: evo.setRGB(red, green, blue)
                 evo.setRGB(number, red, green, blue)

   Set the lights by red, green and blue, each 0 to 255: all of them, or only
   light ``number``, counting from 1. The same as ``evo.setRGB()`` in the Arduino
   library.

   .. code-block:: python

      setRGB(1, 255, 0, 0)    # light 1 red, the others unchanged
      setRGB(0, 0, 40)        # all dim blue

.. py:function:: evo.getRGBCount()

   How many lights the board has.

.. py:method:: EvoHub.speaker.beep(frequency=500, duration=100)

.. py:method:: EvoHub.buttons.pressed()

   The set of pressed buttons: ``Button.LEFT``, ``Button.CENTER``,
   ``Button.RIGHT``.

.. py:method:: EvoHub.battery.voltage()

   Battery voltage in mV.

.. py:method:: EvoHub.screen.clear()
               EvoHub.screen.print(*values, sep=" ")
               EvoHub.screen.draw_text(x, y, text)
               EvoHub.screen.draw_pixel(x, y)
               EvoHub.screen.draw_line(x1, y1, x2, y2)
               EvoHub.screen.draw_box(x1, y1, x2, y2, fill=False)
               EvoHub.screen.draw_circle(x, y, r, fill=False)

   The OLED display, 128 by 64 pixels.

.. py:method:: EvoHub.name()
               EvoHub.firmware_version()

For the menu that runs programs, see :doc:`programs`.
