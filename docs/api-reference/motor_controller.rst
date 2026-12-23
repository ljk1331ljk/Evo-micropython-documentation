V4.0 motor controller firmware
==============================

The EvolutionX1E V4.0 drives its motors from a second chip, an RP2354B, which has
its own firmware. Flashing MicroPython does not change it. Motors need version
1.3 or newer. Check it and update it from MicroPython:

.. code-block:: python

   from evo import firmware

   firmware.check()
   firmware.update(wheels_off_ground=True)

Lift the wheels off the ground and keep the power on while updating. The update
stops all motors, and motor objects made earlier must be made again.

.. function:: firmware.check()

   Returns a dictionary and changes nothing: ``supported``, ``installed``,
   ``bundled`` (the version in this MicroPython build), ``required``,
   ``update_available``, ``update_required``, ``confirmed``, ``error`` and
   ``message``. Versions are strings such as ``"1.3"``.

.. function:: firmware.update(wheels_off_ground=False, progress=None)

   Installs the bundled version if it is newer. It never installs an older one.
   ``wheels_off_ground`` must be ``True``. ``progress(stage, percent)`` is called
   with the stages ``"write"`` and ``"restart"``. Returns ``ok``, ``updated``,
   ``previous``, ``installed``, ``error`` and ``message``.

.. function:: firmware.tool(action="check", wheels_off_ground=False)

   For programs that drive the board over USB. ``action`` is ``"check"`` or
   ``"update"``. Every answer is one line, ``EVOFW`` followed by JSON, with an
   ``event`` of ``status``, ``progress`` or ``result``.

If an update is interrupted
---------------------------

The controller keeps two copies of its firmware. The update goes into the copy
that is not in use, so an interrupted transfer leaves the old one working. A new
copy runs on trial until it answers, and otherwise the controller returns to the
old one within about 17 seconds. An SWD probe is needed only if neither copy
starts. This has not been tried with power cuts on a real board.
