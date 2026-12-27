Virtual Controller
==================

``EvoVirtualController`` lets a program read EvoStudio's on-screen controller:
buttons, joysticks, sliders and text displays. It works on any Evo board and is
not part of the firmware: get
`EvoVirtualController.py <https://github.com/ljk1331ljk/EVO-micropython/blob/master/ports/esp32/libraries/EvoVirtualController.py>`_
and upload it beside the program.

.. note::

   This is newer than the v2.0.0-beta.1 release. Through the program menu the
   values only arrive with a
   `test build <https://ljk1331ljk.github.io/EVO-micropython/test/>`_; on older
   firmware the import works and no values arrive.

.. code-block:: python

   from evo import *
   from EvoVirtualController import *

   pad = EvoVirtualController()
   while True:
       pad.update()
       if pad.pressed("btn_a"):
           pad.show("status", "A")
       print(pad.value("speed"), pad.x("stick"), pad.y("stick"))
       wait(20)

Each method takes the name of a control.

.. py:class:: EvoVirtualController()

   .. py:method:: update()

      Takes in what has arrived from the computer. It never waits. Call it in
      your loop.

   .. py:method:: down(name)

      ``True`` while the control is not at 0.

   .. py:method:: pressed(name)
                  released(name)

      ``True`` once each time the control goes down, or back to 0.

   .. py:method:: value(name)

      The value of a button or slider.

   .. py:method:: x(name)
                  y(name)

      The position of a joystick.

   .. py:method:: show(name, text)

      Shows ``text`` in the controller's text display ``name``.

   .. py:method:: connected()

      ``True`` if the computer has sent something in the last 2 seconds.
